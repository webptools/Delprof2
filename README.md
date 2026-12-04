# Delprof2 — Windows User Profile Deletion & Disk Cleanup CLI Utility



**Delprof2** is a fast, syntax-compatible replacement for Microsoft's legacy `Delprof.exe`, engineered to **cleanly delete inactive or cached Windows user profiles** on both local workstations and remote domain computers. Built for system administrators, Citrix/RDS farm operators, VDI engineers, and school/lab IT teams, it purges bloated profile directories (`C:\Users\*`) alongside their corresponding `ProfileList` registry keys—reclaiming gigabytes of disk space without leaving behind broken temporary profile states.

[Architecture](#profile-cleanup-architecture) • [Command Recipes](#essential-delprof2-command-recipes) • [CLI Flags](#complete-cli-flag-reference) • [Safety & Exclusions](#safety-rules--built-in-exclusions) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Profile Cleanup Architecture

Unlike manually deleting folders under `C:\Users` (which corrupts Windows logon and triggers *"We can't sign into your account"* temporary profiles), Delprof2 invokes native Windows Profile Management APIs and cleans up orphaned registry state:

```text
[ Admin Workstation / Scheduled Task ]             [ Target Local or Remote Windows Host ]
  Delprof2.exe (Elevated Admin)                      WMI / Remote Registry / SMB (TCP 445)
       │                                                         │
       ├── 1. Enumerates Profiles in Registry ──────────────────►│ HKLM\...\ProfileList\<SID>
       ├── 2. Evaluates Age (`/d`), Wildcards (`/id`, `/ed`) ───┤
       ├── 3. Skips Active Sessions & System Accounts ──────────►│ Default, Public, NetworkService
       ├── 4. Deletes Profile Folder & Junction Points ─────────►│ C:\Users\<Username> (AppData, etc.)
       └── 5. Removes ProfileList SID & ProfileGuid Entries ────►│ Clean Registry (No Temp Profiles)
```

---

### Essential Delprof2 Command Recipes

Run `Delprof2.exe` from an elevated **Administrator** Command Prompt, PowerShell console, or Windows Task Scheduler:

**1. Dry-Run Simulation: Preview which profiles would be deleted without deleting anything (`/l`)**
```cmd
Delprof2.exe /l /d:30
```

**2. Silently delete all inactive user profiles older than 60 days on the local PC (`/u` + `/d`)**
```cmd
Delprof2.exe /u /d:60
```

**3. Clean up stale profiles on a remote RDS / Terminal Server (`\\RDS-HOST-01`)**
```cmd
Delprof2.exe /c:\\RDS-HOST-01 /u /d:14
```

**4. Delete only specific student/lab accounts matching a wildcard while keeping admin profiles**
```cmd
Delprof2.exe /u /id:student* /ed:admin* /ed:it-support
```

**5. Force deletion of profiles even if files are locked or in use (`/i` — ignore errors)**
```cmd
Delprof2.exe /u /i /d:30
```

---

### Complete CLI Flag Reference

```text
Syntax: Delprof2.exe [/c:\\computer] [/l] [/u] [/q] [/i] [/p] [/r] [/d:<days>] [/ntuserini] [/ed:<pattern>] [/id:<pattern>]
```

| Flag | Description |
| :--- | :--- |
| **`/l`** | **List only (Dry Run):** Displays profiles eligible for deletion without modifying disk or registry. |
| **`/u`** | **Unattended mode:** Suppresses the confirmation prompt (`Delete inactive profiles? [Y/N]`) for scripts. |
| **`/q`** | **Quiet mode:** Suppresses all console output during execution. |
| **`/i`** | **Ignore errors:** Continues deleting remaining files/profiles if a locked file is encountered. |
| **`/p`** | **Prompt for each profile:** Asks for individual `Y/N` confirmation before removing each user account. |
| **`/c:\\computer`** | Target a remote computer over the network (`Remote Registry` service & `ADMIN$` required). |
| **`/d:<days>`** | Delete only profiles inactive for more than `<days>` days (based on `NTUSER.DAT` / profile timestamps). |
| **`/ntuserini`** | Determine profile age using `NTUSER.INI` timestamp instead of `NTUSER.DAT` (useful on Windows 10/11). |
| **`/id:<pattern>`** | **Include** only profile names matching wildcard pattern (e.g., `/id:temp*`; repeatable). |
| **`/ed:<pattern>`** | **Exclude** profile names matching wildcard pattern (e.g., `/ed:adm*`; repeatable). |
| **`/r`** | Delete roaming profile cache copies only. |

---

### Safety Rules & Built-In Exclusions

Delprof2 automatically protects critical system and active profiles from accidental removal:
* **Protected System Profiles:** Never deletes `Default`, `Public`, `All Users`, `LocalService`, `NetworkService`, or `systemprofile`.
* **Currently Logged-On Users:** Automatically skips any profile currently loaded in memory (active console or disconnected RDP session) unless logged off first.
* **Accurate Age Detection on Windows 10/11:** Because Windows 10/11 cumulative updates and search indexers frequently touch `NTUSER.DAT`, combine `/d:<days>` with **`/ntuserini`** (or Windows Group Policy *"Delete user profiles older than a specified number of days"*) for reliable inactivity tracking.

---

### Troubleshooting & FAQ

**Why does Delprof2 report `Error: Access is denied` or fail to delete deep `AppData` folders?**
1. Ensure `Delprof2.exe` is executed from an elevated **Run as Administrator** shell.
2. Some UWP/Store app folders inside `AppData\Local\Packages` hold NTFS locks or active background tasks—pass the **`/i`** flag to ignore non-critical locked files and purge the remaining profile structure cleanly.

**What services are required to run Delprof2 remotely (`/c:\\RemotePC`)?**
The target workstation or server must have the **Remote Registry (`RemoteRegistry`)** service running (or set to Manual/Trigger Start) and **File and Printer Sharing (`TCP 445` / `ADMIN$`)** accessible.

**How do I automate weekly profile cleanup on shared lab PCs or Citrix/RDS servers?**
Create a **Windows Scheduled Task** running as `NT AUTHORITY\SYSTEM` with the action:
```cmd
C:\Tools\Delprof2.exe /u /i /ntuserini /d:30 /ed:Administrator /ed:svc_*
```

---

> **Search Keywords & Related Topics:** `Delprof2` • `Delprof2.exe` • `Delete Inactive User Profiles Windows` • `Clean C:\Users Profiles CLI` • `Windows Server RDS Profile Cleanup` • `VDI Citrix User Profile Deletion` • `Helge Klein Delprof2` • `ProfileList Registry Cleanup` • `Remove Stale Domain Profiles` • `Windows 10 11 Profile Cleanup Tool` • `Sysadmin Disk Space Cleanup`
