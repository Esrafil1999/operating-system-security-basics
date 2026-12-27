# Operating System Security Basics

![Operating System Security Basics](https://raw.githubusercontent.com/Esrafil1999/operating-system-security-basics/cd07406/banner.png)

**Author:** Md Esrafil Hossen
**Role:** Cybersecurity Researcher, Dhaka
**Topic:** Kernel, permissions, processes, services, and hardening across Windows, Linux, macOS, Android, and iOS

> These are research and lab-study notes. Commands are for systems I own or am authorised to test. Operating-system security starts with one question: *who is allowed to do what, and what happens when that boundary fails?*

---

## 1. What an operating system actually controls

An operating system is the manager between applications and hardware. It schedules CPU time, allocates memory, controls files and devices, starts services, enforces permissions, and records important events.

From a security view, the OS decides:

| Question | OS mechanism |
|---|---|
| Who are you? | Authentication: password, PIN, key, biometrics |
| What may you access? | Authorisation: ACLs, groups, roles, permissions |
| Which program is running? | Process and thread management |
| What runs in the background? | Services and daemons |
| Where is data stored? | File system and storage permissions |
| What happened? | Event logs, audit logs, system journals |
| How much damage can one app cause? | User mode, sandboxing, least privilege |

A penetration tester who does not understand these boundaries can run tools, but cannot reliably explain impact, privilege, persistence risk, or remediation.

## 2. Kernel, user mode, and kernel mode

The **kernel** is the privileged core of the OS. It talks to hardware, schedules processes, manages memory, and enforces access checks.

### User mode

Normal applications run in user mode. Each process receives a private virtual address space and limited access. If an application crashes, the failure is normally contained to that application.

### Kernel mode

Kernel code and many drivers run with high privilege and can access system memory and hardware. Microsoft warns that kernel-mode components share one virtual address space, so a faulty driver can crash the whole system.

| Area | User mode | Kernel mode |
|---|---|---|
| Typical code | Browser, editor, office app | Kernel, drivers |
| Hardware access | Through OS APIs/system calls | Direct or near-direct |
| Crash impact | Usually one process | Blue screen, kernel panic, reboot |
| Security impact | Limited by account permissions | System-wide control |
| Defensive goal | Sandbox and least privilege | Signed drivers, patching, driver blocklists |

**Security lesson:** privilege is blast radius. The higher the privilege of compromised code, the larger the possible damage.

## 3. System calls: asking the kernel for permission

Applications do not normally read a disk or send network packets by touching hardware directly. They request OS services through APIs and system calls: open a file, create a process, allocate memory, connect a socket, read a device.

That request boundary is where the OS can check identity and permission. It is also why monitoring process creation, file access, and network activity gives defenders useful evidence.

## 4. Process, thread, PID, and parent process

A **program** is a file on disk. A **process** is that program running, with memory, handles, identity, and at least one thread. A **thread** is a schedulable unit of execution inside a process; threads in one process share its memory and resources.

Important fields during investigation:

- **PID:** process ID
- **PPID:** parent process ID; who started it?
- **User:** under which account is it running?
- **Path:** where is the executable located?
- **Command line:** what arguments were used?
- **Start time:** does it match logon, update, or installation activity?
- **Network connections:** where is it communicating?

A familiar process name is not proof of safety. Path, signer, parent, user, and behaviour matter.

### Safe lab commands

Windows PowerShell:

```powershell
whoami
whoami /all
Get-Process | Select-Object Id, ProcessName, Path
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

Linux:

```bash
whoami
id
ps aux
pstree -p
ls -l /proc/$$/exe
```

macOS:

```bash
whoami
id
ps aux
launchctl list
```

## 5. Scheduling in one page

The CPU cannot run every ready process at the same instant on one core. The scheduler chooses what runs next.

Key terms:

- **Arrival time:** when a process enters the ready queue
- **Burst time:** CPU time the process needs
- **Completion time:** when it finishes
- **Turnaround time:** completion time minus arrival time
- **Waiting time:** turnaround time minus burst time

Algorithms such as FCFS, SJF, Round Robin, and priority scheduling trade fairness, responsiveness, and throughput. Starvation happens when a process waits indefinitely; ageing gradually raises priority to prevent that.

For security work, scheduling explains why a busy or misconfigured host can delay logging, scanning, backups, and incident response. Performance is an availability control.

## 6. Race conditions, mutexes, and deadlock

A **race condition** occurs when the result depends on timing. If two threads update shared data without synchronisation, data can be lost or a security check can be bypassed between check and use.

A **mutex** allows only one holder into a critical section at a time. A **semaphore** controls access to a counted resource.

**Deadlock** requires four conditions together:

1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait

Defensive design uses clear lock ordering, timeouts, atomic operations, and careful separation between checking a condition and acting on it.

## 7. Memory, virtual memory, paging, and page faults

Virtual memory gives each process an isolated address space and lets the OS map pages into physical RAM as needed. A **page fault** means a required page is not currently in RAM and must be loaded or resolved.

Security relevance:

- Process isolation limits one app reading another app's memory.
- Address-space layout randomisation (ASLR) makes memory addresses harder to predict.
- Data execution prevention (DEP/NX) marks data pages non-executable.
- Excessive paging and thrashing can make a system unusable, affecting availability.

Memory protections raise exploitation cost; they do not replace patching or secure coding.

## 8. File systems store permission, not only data

A file system organises files and directories and stores metadata: owner, permissions, timestamps, size, and sometimes extended attributes.

| OS | Common file system | Notes |
|---|---|---|
| Windows | NTFS | ACLs, journaling, encryption support |
| Linux | ext4, XFS, Btrfs | Owner/group/others, POSIX ACLs, capabilities |
| macOS | APFS | Encryption, snapshots, Unix-style permissions plus TCC controls |
| Removable media | FAT32, exFAT | Convenient, but weak or no per-file permission model |

FAT32 is useful for compatibility, but it should not be trusted to protect sensitive files. Anyone who obtains the device may be able to read its contents unless separate encryption is used.

## 9. Services and daemons

A **service** on Windows and a **daemon** on Unix-like systems are background programs. They may start at boot, run without an interactive logon, and operate under powerful accounts.

Review questions:

- Is this service necessary?
- Which account runs it?
- Does it listen on the network?
- Is it patched and signed?
- What files and registry keys or configuration files can it modify?
- Would compromise of this service give local or domain-wide impact?

Windows:

```powershell
Get-Service
Get-Service | Where-Object Status -eq 'Running'
Get-CimInstance Win32_Service | Select-Object Name, State, StartMode, StartName, PathName
```

Linux with systemd:

```bash
systemctl status
systemctl list-units --type=service --state=running
systemctl status ssh
ss -tulpn
```

Unnecessary services increase attack surface. A service running as SYSTEM or root deserves special scrutiny.

## 10. Windows identity, groups, ACLs, and UAC

Windows separates authentication (proving identity) from authorisation (deciding access). Permissions are commonly assigned to groups rather than many individual users because group management is clearer and safer.

Important concepts:

- **Standard user:** daily work account with limited rights
- **Administrator:** can make system-wide changes after elevation
- **SYSTEM:** highly privileged local account used by OS services
- **ACL:** access control list attached to files, folders, registry keys, and other objects
- **UAC:** User Account Control prompts before administrative elevation

Daily work should not run with permanent administrator rights. Elevation should be intentional, brief, and explainable.

Useful checks:

```powershell
whoami /groups
whoami /priv
net user
net localgroup Administrators
icacls C:\Path\To\Folder
```

## 11. Windows Registry: configuration with consequences

The Registry is a hierarchical database of keys, subkeys, and values storing OS, hardware, service, and application configuration.

Security relevance:

- Startup and service configuration can create persistence.
- Weak permissions on keys can allow tampering.
- Incorrect edits can break logon, services, or boot.

Treat Registry changes as system changes: export a backup first, change one item at a time, and document the reason. Reading configuration for inventory is safer than blindly modifying it.

## 12. Windows Event Log: evidence after the fact

Windows records application, security, setup, and system events. Event Viewer and PowerShell help investigate logons, service failures, updates, and errors.

Examples worth knowing:

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4688 | New process created, when auditing is enabled |
| 4720 | User account created |
| 4732 | Member added to a security-enabled local group |

One failed logon is normal. Repeated failures, unusual source addresses, odd hours, and success after many failures need investigation.

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20
```

Logging only helps if logs are enabled, retained, time-synchronised, and reviewed.

## 13. PowerShell as an administration tool

PowerShell is Microsoft's shell and scripting language built around cmdlets and objects. It is powerful for administration, inventory, automation, and investigation.

That power cuts both ways. Defenders should:

- Use signed scripts where policy requires them.
- Avoid running unknown scripts with administrator rights.
- Log script-block activity in managed environments.
- Prefer least-privilege accounts for automation.
- Review downloaded code before execution.

The tool is not the threat by itself; identity, privilege, source, and behaviour decide risk.

## 14. Linux file-system layout

Linux presents one hierarchy rooted at `/`.

| Path | Purpose | Security note |
|---|---|---|
| `/etc` | System configuration | Protect writable permissions |
| `/home` | User home directories | Check ownership and sharing |
| `/root` | Root user's home | Should not be world-readable |
| `/var` | Logs and changing data | Monitor growth and tampering |
| `/tmp` | Temporary files | World-writable by design; sticky bit matters |
| `/usr` | Programs and libraries | Package-managed binaries |
| `/proc` | Kernel/process information | Live system view |
| `/dev` | Device files | Permissions control device access |

Basic navigation:

```bash
pwd
ls -la
cd /etc
cat /etc/os-release
```

## 15. Linux users, groups, root, and sudo

Linux identifies users by UID and groups by GID. **Root is UID 0** and bypasses most permission checks. `sudo` allows an authorised user to run a specific command with elevated privilege, normally after authentication and with logging.

`/etc/passwd` contains account information. Password hashes are normally stored in `/etc/shadow`, readable only by root or tightly controlled system processes.

```bash
id
groups
ls -l /etc/passwd /etc/shadow
sudo -l
```

Never make `/etc/shadow` broadly readable. Never share a root password for routine work when named accounts and sudo rules can provide accountability.

## 16. Linux permissions: rwx and numbers

Each file has permissions for owner, group, and others.

| Permission | Letter | Number |
|---|---|---:|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| None | - | 0 |

Examples:

| Mode | Meaning | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | Public program or directory |
| `644` | `rw-r--r--` | Public readable file |
| `700` | `rwx------` | Private directory |
| `600` | `rw-------` | Private file, keys, secrets |
| `777` | `rwxrwxrwx` | Everyone can read, write, execute; dangerous |

For directories, read allows listing names, execute allows traversal to known names, and write allows creating or deleting entries. Directory permission mistakes can expose or destroy files even when file permissions look correct.

```bash
ls -l file.txt
chmod 600 private.txt
chmod 755 script.sh
namei -l /path/to/file
```

`777` is rarely a fix. It is usually a sign that ownership or group design was skipped.

## 17. Linux packages and updates

On Debian and Ubuntu, `apt` installs, removes, and upgrades packages and resolves dependencies from configured repositories.

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

Security rules:

- Install from trusted repositories.
- Verify package signatures through the package manager.
- Patch kernel and exposed services promptly.
- Remove unused packages and services.
- Reboot when a kernel or critical library update requires it.

An unpatched service can turn a small network exposure into full host compromise.

## 18. macOS: Unix foundation with Apple controls

macOS is built on Darwin with the XNU kernel and provides a Unix command-line environment through Terminal. It also adds Apple-specific controls:

- **APFS** file system and FileVault disk encryption
- **System Integrity Protection (SIP)** limiting modification of protected system areas
- **Gatekeeper** checking app origin and notarisation
- **TCC privacy controls** for camera, microphone, files, and accessibility
- **Sandboxing and entitlements** for applications

macOS is not simply Linux with a different interface. Commands may look familiar, but service management, privacy prompts, code signing, and system paths differ.

```bash
whoami
id
csrutil status
spctl --status
fdesetup status
```

## 19. Android: Linux kernel, app sandbox

Android is layered over a Linux kernel, with hardware abstraction, native libraries/runtime, framework APIs, and applications. Each app normally receives a unique Linux UID, runs in its own process, and is isolated by kernel-enforced sandboxing, SELinux, and runtime permissions.

Security strengths:

- Per-app identity and private storage
- Runtime permission prompts
- Verified boot and file-based encryption on modern devices
- App signing and update identity checks

Security risks:

- Outdated devices that no longer receive patches
- Excessive permissions granted without review
- Sideloaded or modified applications
- Rooting that weakens the security model
- Sensitive data in backups, logs, or shared storage

Android security depends heavily on patch level and manufacturer support, not only Android version name.

## 20. iOS: controlled apps and hardware-backed protection

iOS uses Darwin/XNU foundations with strict code signing, sandboxing, entitlements, ASLR, and Secure Enclave support on supported devices. Apps generally come through approved sources, and executable code signatures are checked at runtime.

Security strengths:

- Strong app sandbox and permission model
- Hardware-backed key protection
- Rapid, centralised OS updates for supported devices
- Verified boot chain

Security risks:

- Jailbreaking removes important protections.
- Phishing and account compromise bypass device strength.
- Over-shared photos, location, contacts, and health data remain privacy risks.
- Unsupported devices stop receiving security fixes.

A locked, updated phone with a strong passcode and protected Apple ID is far safer than a jailbroken device with many tweaks.

## 21. Server operating systems

Windows Server and Linux servers provide identity, file, web, database, DNS, DHCP, mail, and application services to many clients. The same service that helps an organisation can become a high-value target.

Server hardening basics:

1. Patch OS and applications on a schedule.
2. Remove unused roles and services.
3. Use named administrator accounts and MFA for remote access.
4. Segment management interfaces from user networks.
5. Back up data and test restoration.
6. Centralise logs and alert on privileged changes.
7. Review service accounts and rotate secrets.

A domain controller, database server, or backup server should never be treated like an ordinary workstation.

## 22. Embedded systems and RTOS

Routers, cameras, printers, vehicles, industrial controllers, and IoT devices often run embedded operating systems or a real-time OS (RTOS). Resources are limited and functions are fixed, but network exposure can be high.

Common failures:

- Default passwords never changed
- Firmware never updated
- Management interfaces exposed to the internet
- Hard-coded credentials or keys
- No logging, monitoring, or secure update path

For embedded devices, inventory and network segmentation are security controls. If a device cannot be patched, isolate it.

## 23. Comparing major operating systems

| Area | Windows | Linux | macOS | Android | iOS |
|---|---|---|---|---|---|
| Kernel family | Windows NT | Linux | Darwin/XNU | Linux | Darwin/XNU |
| Powerful local identity | SYSTEM, Administrator | root, UID 0 | root, admin users | root normally unavailable | root normally unavailable |
| Main shell | PowerShell, CMD | Bash, Zsh, others | Zsh, Bash | Limited shell, ADB for development | No general user shell |
| App isolation | User account, AppContainer in some cases | User, namespaces, SELinux/AppArmor | Sandbox, TCC, SIP | Per-app UID, SELinux, permissions | Sandbox, entitlements |
| Update risk | Delayed reboot/patching | Repository and kernel updates | Unsupported Macs | Manufacturer patch support | Unsupported devices |
| Key evidence | Event Log | journald, `/var/log` | Unified log | Logcat, device reports | Device logs, account activity |

No OS is secure by logo. Configuration, patching, identity, exposure, and user behaviour decide real risk.

## 24. Least privilege: the centre of OS security

**Least privilege** means every user, application, and service receives only the access required for its task, only for as long as required.

Practical examples:

| Weak practice | Better practice |
|---|---|
| Daily account is Administrator | Daily standard user; elevate only for admin tasks |
| Everyone can modify a shared folder | Named group with read or write as needed |
| Web service runs as root/SYSTEM | Dedicated low-privilege service account |
| Secret file is `644` or `777` | Secret file is `600`, owned by the service account |
| Old employee account remains enabled | Disable access immediately at role change/exit |
| Permanent broad cloud/admin role | Just-in-time, just-enough access with approval and logging |

Least privilege does not prevent every compromise. It limits what compromised code or a stolen account can reach next.

## 25. Hardening checklist for a personal lab system

### Windows

- Use a standard account for daily work.
- Keep Windows Update and Defender protections enabled.
- Turn on BitLocker where supported and back up the recovery key safely.
- Remove unused software and browser extensions.
- Review Administrators group membership.
- Enable controlled folder access where suitable.
- Keep backups offline or versioned.

### Linux

- Create a named user; avoid daily root login.
- Use SSH keys and disable password login where appropriate.
- Enable automatic security updates or patch on schedule.
- Review listening services with `ss -tulpn`.
- Protect private keys with `600`.
- Use a host firewall and expose only required ports.
- Back up configuration and data separately.

### macOS, Android, and iOS

- Install OS updates promptly.
- Use strong passcodes and biometric unlock carefully.
- Review app permissions monthly.
- Enable device encryption and Find My / Find My Device.
- Avoid jailbreaking/rooting a primary device.
- Remove unused apps and accounts.

## 26. One-hour lab exercise

Use only your own computer or VM.

### Windows: 20 minutes

```powershell
whoami
whoami /all
ipconfig
Get-Service | Where-Object Status -eq 'Running'
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

Record: account name, groups, privileges, IP address, three running services, and whether each service is expected.

### Linux VM: 25 minutes

```bash
whoami
id
pwd
ls -la
ls -l /etc/passwd /etc/shadow
ps aux | head
ip a
ss -tulpn
```

Record: UID, groups, home directory, permission of `/etc/shadow`, three processes, and listening ports.

### Comparison: 15 minutes

| Question | Windows answer | Linux answer |
|---|---|---|
| Current user |  |  |
| Privileged identity |  |  |
| Service command |  |  |
| Log location/tool |  |  |
| Permission model |  |  |
| Update command/tool |  |  |

The goal is not memorising commands. The goal is explaining what each output proves about identity, privilege, exposure, and evidence.

## 27. Common mistakes I am training myself to avoid

- Treating a process name as proof that it is legitimate
- Running daily work as Administrator or root
- Fixing permission errors with `777`
- Ignoring services because they were installed by default
- Reading only the first log line and stopping
- Assuming macOS, Android, or iOS needs no updates
- Forgetting that backups can also be encrypted or deleted by an attacker
- Reporting a vulnerability without explaining privilege and impact

Good security work connects a technical observation to a realistic consequence and a practical fix.

## 28. References

- Microsoft, User Mode and Kernel Mode: https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode
- Microsoft, Processes and Threads: https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads
- Microsoft, Windows Services: https://learn.microsoft.com/en-us/windows/win32/services/services
- Microsoft, Access Control: https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control
- Microsoft, Registry: https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry
- Microsoft, Windows Event Log: https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log
- Microsoft, PowerShell Overview: https://learn.microsoft.com/en-us/powershell/scripting/overview
- Microsoft, Zero Trust Overview: https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview
- Linux man pages, daemon(7): https://man7.org/linux/man-pages/man7/daemon.7.html
- Linux man pages, systemctl(1): https://man7.org/linux/man-pages/man1/systemctl.1.html
- Linux man pages, hier(7): https://man7.org/linux/man-pages/man7/hier.7.html
- Linux man pages, chmod(1): https://man7.org/linux/man-pages/man1/chmod.1.html
- Debian, apt(8): https://manpages.debian.org/bookworm/apt/apt.8.en.html
- Apple, Terminal User Guide: https://support.apple.com/guide/terminal/welcome/mac
- Android Open Source Project, Architecture: https://source.android.com/docs/core/architecture
- Android Open Source Project, App Sandbox: https://source.android.com/docs/security/app-sandbox
- Apple Platform Security, App Security: https://support.apple.com/guide/security/intro-app-security-ios-ipados-visionos-secf49cad4db/1/web/1

---

**Md Esrafil Hossen**
Cybersecurity Researcher, Dhaka
Cybersecurity research notes: identity, privilege, evidence, and least-privilege design.
