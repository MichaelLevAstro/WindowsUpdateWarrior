# Windows Update Warrior: Developer Onboarding

Everything you need to understand, run, change, build and ship this project from zero.
For the end-user view (what it does, how to install), see [README.md](README.md).

---

## 1. What the project is

Windows Update Warrior stops Windows from rebooting the PC for updates without the user's consent. It does this with five measures, all applied by one PowerShell script:

| # | Measure | Mechanism |
|---|---------|-----------|
| 1 | Push **Active Hours** to the longest possible window starting now | Registry, `HKLM\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings` |
| 2 | Keep that window alive forever | Self-rescheduling one-shot task every 16 h (`WindowsUpdateWarriorRenewal`) |
| 3 | Set the update policy to **notify only, never auto-restart** | Group Policy registry values under `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU` |
| 4 | Keep the **Windows Update service (`wuauserv`) disabled** | `Set-Service` / `Stop-Service`, plus an hourly guard task (`WindowsUpdateWarriorServiceGuard`) because Windows re-enables it |
| 5 | **Warn the user** when a forced reboot is already pending | Reads five registry signals, shows a WinForms message box |

It also shows a Windows toast each time it sets Active Hours.

There is no server, no UI app, no runtime service of its own. It is a script plus three Windows scheduled tasks, packaged by an Inno Setup installer.

---

## 2. Technology stack

There are no frameworks or package managers. Everything is built into Windows except the installer compiler.

| Piece | Technology | Notes |
|-------|-----------|-------|
| Core logic | **Windows PowerShell 5.1** (`powershell.exe`) | Must be 5.1, not PowerShell 7 (`pwsh`). The toast code loads WinRT types with `ContentType = WindowsRuntime`, which only works in Windows PowerShell. |
| Toast notification | WinRT `Windows.UI.Notifications` via PowerShell | Uses PowerShell's own AppUserModelID (`{1AC14E77-...}\WindowsPowerShell\v1.0\powershell.exe`) so no app registration is needed. |
| Warning dialog | .NET `System.Windows.Forms.MessageBox` | Loaded with `Add-Type -AssemblyName System.Windows.Forms`. |
| Scheduling | **Windows Task Scheduler** | Created with both `schtasks.exe` and the `ScheduledTasks` PowerShell module (`Register-ScheduledTask`). See section 7 for why both are used. |
| Settings | Windows Registry (HKLM) | Requires admin. |
| Helper scripts | Windows batch (`.bat`, cmd.exe) | Manual install / uninstall / launch. |
| Installer | **Inno Setup 6** (`.iss` → `ISCC.exe`) | Produces `Installer/WindowsUpdateWarriorSetup.exe`. Free: https://jrsoftware.org/isdownload.php |

Target OS: Windows 10 / 11. Developed on Windows 11 Pro (build 26200), PowerShell 5.1.26100, Inno Setup 6.

---

## 3. Repository layout

```
WindowsUpdateWarrior/
├── WindowsUpdateWarrior.ps1      # THE product. All logic lives here (~220 lines).
├── WindowsUpdateWarrior.iss      # Inno Setup script: installer + uninstaller definition.
├── Installer/
│   └── WindowsUpdateWarriorSetup.exe   # Compiled installer. COMMITTED to git on purpose.
├── Install.bat                   # Manual install: registers the logon task only.
├── Uninstall.bat                 # Manual uninstall: removes all 3 tasks, reverts service + policy.
├── WindowsUpdateWarrior.bat      # Convenience launcher: runs the .ps1 once.
├── README.md                     # End-user docs.
├── ONBOARDING.md                 # This file.
└── .gitignore                    # Empty (Installer/ used to be ignored; now the .exe is tracked).
```

No tests, no CI, no build scripts beyond the single `ISCC.exe` call.

---

## 4. Architecture

### 4.1 Components and who creates what

```mermaid
flowchart TD
    subgraph Install["Install time (one of)"]
        SETUP["WindowsUpdateWarriorSetup.exe<br/>(Inno Setup)"]
        IBAT["Install.bat<br/>(manual)"]
    end

    SETUP -->|"copies .ps1 to<br/>{autopf}\WindowsUpdateWarrior"| PS1
    SETUP -->|"schtasks /Create"| T1
    SETUP -->|"runs once immediately"| PS1
    IBAT -->|"schtasks /Create<br/>(.ps1 next to the .bat)"| T1

    T1["Task: WindowsUpdateWarrior<br/>ONLOGON, installing user, elevated"] -->|full run| PS1
    T2["Task: WindowsUpdateWarriorRenewal<br/>ONCE at now+16h, SYSTEM"] -->|full run| PS1
    T3["Task: WindowsUpdateWarriorServiceGuard<br/>HOURLY, SYSTEM"] -->|"-ServiceGuard"| PS1

    PS1["WindowsUpdateWarrior.ps1"]
    PS1 -->|"every full run<br/>re-registers (overwrite)"| T2
    PS1 -->|"every full run<br/>re-registers (overwrite)"| T3
```

Key idea: **the script maintains its own scheduled tasks.** Only the logon task is created by the installer. Every full run of the script (re)creates the renewal task (pointing 16 h ahead) and the guard task, both pointing at the script's own path (`$MyInvocation.MyCommand.Path`). This means:

- The renewal "chain" is: run → schedule run at +16 h → that run schedules +16 h → ... The logon task restarts the chain on every logon in case it broke.
- If you move the `.ps1`, the next run re-points the renewal and guard tasks to the new path. The logon task is not updated by the script.

### 4.2 The three scheduled tasks

| Task | Created by | Trigger | Runs as | Mode |
|------|-----------|---------|---------|------|
| `WindowsUpdateWarrior` | Installer `[Run]` or `Install.bat` | At logon | Installing user, highest privileges (interactive token) | Full run |
| `WindowsUpdateWarriorRenewal` | The script (`Register-ScheduledTask`) | Once, 16 h after the last full run | `NT AUTHORITY\SYSTEM` | Full run |
| `WindowsUpdateWarriorServiceGuard` | The script (`schtasks /Create`) | Hourly | `SYSTEM` | `-ServiceGuard` only |

Renewal runs as SYSTEM so it fires even when no one is logged on. A missed one-time trigger would otherwise break the chain.

### 4.3 Script flow (`WindowsUpdateWarrior.ps1`)

The script has `#Requires -RunAsAdministrator` and one switch parameter, `-ServiceGuard`.

```
param -ServiceGuard ?
 ├─ yes → Disable-WindowsUpdateService → exit
 └─ no  → full run:
     1.  Active Hours      compute start/end, write 4 registry values, show toast
     1b. Renewal task      Register-ScheduledTask, once at now + 16 h, SYSTEM
     1c. Update policy     write NoAutoUpdate=0, AUOptions=2, NoAutoRebootWithLoggedOnUsers=1
     1d. wuauserv          Disable-WindowsUpdateService
     1e. Guard task        schtasks /Create /SC HOURLY ... -ServiceGuard
     2.  Reboot check      read 5 signals; if any → MessageBox warning, else log "none"
```

Every step is wrapped in its own `try/catch` that logs `Write-Warning` and moves on. One failing step never stops the others. Consequence: **the script almost always exits 0**, so a task's "Last Result: 0" does not prove that anything worked (see section 8).

Section numbers in the code comments (`1`, `1b` ... `2`) follow this order. Keep them in sync if you add steps.

#### Active Hours math

Windows allows at most an 18-hour Active Hours span. The script starts it one hour in the past (so the current hour is safely inside) and ends it 17 hours ahead:

```
start = (hour - 1 + 24) % 24
end   = (hour + 17) % 24
```

Booting at 22:00 gives 21:00–15:00. The renewal at +16 h (14:00) fires before the window closes at 15:00 and pushes it forward again. **The 16 h renewal interval must stay smaller than 17 h**, or there is a gap where Windows may reboot.

Registry values written (`HKLM\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings`, all DWORD):

| Value | Written | Meaning |
|-------|---------|---------|
| `ActiveHoursStart` | 0–23 | Window start hour |
| `ActiveHoursEnd` | 0–23 | Window end hour |
| `IsActiveHoursEnabled` | 1 | Use manual active hours |
| `SmartActiveHoursState` | 0 | Turn off Windows' automatic active hours |

#### Update policy

Same values the Group Policy editor writes for *Configure Automatic Updates* (`HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, DWORD):

| Value | Written | Meaning |
|-------|---------|---------|
| `NoAutoUpdate` | 0 | Policy is active (not "updates off") |
| `AUOptions` | 2 | Notify before download; nothing installs by itself |
| `NoAutoRebootWithLoggedOnUsers` | 1 | No automatic restart while a user is logged on |

#### `Disable-WindowsUpdateService`

If `wuauserv` is not both `Disabled` and `Stopped`: set startup type to Disabled **first**, then stop it with `-Force`. Order matters: disabling first stops anything from restarting the service between the two calls. Windows Update Medic Service (`WaaSMedicSvc`) re-enables `wuauserv` on its own, which is why the hourly guard exists.

#### Forced-reboot detection

Any one of these sets the "forced reboot pending" flag:

| Signal | Location |
|--------|----------|
| Key exists | `HKLM\SOFTWARE\Microsoft\WindowsUpdate\Auto Update\RebootRequired` |
| Value exists | `PendingRebootStartTime` in `...\WindowsUpdate\UX\Settings` |
| Value = 1 | `RebootRequired` in `...\WindowsUpdate\UX\StateVariables` |
| Value exists | `EngagedRestartDeadline` in `...\WindowsUpdate\UX\Settings` |
| Key exists | `HKLM\SOFTWARE\Microsoft\WindowsUpdate\Orchestrator\RebootRequired` |

If set, the script shows a modal `MessageBox` listing which signals fired. Otherwise it logs "No pending forced reboot detected."

### 4.4 What uninstall reverts

Both uninstall paths (Inno `[UninstallRun]` and `Uninstall.bat`) do the same thing:

1. Delete the three scheduled tasks.
2. `sc config wuauserv start= demand` (Manual, the Windows default).
3. Delete the three `AU` policy values.

They do **not** revert the Active Hours registry values. Those stay at whatever the last run wrote. This is harmless (they're normal user-facing settings) but worth knowing.

---

## 5. Getting set up

### 5.1 Prerequisites

1. Windows 10 or 11 with admin rights.
2. Git.
3. Inno Setup 6, installed to the default path `C:\Program Files (x86)\Inno Setup 6\`. Only needed to build the installer.
4. An editor. VS Code with the PowerShell extension works well. Keep **UTF-8 with BOM** for the `.ps1` (see 7.4).
5. Strongly recommended: a **Windows VM** (Hyper-V, VirtualBox, Windows Sandbox) for testing. The script disables Windows Update and rewrites policy on whatever machine runs it.

### 5.2 Clone

```powershell
git clone <repo-url> WindowsUpdateWarrior
cd WindowsUpdateWarrior
```

Nothing to restore or install. The repo is ready to run.

---

## 6. Running, building, installing

> **All of these change system state** (HKLM registry, services, scheduled tasks). Run them on a test machine or VM unless you mean it.

### 6.1 Run the script once (no install)

From an **elevated** Windows PowerShell:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\WindowsUpdateWarrior.ps1
```

Or double-click / run `WindowsUpdateWarrior.bat` from an elevated prompt. The `.bat` does not self-elevate; it fails on `#Requires -RunAsAdministrator` if not already elevated.

A full run prints timestamped lines like:

```
[2026-11-30 16:05] Active Hours set to 15:00 - 9:00 (current hour: 16:00)
[2026-11-30 16:05] Renewal scheduled for 2026-12-01 08:05 (in 16 hours).
[2026-11-30 16:05] Update policy set: notify only, no auto-restart.
[2026-11-30 16:05] wuauserv was Running/Manual - stopped and disabled.
[2026-11-30 16:05] Hourly wuauserv guard task registered.
[2026-11-30 16:05] No pending forced reboot detected.
```

Note: running it directly **does** create the renewal and guard tasks, pointing at your working copy. Run `Uninstall.bat` afterwards if you don't want them.

Guard mode only:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\WindowsUpdateWarrior.ps1 -ServiceGuard
```

### 6.2 Build the installer

```powershell
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" WindowsUpdateWarrior.iss
```

Output: `Installer\WindowsUpdateWarriorSetup.exe` (~1.8 MB, LZMA2 solid compression). The `.iss` bundles only `WindowsUpdateWarrior.ps1`. The `.bat` files are not part of the installer.

What the installer does (`WindowsUpdateWarrior.iss`):

- `[Setup]`: requires admin, installs to `{autopf}\WindowsUpdateWarrior` with no directory or Start-menu page. The installer is 32-bit, so `{autopf}` resolves to `C:\Program Files (x86)` on 64-bit Windows.
- `[Files]`: copies the `.ps1`.
- `[Run]`: creates the `WindowsUpdateWarrior` logon task, then runs the script once, through `{sysnative}` 64-bit PowerShell (see 9.1), so protection starts right away. That first run also creates the renewal and guard tasks.
- `[UninstallRun]`: the revert steps from 4.4.

`AppVersion=1.0` is hard-coded. Bump it by hand if you want versioned releases.

### 6.3 Manual install (no installer)

1. Put `WindowsUpdateWarrior.ps1` and `Install.bat` **in the same permanent folder**. `Install.bat` looks for the `.ps1` next to itself (`%~dp0`).
2. Run `Install.bat` as Administrator. It deletes any old logon and renewal tasks, then creates the logon task.

Difference from the installer: `Install.bat` **does not run the script immediately.** Nothing is protected, and the renewal and guard tasks don't exist, until the next logon or a manual run.

### 6.4 Uninstall

- Installed via setup: *Settings → Apps → Windows Update Warrior → Uninstall*.
- Manual: run `Uninstall.bat` as Administrator.

---

## 7. Making changes: rules and conventions

### 7.1 The release workflow

The compiled installer is tracked in git. Every commit that changes the `.ps1` or `.iss` should also contain a rebuilt `.exe`, as all previous commits have.

1. Edit `WindowsUpdateWarrior.ps1` (and others as needed).
2. Test on a VM (section 8).
3. Rebuild: `ISCC.exe WindowsUpdateWarrior.iss`.
4. Update `README.md` if user-visible behaviour, tasks or registry values changed.
5. Commit the source and `Installer/WindowsUpdateWarriorSetup.exe` together.

### 7.2 Keep these places in sync

The task names, registry values and service changes appear in several places. When you add, rename or remove a task, a registry value or a system change, update **all** of these:

| Place | What it holds |
|-------|---------------|
| `WindowsUpdateWarrior.ps1` | Creates it |
| `WindowsUpdateWarrior.iss` → `[UninstallRun]` | Reverts it (installed copies) |
| `Uninstall.bat` | Reverts it (manual copies) |
| `Install.bat` | Cleans it up before reinstall (currently main + renewal tasks) |
| `README.md` | Documents it: "Scheduled tasks created", "Registry keys modified", "Manual uninstall" |

### 7.3 Scheduled-task quoting: lessons already paid for

The commit history shows two real bugs in this area. Don't reintroduce them.

1. **Paths with spaces in `schtasks /TR` from PowerShell 5.1.** When PowerShell 5.1 passes an argument containing embedded `"` to a native exe, it drops the quotes unless you escape them as `\"`. The install path is `C:\Program Files (x86)\...`, so the path split and task creation **failed silently**. The guard task now uses:
   ```powershell
   /TR "powershell.exe ... -File \`"$scriptPath\`" -ServiceGuard"
   ```
   and then checks `if ($LASTEXITCODE -ne 0) { throw ... }`. Native commands never throw in PowerShell, so **always check `$LASTEXITCODE` after `schtasks`**.
2. **Locale-dependent dates.** `schtasks /SD` with `ToShortDateString()` failed with "Incorrect Start Date" on some locales. The renewal task now uses `Register-ScheduledTask` with a real `DateTime` trigger (`New-ScheduledTaskTrigger -Once -At $renewalAt`). Use the `ScheduledTasks` cmdlets for anything involving a date or time.

Rule of thumb: prefer `Register-ScheduledTask` for new tasks. It takes the path as a separate `-Argument` string and gives you real exceptions with `-ErrorAction Stop`.

### 7.4 PowerShell style in this repo

- Target **Windows PowerShell 5.1**. Don't use PS 7-only syntax (`??`, `?.`, ternary `a ? b : c`, `&&`/`||` pipeline chains, `-Parallel`).
- One `try { ... } catch { Write-Warning "Failed to <step>: $_" }` per step. Steps are independent.
- Log lines use `Write-Host "[$(Get-Date -Format 'yyyy-MM-dd HH:mm')] <message>"`.
- Use `-ErrorAction Stop` inside `try` blocks so cmdlet errors reach the `catch`.
- Registry writes: `Set-ItemProperty ... -Type DWord -Force`. Create missing policy keys with `New-Item -Force` first (see step 1c).
- Section headers are comments of the form `# ── 1c. Title ───`.
- **Encoding:** the `.ps1` is saved as **UTF-8 with BOM** and contains non-ASCII characters (the `──` in comments). Windows PowerShell 5.1 reads BOM-less files as the system ANSI code page, so keep the BOM. Better still, keep non-ASCII out of strings that reach the user.
- Batch files are plain ASCII with CRLF line endings. Git here runs with `core.autocrlf=true`; there is no `.gitattributes`.

---

## 8. Testing and debugging

There are no automated tests. Verification is manual, ideally on a VM snapshot you can roll back.

### 8.1 Checklist after a change

Run the script (6.1) elevated, then check each effect:

```powershell
# Active Hours
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings' |
    Select-Object ActiveHoursStart, ActiveHoursEnd, IsActiveHoursEnabled, SmartActiveHoursState

# Update policy
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU'

# Service
Get-Service wuauserv | Select-Object Status, StartType

# Tasks: existence, trigger, account, the exact command line
Get-ScheduledTask -TaskName 'WindowsUpdateWarrior*' |
    Select-Object TaskName, State, @{n='User';e={$_.Principal.UserId}},
                  @{n='Args';e={$_.Actions.Arguments}}
Get-ScheduledTask WindowsUpdateWarriorRenewal | Select-Object -Expand Triggers   # StartBoundary ≈ now + 16 h
Get-ScheduledTaskInfo -TaskName WindowsUpdateWarriorServiceGuard                 # LastRunTime / LastTaskResult
```

Then:

- **Guard mode:** set `wuauserv` to Manual and start it, run with `-ServiceGuard` (or `Start-ScheduledTask WindowsUpdateWarriorServiceGuard`), confirm it's Stopped/Disabled again.
- **Renewal chain:** `Start-ScheduledTask WindowsUpdateWarriorRenewal`, then confirm the renewal trigger moved to the new now + 16 h.
- **Reboot warning:** create one of the signal keys on a VM, for example `New-Item 'HKLM:\SOFTWARE\Microsoft\WindowsUpdate\Orchestrator\RebootRequired'`, run the script, see the dialog, then delete the key.
- **Installer:** build, install on a clean VM, check that all three tasks exist and the script lives under `C:\Program Files (x86)\WindowsUpdateWarrior`. Uninstall and check that everything in 4.4 was reverted.
- **Path with spaces:** always test the installed copy. That's where the quoting bugs show up.

### 8.2 Debugging tips

- Task runs are hidden (`-WindowStyle Hidden`) and their output goes nowhere. To see what a task does, copy its exact command line from `Get-ScheduledTask` and run it in an elevated console without `-WindowStyle Hidden`.
- To debug as SYSTEM (how renewal and guard run), use Sysinternals `psexec -s -i powershell.exe`.
- `LastTaskResult = 0` only means PowerShell exited normally. Every step swallows its own errors, so check the actual effects (8.1).
- Querying the SYSTEM tasks with `schtasks /Query` from a non-elevated shell returns "Access is denied". Use an elevated shell.
- Task Scheduler history: *Event Viewer → Applications and Services Logs → Microsoft → Windows → TaskScheduler → Operational* (may need enabling in Task Scheduler → "Enable All Tasks History").

---

## 9. Known issues and limitations

Found while writing this guide (2026-11-30). Each item says how sure we are.

1. **Fixed (2026-11-30): the installer's first run used 32-bit PowerShell and wrote to the wrong registry view.** The Inno installer is 32-bit, so a bare `powershell.exe` in `[Run]` resolved to `SysWOW64\WindowsPowerShell`, and its HKLM writes were redirected to `HKLM\SOFTWARE\WOW6432Node\...`. Windows ignores that view, so protection only started at the next logon. The dev machine had Active Hours `13–7` (install time, 14:00 on 2026-11-25) and the policy values under `WOW6432Node`. Uninstall's `reg.exe` deletes had the same problem. The `.iss` now launches `{sysnative}\WindowsPowerShell\v1.0\powershell.exe` and `{sysnative}\reg.exe`. `{sysnative}` is native System32 on 64-bit Windows and plain System32 on 32-bit Windows, so the install mode and install dir are unchanged. **Rule: any `[Run]`/`[UninstallRun]` entry whose effect depends on bitness (registry, PowerShell) must use `{sysnative}`.** Machines installed with an older build still have the stale `WOW6432Node` values. They're harmless, and the uninstaller doesn't remove them.
2. **Runs as SYSTEM can't show UI.** *Expected from Windows session-0 isolation, not tested.* The renewal task runs as SYSTEM in session 0, so its toast and its forced-reboot `MessageBox` never reach the logged-on user. Only logon-task runs and manual runs can warn the user.
3. **`Install.bat` doesn't start protection immediately**, and doesn't remove the guard task before reinstalling. The guard is overwritten (`/F`) on the next run anyway. See 6.3.
4. **Unexplained dev-machine state.** *Seen, cause not investigated.* On 2026-11-30 the dev machine (installed 2026-11-25, logon task last ran 2026-11-28 with result 0) showed `wuauserv` start type **Manual**, not Disabled. The 64-bit `ActiveHoursStart/End` were `0/18`, which doesn't match what a 2026-11-28 17:14 run would write (`16/10`). Either Windows overwrote both, or those steps failed silently. Worth checking elevated on a VM: does `Set-Service wuauserv -StartupType Disabled` stick, and does Windows rewrite the Active Hours values?
5. **Uninstall leaves the Active Hours values** as last written (4.4).
6. **No version bumping.** `AppVersion=1.0` is fixed in the `.iss`.

---

## 10. History at a glance

| Commit | Change |
|--------|--------|
| `dd98b2f` | Initial: script (active hours + reboot warning), batch helpers, Inno script |
| `f8a9fac` | README; compiled installer committed (removed from `.gitignore`) |
| `b7a5cb2` | Renewal fix; `Install.bat` / `Uninstall.bat` clean up old tasks |
| `c25ceb9` | Notify-only update policy, `wuauserv` disabling, hourly guard task, uninstall reverts them |
| `10a93f1` | Fix renewal and guard tasks never being created (quoting + locale date bugs, see 7.3) |

---

## 11. Quick reference

```powershell
# Run once (elevated)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\WindowsUpdateWarrior.ps1

# Guard only
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\WindowsUpdateWarrior.ps1 -ServiceGuard

# Build installer
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" WindowsUpdateWarrior.iss

# Inspect everything
Get-ScheduledTask -TaskName 'WindowsUpdateWarrior*'
Get-Service wuauserv
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings'
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU'

# Remove everything (manual copies)
.\Uninstall.bat
```
