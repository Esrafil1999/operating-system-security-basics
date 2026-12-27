# Operating Systems: Complete Practical and Security Notes

![Operating System Security Basics](banner-personal.png)

- Author: Md Esrafil Hossen
- Role: Cybersecurity Researcher, Dhaka
- Level: Beginner to early-intermediate, written for hands-on lab study
- Scope: Windows, Linux, Kali Linux, Ubuntu, macOS, Android, iOS, server operating systems, embedded systems and RTOS
- Safety: Use these notes only on computers, phones, virtual machines and networks you own or are explicitly authorised to test.

## How to use this note

Read one operating system at a time. First learn what the system is built from, then where its files
and settings live, then who is allowed to do what, then practise the commands in a virtual machine
or on your own device. The command catalogues are reference material: you do not need to memorise
every command in one day. Learn the twenty commands you use daily, and look up the rest when a real
task needs them.

Every command that changes a system can also break it. Before you change a permission, stop a
service, edit a registry value or install a package, know how you will undo the change. Take a
virtual-machine snapshot before risky practice. Never practise privilege, password or network
experiments on a school, office or client machine without written permission.

- Theory sections explain why a feature exists.
- Command sections show what to type and what the output means.
- Security notes explain what an attacker abuses and what a defender checks.
- Lab exercises turn reading into proof of skill for interviews and reports.

## Contents

1. Operating system fundamentals
2. Windows
3. Linux fundamentals
4. Kali Linux
5. Ubuntu
6. macOS
7. Android
8. iOS
9. Server operating systems
10. Embedded systems and RTOS
11. Cross-platform comparison
12. Hardening and incident checks
13. Labs and practice plan
14. Interview questions and answers
15. Glossary
16. References

# Part 1: Operating System Fundamentals

## 1.1 What an operating system does

An operating system is the manager between applications and hardware. Applications ask for memory,
files, network access, display output and processor time; the operating system decides who gets
what, in which order, and whether the request is allowed. Without it, every program would need its
own drivers for every disk, keyboard, graphics card and network adapter, and two programs could
overwrite each other in memory.

- Process management: start, schedule, pause and stop programs.
- Memory management: give each process protected memory and move pages between RAM and disk.
- File management: organise data into files and folders with owners and permissions.
- Device management: talk to hardware through drivers.
- Security: authenticate users, authorise actions, isolate programs and record events.
- User interface: graphical desktop, command line, or both.

## 1.2 Types of operating systems

| Type | Main job | Examples | Security point |
| --- | --- | --- | --- |
| Desktop | One person, interactive work | Windows 11, macOS, Ubuntu Desktop | Daily account should not be administrator |
| Mobile | Touch, battery, app sandbox | Android, iOS | App permissions and updates matter most |
| Server | Services for many clients | Windows Server, Ubuntu Server, RHEL | Every open service is attack surface |
| Embedded | One fixed job in a device | Router, camera, printer firmware | Default passwords and old firmware |
| Real-time (RTOS) | Deadlines must be met | FreeRTOS, ThreadX, QNX | Safety impact if timing or input fails |
| Hypervisor | Run virtual machines | Hyper-V, VMware ESXi, KVM | Escape from guest to host is critical |
| Network OS | Manage network resources | Server OS with directory services | Identity is the control point |
| Distributed OS | Many machines act as one | Cluster and cloud platforms | Trust between nodes must be authenticated |

## 1.3 Core concepts catalogue

### Kernel
- What it is / does: The privileged core that schedules CPU time, manages memory, handles devices and enforces security checks.
- Example / where you see it: `Linux kernel, Windows NT kernel (ntoskrnl.exe)`
- Practical and security note: A kernel bug can compromise the whole machine, so kernel updates are urgent.

### User mode
- What it is / does: Restricted mode where normal applications run with their own virtual memory.
- Example / where you see it: `Browser, word processor, game`
- Practical and security note: A crash normally kills only that application.

### Kernel mode
- What it is / does: Privileged mode where the kernel and many drivers run with access to system memory and hardware.
- Example / where you see it: `Device drivers, kernel modules`
- Practical and security note: A faulty or malicious driver can crash or own the system.

### System call
- What it is / does: A controlled request from a program to the kernel, such as open a file or create a process.
- Example / where you see it: `open(), read(), write() on Linux`
- Practical and security note: Attackers abuse system calls after gaining code execution; defenders monitor unusual patterns.

### Driver
- What it is / does: Software that lets the OS talk to a specific hardware device.
- Example / where you see it: `Graphics, network and printer drivers`
- Practical and security note: Old drivers are a common privilege-escalation path; keep them updated from the vendor.

### Firmware
- What it is / does: Low-level software stored on hardware that starts before the OS.
- Example / where you see it: `UEFI, router firmware, SSD firmware`
- Practical and security note: Compromised firmware survives OS reinstall; verify vendor updates and Secure Boot.

### Bootloader
- What it is / does: Program that loads the kernel at startup.
- Example / where you see it: `Windows Boot Manager, GRUB, iBoot`
- Practical and security note: Boot integrity checks stop tampered kernels from loading.

### UEFI
- What it is / does: Modern firmware interface that initialises hardware and starts the bootloader.
- Example / where you see it: `UEFI settings screen`
- Practical and security note: Protect firmware settings with a password on shared machines.

### Secure Boot
- What it is / does: UEFI feature that only runs boot code signed by trusted keys.
- Example / where you see it: `Windows and many Linux installs`
- Practical and security note: Turning it off weakens protection against bootkits.

### TPM
- What it is / does: A chip or firmware module that stores keys and measures boot state.
- Example / where you see it: `BitLocker with TPM`
- Practical and security note: Measured boot helps detect tampering before secrets are released.

### Process
- What it is / does: A running instance of a program with its own memory, handles and at least one thread.
- Example / where you see it: `chrome.exe, sshd, systemd`
- Practical and security note: Know which process owns a network connection before calling it suspicious.

### Thread
- What it is / does: The smallest unit the scheduler runs; threads inside one process share its memory.
- Example / where you see it: `Browser tab and rendering threads`
- Practical and security note: Shared memory makes threads fast but race conditions possible.

### PID
- What it is / does: Process ID, a number the OS gives each running process.
- Example / where you see it: `PID 1 is init/systemd on Linux`
- Practical and security note: PIDs are reused after a process exits; record time as well as PID in notes.

### Parent process
- What it is / does: The process that created another process.
- Example / where you see it: `Shell starts ls; services.exe starts Windows services`
- Practical and security note: Unexpected parent-child pairs, such as Office starting PowerShell, are a classic alert.

### Process state
- What it is / does: Ready, running, waiting/blocked, stopped or terminated.
- Example / where you see it: `Task Manager and ps output`
- Practical and security note: Many waiting processes can mean disk or network trouble, not CPU trouble.

### Scheduler
- What it is / does: Kernel component that decides which ready thread runs on each CPU core.
- Example / where you see it: `Round robin and priority scheduling`
- Practical and security note: Starvation happens when a low-priority task never gets CPU time.

### Context switch
- What it is / does: Saving one thread state and loading another so the CPU can change work.
- Example / where you see it: `Thousands per second on a busy system`
- Practical and security note: Excessive switching wastes CPU; measure before tuning.

### Interrupt
- What it is / does: A signal that hardware or software needs attention now.
- Example / where you see it: `Keyboard press, network packet arrival`
- Practical and security note: Interrupt storms can freeze a system; drivers are a frequent cause.

### Virtual memory
- What it is / does: Each process sees its own large address space, mapped to real RAM and disk by the OS.
- Example / where you see it: `4 GB process on a smaller RAM machine`
- Practical and security note: Isolation stops one process reading another process memory directly.

### Page
- What it is / does: A fixed-size block of virtual memory, commonly 4 KB.
- Example / where you see it: `Page tables map pages to frames`
- Practical and security note: Page-level permissions mark code executable and data non-executable.

### Page fault
- What it is / does: A process touches a page that is not currently in RAM.
- Example / where you see it: `First access after program start`
- Practical and security note: A few faults are normal; constant faults mean memory pressure and thrashing.

### Swap / page file
- What it is / does: Disk space used when RAM is full.
- Example / where you see it: `Linux swap partition, Windows pagefile.sys`
- Practical and security note: Swap can contain secrets; encrypt the disk.

### Thrashing
- What it is / does: The system spends more time paging than doing useful work.
- Example / where you see it: `Disk at 100 percent, everything slow`
- Practical and security note: Fix by closing programs or adding RAM, not by disabling swap blindly.

### File system
- What it is / does: Rules for storing files, folders, names, owners, permissions and timestamps on disk.
- Example / where you see it: `NTFS, ext4, APFS`
- Practical and security note: Permission support differs; FAT32 has almost none.

### Journaling
- What it is / does: The file system logs changes so it can recover after a crash.
- Example / where you see it: `NTFS, ext4, APFS`
- Practical and security note: Journaling protects structure, not your deleted file contents.

### Path
- What it is / does: The address of a file or folder.
- Example / where you see it: `C:\Users\Name\file.txt and /home/name/file.txt`
- Practical and security note: Relative paths depend on the current folder; scripts should use full paths for safety.

### Symbolic link
- What it is / does: A file that points to another path.
- Example / where you see it: `ln -s target link`
- Practical and security note: Links can trick programs into writing outside intended folders; validate targets.

### Hard link
- What it is / does: Another name for the same file data on the same file system.
- Example / where you see it: `ln original copy-name`
- Practical and security note: Deleting one name does not delete data while another name remains.

### Service / daemon
- What it is / does: A background program that provides a function without a visible window.
- Example / where you see it: `Windows Update service, sshd daemon`
- Practical and security note: Disable services you do not need; each one is code an attacker can reach.

### Socket
- What it is / does: An endpoint for network communication, identified by IP address and port.
- Example / where you see it: `192.168.1.10:443`
- Practical and security note: Listening sockets show what a machine offers to the network.

### Port
- What it is / does: A number that separates services on one IP address.
- Example / where you see it: `22 SSH, 80 HTTP, 443 HTTPS, 53 DNS`
- Practical and security note: Open ports should match the machine role; investigate surprises.

### User account
- What it is / does: An identity the OS uses for login and permission decisions.
- Example / where you see it: `Standard user, administrator, root`
- Practical and security note: Shared accounts destroy accountability; give each person their own.

### Group
- What it is / does: A collection of accounts given permissions together.
- Example / where you see it: `Administrators, sudo, Developers`
- Practical and security note: Grant access to groups, not to individuals one by one.

### Authentication
- What it is / does: Proving who you are, usually password plus a second factor.
- Example / where you see it: `Password, smart card, fingerprint`
- Practical and security note: Weak or reused passwords defeat strong permissions.

### Authorisation
- What it is / does: Deciding what an authenticated identity may do.
- Example / where you see it: `ACL, sudoers, app permissions`
- Practical and security note: Authentication success must never mean unlimited access.

### ACL
- What it is / does: Access control list: who may read, write or execute an object.
- Example / where you see it: `NTFS permissions, Linux ACLs`
- Practical and security note: Deny entries and inheritance cause confusing results; test effective access.

### Least privilege
- What it is / does: Give only the access needed for the task, only for as long as needed.
- Example / where you see it: `Standard daily account, temporary elevation`
- Practical and security note: This single habit limits malware and mistakes more than most tools.

### Privilege escalation
- What it is / does: Gaining higher rights than intended.
- Example / where you see it: `Standard user to administrator or root`
- Practical and security note: Patch, remove excess rights and watch for known escalation paths.

### Sandbox
- What it is / does: Isolation that limits what a program can touch even if it is compromised.
- Example / where you see it: `Browser sandbox, Android app sandbox`
- Practical and security note: Sandbox escapes are valuable bugs; keep sandboxed apps updated.

### Virtual machine
- What it is / does: A software computer running its own OS on a hypervisor.
- Example / where you see it: `Kali VM on Windows host`
- Practical and security note: Snapshots make practice safe; shared folders can leak between host and guest.

### Container
- What it is / does: Isolated application environment sharing the host kernel.
- Example / where you see it: `Docker container`
- Practical and security note: Containers are not full VMs; a kernel bug affects all containers.

### Hypervisor type 1
- What it is / does: Runs directly on hardware.
- Example / where you see it: `ESXi, Hyper-V Server, KVM host`
- Practical and security note: Protect the management interface like a domain controller.

### Hypervisor type 2
- What it is / does: Runs as an application on a host OS.
- Example / where you see it: `VirtualBox, VMware Workstation`
- Practical and security note: Host compromise means guest compromise.

### Log
- What it is / does: A time-stamped record of events.
- Example / where you see it: `Windows Event Log, Linux journal`
- Practical and security note: Logs only help if clocks are correct and someone reads them.

### Patch
- What it is / does: An update that fixes bugs, including security holes.
- Example / where you see it: `Windows Update, apt upgrade`
- Practical and security note: Unpatched known holes are the easiest way in.

### Backup
- What it is / does: A separate copy of data you can restore.
- Example / where you see it: `3-2-1 backup rule`
- Practical and security note: Ransomware targets backups; keep one copy offline or immutable.

### Encryption at rest
- What it is / does: Disk or file encryption so stolen media cannot be read.
- Example / where you see it: `BitLocker, LUKS, FileVault`
- Practical and security note: Encryption does not help while the machine is unlocked and logged in.

### Race condition
- What it is / does: Result depends on timing of two operations.
- Example / where you see it: `Check-then-use file race`
- Practical and security note: Use locking and atomic operations in code and scripts.

### Mutex
- What it is / does: Lock allowing one thread at a time into a critical section.
- Example / where you see it: `Database write lock`
- Practical and security note: Forgetting to release a mutex can deadlock the program.

### Semaphore
- What it is / does: Counter-based signalling between threads or processes.
- Example / where you see it: `Producer-consumer queue`
- Practical and security note: Counting errors cause stalls or overruns.

### Deadlock
- What it is / does: Two or more tasks each wait for a resource the other holds.
- Example / where you see it: `Process A waits for B, B waits for A`
- Practical and security note: Prevention: consistent lock order and timeouts.

### Starvation
- What it is / does: A task waits forever because others always go first.
- Example / where you see it: `Low-priority job never runs`
- Practical and security note: Aging slowly raises priority to prevent starvation.

### Batch processing
- What it is / does: Jobs run in groups without user interaction.
- Example / where you see it: `Nightly report job`
- Practical and security note: Batch accounts often hold broad rights; scope them tightly.

### Time sharing
- What it is / does: Many users share CPU in rapid slices.
- Example / where you see it: `Multi-user Linux server`
- Practical and security note: Isolate users so one cannot read another home folder.

### Multitasking
- What it is / does: Switching quickly so many programs appear to run together.
- Example / where you see it: `Desktop with browser and editor`
- Practical and security note: Background tasks can hide malware; review startup items.

### Real-time scheduling
- What it is / does: Deadlines are guaranteed by design.
- Example / where you see it: `Motor controller, medical device`
- Practical and security note: Missing a deadline can be a safety failure, not just slowness.

### Monolithic kernel
- What it is / does: Most OS services run in kernel mode in one large core.
- Example / where you see it: `Linux, Windows NT family`
- Practical and security note: Fast, but a driver bug can crash everything.

### Microkernel
- What it is / does: Only minimal functions in kernel mode; services run as user processes.
- Example / where you see it: `QNX, some research systems`
- Practical and security note: Better isolation, more message-passing overhead.

### Hybrid kernel
- What it is / does: Mix of monolithic and microkernel ideas.
- Example / where you see it: `macOS XNU, Windows NT design`
- Practical and security note: Marketing labels matter less than patching and isolation features.

### API
- What it is / does: The interface programs use to request services from libraries or the OS.
- Example / where you see it: `Win32 API, POSIX API`
- Practical and security note: Undocumented APIs are abused by malware to hide.

### ABI
- What it is / does: Binary-level rules for how compiled programs talk to the OS.
- Example / where you see it: `x86-64 Linux ABI`
- Practical and security note: Wrong architecture binaries simply will not run.

### Environment variable
- What it is / does: Named value passed to programs, such as PATH.
- Example / where you see it: `PATH, HOME, TEMP`
- Practical and security note: Attackers modify PATH to hijack program loading; use full paths in privileged scripts.

### PATH
- What it is / does: List of folders searched when you type a command name.
- Example / where you see it: `echo $PATH, echo %PATH%`
- Practical and security note: A writable folder early in PATH is a privilege risk.

### Shell
- What it is / does: Command interpreter between user and OS.
- Example / where you see it: `PowerShell, Bash, zsh`
- Practical and security note: Shell history can contain secrets; never type passwords as arguments.

### Script
- What it is / does: A text file of commands run by an interpreter.
- Example / where you see it: `PowerShell .ps1, Bash .sh`
- Practical and security note: Sign or restrict scripts on production systems; review before running.

### Package manager
- What it is / does: Tool that installs, updates and removes software with dependencies.
- Example / where you see it: `apt, winget, Homebrew`
- Practical and security note: Only use trusted repositories; verify signatures.

### Repository
- What it is / does: A signed collection of packages a manager downloads from.
- Example / where you see it: `Ubuntu archive, Microsoft winget source`
- Practical and security note: A rogue repository can deliver malware as updates.

### Dependency
- What it is / does: Software another program needs in order to run.
- Example / where you see it: `Library versions for an application`
- Practical and security note: Old dependencies carry old vulnerabilities; update the whole chain.

### Registry / configuration store
- What it is / does: Central place for system and application settings.
- Example / where you see it: `Windows Registry, /etc, macOS plist files`
- Practical and security note: Configuration changes are system changes; back up first.

### Time synchronisation
- What it is / does: Keeping the clock correct, usually with NTP.
- Example / where you see it: `w32time, systemd-timesyncd`
- Practical and security note: Wrong time breaks certificates, Kerberos and log correlation.

### Hostname
- What it is / does: The machine name on the network.
- Example / where you see it: `DESKTOP-01, kali, ubuntu-server`
- Practical and security note: Names leak role information; use neutral names externally.

### MAC address
- What it is / does: Hardware address of a network interface.
- Example / where you see it: `AA:BB:CC:DD:EE:FF`
- Practical and security note: Useful for inventory, weak as a security control because it can be spoofed.

### IP address
- What it is / does: Network address used to route packets.
- Example / where you see it: `192.168.1.10, 2001:db8::1`
- Practical and security note: Private addresses are not reachable from the internet without NAT or VPN.

### DNS
- What it is / does: Translates names to IP addresses.
- Example / where you see it: `example.com to an A or AAAA record`
- Practical and security note: DNS poisoning redirects users; use trusted resolvers and HTTPS.

### DHCP
- What it is / does: Automatically gives devices IP settings.
- Example / where you see it: `Home router assigning addresses`
- Practical and security note: Rogue DHCP servers can redirect all traffic.

### Gateway
- What it is / does: The router address used to leave the local network.
- Example / where you see it: `192.168.1.1`
- Practical and security note: Wrong gateway means local works, internet does not.

### Firewall
- What it is / does: Filters network traffic by rules.
- Example / where you see it: `Windows Defender Firewall, nftables`
- Practical and security note: Default-deny inbound is the safe starting point.

### NAT
- What it is / does: Translates private addresses to a public address.
- Example / where you see it: `Home router internet sharing`
- Practical and security note: NAT is not a firewall, even though it hides internal addresses.

### VPN
- What it is / does: Encrypted tunnel across an untrusted network.
- Example / where you see it: `WireGuard, OpenVPN, IPsec`
- Practical and security note: A VPN shifts trust to the VPN operator; it does not make you anonymous.

## 1.4 Scheduling calculations

Arrival time is when a process joins the ready queue. Burst time is CPU time it needs. Completion
time is when it finishes. Turnaround time equals completion minus arrival. Waiting time equals
turnaround minus burst. These five numbers appear in interviews and explain why one long job can
make many short jobs feel slow.

| Process | Arrival | Burst | Completion (FCFS) | Turnaround | Waiting |
| --- | --- | --- | --- | --- | --- |
| P1 | 0 | 5 | 5 | 5 | 0 |
| P2 | 1 | 3 | 8 | 7 | 4 |
| P3 | 2 | 1 | 9 | 7 | 6 |

Average waiting time in that first-come-first-served example is (0+4+6)/3 = 3.33 time units.
Shortest-job-first would run P3 before P2 and reduce average waiting, but the OS cannot know future
burst times perfectly. Round robin gives each process a small quantum, for example 2 units, which
keeps interactive programs responsive. Priority scheduling needs aging so low-priority work
eventually runs.

- FCFS: simple, fair by arrival, bad when a long job is first.
- SJF/SRTF: best average waiting, needs burst estimates, can starve long jobs.
- Round robin: good response time, quantum size is the trade-off.
- Priority: important work first, aging prevents starvation.
- Multilevel feedback queue: moves CPU-heavy jobs down, keeps interactive jobs responsive.

## 1.5 Memory and paging in practice

The CPU uses virtual addresses. The memory management unit translates them through page tables. If
the page is in RAM, work continues. If not, a page fault asks the OS to load it from disk or create
it. Copy-on-write lets a new process share pages until one side writes, which makes process creation
cheap. Address space layout randomisation (ASLR) places code and data at unpredictable addresses so
exploits cannot rely on fixed locations. Data execution prevention marks data pages non-executable
so injected bytes cannot simply run.

| Protection | What it stops | Where you meet it |
| --- | --- | --- |
| ASLR | Exploits guessing fixed addresses | Windows, Linux, macOS, Android, iOS |
| DEP / NX | Running code from data memory | All modern desktop and mobile OS |
| Stack canary | Simple stack buffer overflow return-address overwrite | Compiled native programs |
| Code signing | Running tampered or unknown code | macOS Gatekeeper, iOS, Android, Windows drivers |
| Sandbox | Compromised app reaching everything | Browsers and mobile apps |
| Secure Boot | Tampered bootloader or kernel | UEFI PCs, phones, Macs |

## 1.6 Boot sequence

- Power on: firmware initialises CPU, memory and devices.
- UEFI or phone boot ROM verifies the next stage signature.
- Bootloader loads kernel and initial RAM disk or system image.
- Kernel initialises drivers, mounts root file system and starts the first process.
- Init system (systemd, launchd, Windows Session Manager and services) starts services.
- Login screen or service-ready state appears; logs record each stage.

If a machine fails before the login screen, think firmware, disk, bootloader or driver. If it fails
after login, think profile, startup programs and user services. That one distinction saves hours of
random repair.

# Part 2: Windows

## 2.1 Architecture and editions

Modern Windows uses the NT kernel family. The kernel, hardware abstraction layer and many drivers
run in kernel mode. System processes such as System, Registry, smss.exe, csrss.exe, wininit.exe,
services.exe and lsass.exe prepare sessions, services and security. Explorer provides the desktop
shell. The registry stores configuration. NTFS stores files with ACLs, journaling, compression and
encryption support.

| Edition / role | Typical use | Note |
| --- | --- | --- |
| Windows Home | Personal laptops | No domain join, fewer management controls |
| Windows Pro | Business and lab PCs | BitLocker, Hyper-V, Remote Desktop host, Group Policy |
| Windows Enterprise | Large organisations | Advanced management and security features |
| Windows Server | Domain, file, web and application roles | Server Core removes most GUI to reduce attack surface |
| Windows IoT / LTSC | Fixed-purpose devices | Long support, limited feature change |

## 2.2 Important paths

### C:\Windows
- What it is / does: Operating system files. Do not delete or rename items here.
- Example / where you see it: `C:\Windows`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Windows\System32
- What it is / does: Core 64-bit system binaries and libraries on 64-bit Windows.
- Example / where you see it: `C:\Windows\System32`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Windows\SysWOW64
- What it is / does: 32-bit system files on 64-bit Windows; the name confuses everyone once.
- Example / where you see it: `C:\Windows\SysWOW64`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Program Files
- What it is / does: Installed 64-bit applications; standard users normally cannot modify it.
- Example / where you see it: `C:\Program Files`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Program Files (x86)
- What it is / does: Installed 32-bit applications.
- Example / where you see it: `C:\Program Files (x86)`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\ProgramData
- What it is / does: Application data shared by all users; malware likes writable subfolders here.
- Example / where you see it: `C:\ProgramData`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Users\<name>
- What it is / does: One user profile: Desktop, Documents, Downloads and AppData.
- Example / where you see it: `C:\Users\<name>`
- Practical and security note: Check owner and permissions before trusting a file found here.

### AppData\Roaming
- What it is / does: Per-user settings that can roam in managed networks.
- Example / where you see it: `AppData\Roaming`
- Practical and security note: Check owner and permissions before trusting a file found here.

### AppData\Local
- What it is / does: Per-user local data and caches; many updaters run from here.
- Example / where you see it: `AppData\Local`
- Practical and security note: Check owner and permissions before trusting a file found here.

### AppData\Local\Temp
- What it is / does: Temporary files; frequent malware staging location.
- Example / where you see it: `AppData\Local\Temp`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Windows\Temp
- What it is / does: System temporary folder.
- Example / where you see it: `C:\Windows\Temp`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Windows\System32\drivers\etc\hosts
- What it is / does: Local name-to-IP overrides checked before DNS.
- Example / where you see it: `C:\Windows\System32\drivers\etc\hosts`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Windows\System32\config
- What it is / does: Registry hive files such as SAM, SYSTEM and SOFTWARE.
- Example / where you see it: `C:\Windows\System32\config`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\Windows\Prefetch
- What it is / does: Launch traces that help performance and forensics.
- Example / where you see it: `C:\Windows\Prefetch`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\$Recycle.Bin
- What it is / does: Deleted-file storage per drive.
- Example / where you see it: `C:\$Recycle.Bin`
- Practical and security note: Check owner and permissions before trusting a file found here.

### C:\System Volume Information
- What it is / does: Restore points and system data; restricted access.
- Example / where you see it: `C:\System Volume Information`
- Practical and security note: Check owner and permissions before trusting a file found here.

## 2.3 Users, groups and permissions

Windows identifies accounts with security identifiers (SIDs). NTFS and registry objects carry
security descriptors with owner and discretionary ACLs. Permissions can be inherited from a parent
folder. Effective access is the combination of allow and deny entries, group membership and
privileges. The built-in SYSTEM account is more powerful than a local administrator for many local
operations. Administrator approval mode (UAC) runs admin users with a standard token until elevation
is approved.

| Account or group | Power | Safe practice |
| --- | --- | --- |
| Standard user | Own files and settings | Use for daily work and browsing |
| Administrators | Full local control after elevation | Few members, strong unique passwords, MFA where possible |
| SYSTEM | Operating system itself | Never run user programs as SYSTEM for convenience |
| Guest | Very limited, usually disabled | Keep disabled |
| Remote Desktop Users | May log on remotely | Add only named people who need it |
| Backup Operators | Can bypass file permissions for backup | Treat as highly privileged |

- Rename or disable unused built-in accounts according to policy.
- Use a separate admin account; do not browse or read mail as admin.
- Local Administrator Password Solution (LAPS) gives each machine a unique admin password in managed networks.
- Check effective access in Properties, Security, Advanced when inheritance confuses you.

## 2.4 Registry

The registry is a hierarchical database of keys, subkeys and values. HKEY_LOCAL_MACHINE holds
machine-wide settings. HKEY_CURRENT_USER holds the signed-in user settings. HKEY_CLASSES_ROOT holds
file associations and COM registration. HKEY_USERS holds loaded user hives. HKEY_CURRENT_CONFIG is a
view of current hardware profile settings. Edit only with a backup or restore point; a wrong value
can stop logon or services.

### HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
- What it is / does: Programs started at user logon for all users.
- Example / where you see it: `reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKCU\Software\Microsoft\Windows\CurrentVersion\Run
- What it is / does: Programs started at logon for the current user.
- Example / where you see it: `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKLM\SYSTEM\CurrentControlSet\Services
- What it is / does: Service and driver configuration, image paths and start types.
- Example / where you see it: `reg query "HKLM\SYSTEM\CurrentControlSet\Services"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
- What it is / does: Logon shell and userinit values; tampering here is serious.
- Example / where you see it: `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKLM\SYSTEM\CurrentControlSet\Control\Lsa
- What it is / does: Local security authority settings.
- Example / where you see it: `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders
- What it is / does: Locations of Desktop, Documents and similar folders.
- Example / where you see it: `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKLM\SOFTWARE\Policies
- What it is / does: Machine policy settings written by Group Policy.
- Example / where you see it: `reg query "HKLM\SOFTWARE\Policies"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKCU\Software\Policies
- What it is / does: User policy settings.
- Example / where you see it: `reg query "HKCU\Software\Policies"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
- What it is / does: Machine environment variables such as Path.
- Example / where you see it: `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

### HKCU\Environment
- What it is / does: User environment variables.
- Example / where you see it: `reg query "HKCU\Environment"`
- Practical and security note: Export the key before changing it; compare against a known-good machine.

## 2.5 Services to recognise

### Windows Update (wuauserv)
- What it is / does: Downloads and installs updates.
- Example / where you see it: `Get-Service`
- Practical and security note: Disabling it leaves known holes open.

### Microsoft Defender Antivirus (WinDefend)
- What it is / does: Real-time malware protection.
- Example / where you see it: `Get-Service`
- Practical and security note: Tamper protection should stay on.

### Windows Firewall (mpssvc)
- What it is / does: Host firewall policy enforcement.
- Example / where you see it: `Get-Service`
- Practical and security note: Keep profiles enabled, especially Public.

### Event Log (EventLog)
- What it is / does: Records system, security and application events.
- Example / where you see it: `Get-Service`
- Practical and security note: If it stops, visibility stops; alert on failure.

### Task Scheduler (Schedule)
- What it is / does: Runs scheduled jobs.
- Example / where you see it: `Get-Service`
- Practical and security note: Review tasks that run scripts from user-writable folders.

### Remote Desktop Services (TermService)
- What it is / does: Allows remote desktop sessions.
- Example / where you see it: `Get-Service`
- Practical and security note: Expose only through VPN or gateway with MFA.

### Server (LanmanServer)
- What it is / does: SMB file and print sharing.
- Example / where you see it: `Get-Service`
- Practical and security note: Disable sharing where not needed; patch SMB urgently.

### Workstation (LanmanWorkstation)
- What it is / does: SMB client connections.
- Example / where you see it: `Get-Service`
- Practical and security note: Map drives with least-privilege accounts.

### DNS Client (Dnscache)
- What it is / does: Caches DNS answers.
- Example / where you see it: `Get-Service`
- Practical and security note: Flush cache when testing name changes.

### DHCP Client (Dhcp)
- What it is / does: Obtains IP configuration.
- Example / where you see it: `Get-Service`
- Practical and security note: Static servers should not depend on it unexpectedly.

### Print Spooler (Spooler)
- What it is / does: Printing queue management.
- Example / where you see it: `Get-Service`
- Practical and security note: Historic privilege-escalation target; disable on servers that never print.

### Windows Remote Management (WinRM)
- What it is / does: Remote PowerShell management.
- Example / where you see it: `Get-Service`
- Practical and security note: Restrict sources and use HTTPS listeners where possible.

### Background Intelligent Transfer (BITS)
- What it is / does: Background downloads for updates and apps.
- Example / where you see it: `Get-Service`
- Practical and security note: Abused for stealthy downloads; monitor unusual jobs.

### Cryptographic Services (CryptSvc)
- What it is / does: Certificate and signature verification support.
- Example / where you see it: `Get-Service`
- Practical and security note: Failures break updates and signed code checks.

### Security Accounts Manager (SamSs)
- What it is / does: Local account database access.
- Example / where you see it: `Get-Service`
- Practical and security note: Protect SAM and SYSTEM hives from offline theft.

### Local Security Authority (LSASS process)
- What it is / does: Authentication and credential handling.
- Example / where you see it: `Get-Service`
- Practical and security note: Enable Credential Guard and LSA protection on supported systems.

### Windows Time (W32Time)
- What it is / does: Clock synchronisation.
- Example / where you see it: `Get-Service`
- Practical and security note: Kerberos and certificates fail with large clock skew.

### Group Policy Client (gpsvc)
- What it is / does: Applies domain and local policy.
- Example / where you see it: `Get-Service`
- Practical and security note: Policy failure means hardening may silently not apply.

### Windows Search (WSearch)
- What it is / does: Indexing for search.
- Example / where you see it: `Get-Service`
- Practical and security note: Index databases can contain sensitive file text.

### SysMain
- What it is / does: Preloads frequently used applications.
- Example / where you see it: `Get-Service`
- Practical and security note: Can cause disk load on weak hardware; measure first.

## 2.6 Event Log essentials

| Event ID | Meaning | First check |
| --- | --- | --- |
| 4624 | Successful logon | Logon type, source address, account |
| 4625 | Failed logon | Repeated failures suggest password guessing |
| 4634 | Logoff | Pair with 4624 for session length |
| 4648 | Logon with explicit credentials | Run-as activity and lateral movement |
| 4672 | Special privileges assigned at logon | Admin-equivalent session started |
| 4688 | New process created | Parent process and command line if auditing enabled |
| 4698 | Scheduled task created | Task name, author and action |
| 4720 | User account created | Who created it and why |
| 4732 | Member added to security group | Privilege change approval |
| 7045 | Service installed | Image path and account; classic persistence |
| 1102 | Audit log cleared | Treat as high severity until explained |
| 4104 | PowerShell script block logged | Review script content for malicious code |
| 1 | Sysmon process create (if Sysmon installed) | Hashes, parent, command line |
| 3 | Sysmon network connection | Destination, port and process |

Enable command-line process auditing and PowerShell script-block logging on managed machines.
Forward logs off the machine; an attacker with admin rights can clear local logs. Correct time
synchronisation makes correlation possible.

## 2.7 Windows command catalogue: CMD and built-in tools

### `whoami`
- What it is / does: Shows current user name.
- Example / where you see it: `whoami`
- Practical and security note: Confirm identity before privileged work.

### `whoami /all`
- What it is / does: User, groups, privileges and logon ID.
- Example / where you see it: `whoami /all`
- Practical and security note: Check whether you are elevated and which groups apply.

### `hostname`
- What it is / does: Computer name.
- Example / where you see it: `hostname`
- Practical and security note: Record it in lab notes and tickets.

### `ipconfig`
- What it is / does: IP, mask and gateway per adapter.
- Example / where you see it: `ipconfig /all`
- Practical and security note: /all also shows DNS, DHCP and MAC address.

### `ipconfig /flushdns`
- What it is / does: Clears DNS resolver cache.
- Example / where you see it: `ipconfig /flushdns`
- Practical and security note: Use after hosts or DNS changes.

### `ping`
- What it is / does: Tests reachability with ICMP echo.
- Example / where you see it: `ping 192.168.1.1`
- Practical and security note: No reply does not prove a host is down; ICMP may be blocked.

### `tracert`
- What it is / does: Shows route hops to a destination.
- Example / where you see it: `tracert example.com`
- Practical and security note: Slow hops show where delay begins.

### `nslookup`
- What it is / does: Queries DNS manually.
- Example / where you see it: `nslookup example.com`
- Practical and security note: Compare answers from different resolvers when suspicious.

### `netstat -ano`
- What it is / does: Connections and listening ports with owning PID.
- Example / where you see it: `netstat -ano`
- Practical and security note: Match PID to process in Task Manager or tasklist.

### `arp -a`
- What it is / does: Shows IP-to-MAC cache.
- Example / where you see it: `arp -a`
- Practical and security note: Unexpected gateway MAC changes can indicate spoofing on a LAN.

### `route print`
- What it is / does: Routing table.
- Example / where you see it: `route print`
- Practical and security note: Wrong default route explains local-only connectivity.

### `tasklist`
- What it is / does: Running processes and PIDs.
- Example / where you see it: `tasklist /svc`
- Practical and security note: /svc shows services inside each process.

### `taskkill`
- What it is / does: Ends a process by PID or image name.
- Example / where you see it: `taskkill /PID 1234 /F`
- Practical and security note: Force kill can lose unsaved data; confirm PID first.

### `sc query`
- What it is / does: Queries service state.
- Example / where you see it: `sc query WinDefend`
- Practical and security note: Use sc qc to see binary path and start type.

### `net user`
- What it is / does: Lists or manages local users.
- Example / where you see it: `net user`
- Practical and security note: Admin rights needed for changes; audit new accounts.

### `net localgroup administrators`
- What it is / does: Lists local administrators.
- Example / where you see it: `net localgroup administrators`
- Practical and security note: Unexpected members are a red flag.

### `net share`
- What it is / does: Lists shared folders.
- Example / where you see it: `net share`
- Practical and security note: Remove shares that no longer have an owner.

### `net use`
- What it is / does: Maps or lists network drives.
- Example / where you see it: `net use`
- Practical and security note: Saved credentials to old servers are a risk.

### `systeminfo`
- What it is / does: OS version, patches, hardware summary.
- Example / where you see it: `systeminfo`
- Practical and security note: Useful first page of a support report.

### `ver`
- What it is / does: Windows version.
- Example / where you see it: `ver`
- Practical and security note: Quick check in scripts.

### `dir`
- What it is / does: Lists folder contents.
- Example / where you see it: `dir /a`
- Practical and security note: /a shows hidden and system files.

### `cd`
- What it is / does: Changes or shows current folder.
- Example / where you see it: `cd`
- Practical and security note: Scripts should not assume the starting folder.

### `mkdir / rmdir`
- What it is / does: Creates or removes folders.
- Example / where you see it: `mkdir Lab`
- Practical and security note: Quote paths with spaces.

### `copy / xcopy / robocopy`
- What it is / does: Copies files; robocopy is robust for folders.
- Example / where you see it: `robocopy Source Dest /E`
- Practical and security note: Test robocopy with /L before mirror options that delete.

### `del`
- What it is / does: Deletes files.
- Example / where you see it: `del file.txt`
- Practical and security note: No recycle bin from command line; double-check wildcards.

### `ren`
- What it is / does: Renames a file or folder.
- Example / where you see it: `ren old.txt new.txt`
- Practical and security note: Renaming system files can break services.

### `type`
- What it is / does: Prints a text file.
- Example / where you see it: `type notes.txt`
- Practical and security note: Large binary files will flood the terminal.

### `findstr`
- What it is / does: Searches text in files or output.
- Example / where you see it: `findstr /i error log.txt`
- Practical and security note: Useful for quick log triage.

### `attrib`
- What it is / does: Shows or changes file attributes.
- Example / where you see it: `attrib +h file.txt`
- Practical and security note: Hidden is not a security control.

### `icacls`
- What it is / does: Shows or changes NTFS ACLs.
- Example / where you see it: `icacls C:\Data`
- Practical and security note: Save ACLs before bulk changes.

### `takeown`
- What it is / does: Takes ownership of files.
- Example / where you see it: `takeown /f file.txt`
- Practical and security note: Admin tool; ownership changes affect auditing.

### `cipher`
- What it is / does: Encrypts files or wipes free space.
- Example / where you see it: `cipher /w:C:\Folder`
- Practical and security note: Wiping free space is slow; use only when required.

### `fsutil`
- What it is / does: File system utilities.
- Example / where you see it: `fsutil volume diskfree C:`
- Practical and security note: Some options need admin and can harm volumes.

### `chkdsk`
- What it is / does: Checks disk and file system errors.
- Example / where you see it: `chkdsk C: /scan`
- Practical and security note: Schedule repairs carefully on production machines.

### `sfc /scannow`
- What it is / does: Repairs protected system files.
- Example / where you see it: `sfc /scannow`
- Practical and security note: Run after malware cleanup or update failure.

### `DISM`
- What it is / does: Services Windows image health.
- Example / where you see it: `DISM /Online /Cleanup-Image /RestoreHealth`
- Practical and security note: Needs a valid repair source; be patient.

### `driverquery`
- What it is / does: Lists installed drivers.
- Example / where you see it: `driverquery /v`
- Practical and security note: Old third-party drivers deserve review.

### `pnputil`
- What it is / does: Manages driver packages.
- Example / where you see it: `pnputil /enum-drivers`
- Practical and security note: Removing driver packages can break hardware.

### `powercfg`
- What it is / does: Power plans and battery reports.
- Example / where you see it: `powercfg /batteryreport`
- Practical and security note: Useful for laptop health checks.

### `shutdown`
- What it is / does: Shuts down or restarts, locally or remotely.
- Example / where you see it: `shutdown /r /t 0`
- Practical and security note: Warn users; unsaved work is lost.

### `logoff`
- What it is / does: Ends the current session.
- Example / where you see it: `logoff`
- Practical and security note: Locks credential exposure from an unattended session.

### `mstsc`
- What it is / does: Remote Desktop client.
- Example / where you see it: `mstsc /v:server`
- Practical and security note: Verify server identity warnings; do not click through blindly.

### `reg query`
- What it is / does: Reads registry keys and values.
- Example / where you see it: `reg query HKCU\Environment`
- Practical and security note: Reading is safe; writing needs backup.

### `reg add / reg delete`
- What it is / does: Writes or removes registry values.
- Example / where you see it: `reg add ...`
- Practical and security note: Export first; one wrong value can break logon.

### `schtasks`
- What it is / does: Lists and manages scheduled tasks.
- Example / where you see it: `schtasks /query /fo LIST /v`
- Practical and security note: Review tasks running from Temp or AppData.

### `wevtutil`
- What it is / does: Queries and exports event logs.
- Example / where you see it: `wevtutil qe Security /c:20 /f:text`
- Practical and security note: Security log needs elevation.

### `gpresult`
- What it is / does: Shows applied Group Policy.
- Example / where you see it: `gpresult /r`
- Practical and security note: Explains why a setting keeps reverting.

### `gpupdate`
- What it is / does: Refreshes Group Policy.
- Example / where you see it: `gpupdate /force`
- Practical and security note: Some policies need logoff or restart.

### `wmic`
- What it is / does: Legacy management queries; deprecated.
- Example / where you see it: `wmic os get caption`
- Practical and security note: Prefer PowerShell CIM cmdlets on new systems.

### `certutil`
- What it is / does: Certificate and hashing utility.
- Example / where you see it: `certutil -hashfile file.zip SHA256`
- Practical and security note: Also abused to download files; monitor unusual use.

### `bitsadmin`
- What it is / does: Manages BITS transfer jobs.
- Example / where you see it: `bitsadmin /list`
- Practical and security note: Check for unknown download jobs.

### `runas`
- What it is / does: Runs a program as another user.
- Example / where you see it: `runas /user:Admin cmd`
- Practical and security note: Never share admin passwords for convenience.

### `set`
- What it is / does: Shows environment variables.
- Example / where you see it: `set PATH`
- Practical and security note: Check PATH for writable folders.

### `echo`
- What it is / does: Prints text or variable values.
- Example / where you see it: `echo %USERNAME%`
- Practical and security note: Useful in batch scripts and quick checks.

### `cls`
- What it is / does: Clears the console.
- Example / where you see it: `cls`
- Practical and security note: Cosmetic only.

### `help`
- What it is / does: Lists CMD commands.
- Example / where you see it: `help dir`
- Practical and security note: Built-in help works offline.

### `where`
- What it is / does: Finds program location in PATH.
- Example / where you see it: `where python`
- Practical and security note: Multiple results explain version confusion.

### `assoc / ftype`
- What it is / does: File associations and open commands.
- Example / where you see it: `assoc .txt`
- Practical and security note: Tampered associations can launch malware on double-click.

### `openfiles`
- What it is / does: Shows files opened through shares.
- Example / where you see it: `openfiles /query`
- Practical and security note: Needs configuration; useful before server maintenance.

### `quser / query session`
- What it is / does: Shows logon sessions.
- Example / where you see it: `quser`
- Practical and security note: Find forgotten admin sessions on servers.

### `msg`
- What it is / does: Sends a message to a session.
- Example / where you see it: `msg * Maintenance soon`
- Practical and security note: Use sparingly; requires appropriate rights.

## 2.8 PowerShell catalogue

PowerShell works with objects, not just text. A cmdlet returns objects with properties you can
filter, sort and export. Verb-Noun naming makes commands discoverable: Get-Service, Get-Process,
Get-WinEvent. The pipeline passes objects from one command to the next. Execution policy is a safety
rail against accidental scripts, not a security boundary against a determined attacker.

### `Get-Help`
- What it is / does: Shows help for a cmdlet.
- Example / where you see it: `Get-Help Get-Service -Examples`
- Practical and security note: Update help once, then it works offline.

### `Get-Command`
- What it is / does: Finds available commands.
- Example / where you see it: `Get-Command *service*`
- Practical and security note: Discovery beats guessing names.

### `Get-Process`
- What it is / does: Lists processes with CPU and memory.
- Example / where you see it: `Get-Process | Sort-Object CPU -Descending`
- Practical and security note: High CPU alone is not proof of malware.

### `Stop-Process`
- What it is / does: Stops a process.
- Example / where you see it: `Stop-Process -Id 1234`
- Practical and security note: Confirm identity; system processes may restart or crash Windows.

### `Get-Service`
- What it is / does: Lists services and state.
- Example / where you see it: `Get-Service | Where-Object Status -eq Running`
- Practical and security note: Filter output instead of scrolling hundreds of lines.

### `Start-Service / Stop-Service`
- What it is / does: Starts or stops a service.
- Example / where you see it: `Restart-Service Spooler`
- Practical and security note: Check dependencies before stopping production services.

### `Get-WinEvent`
- What it is / does: Reads event logs with filters.
- Example / where you see it: `Get-WinEvent -LogName Security -MaxEvents 20`
- Practical and security note: Use FilterHashtable for fast targeted queries.

### `Get-ChildItem`
- What it is / does: Lists files and folders; alias ls/dir.
- Example / where you see it: `Get-ChildItem -Recurse -Force`
- Practical and security note: Recursion into large trees is slow; scope the path.

### `Set-Location`
- What it is / does: Changes folder; alias cd.
- Example / where you see it: `Set-Location C:\Lab`
- Practical and security note: Tab completion prevents path typos.

### `Get-Content`
- What it is / does: Reads a text file.
- Example / where you see it: `Get-Content log.txt -Tail 50`
- Practical and security note: -Tail is ideal for fresh log lines.

### `Set-Content / Add-Content`
- What it is / does: Writes or appends text.
- Example / where you see it: `Add-Content notes.txt "done"`
- Practical and security note: Encoding matters for scripts shared across systems.

### `Copy-Item / Move-Item / Remove-Item`
- What it is / does: File operations.
- Example / where you see it: `Remove-Item file.txt -WhatIf`
- Practical and security note: Use -WhatIf before destructive bulk work.

### `New-Item`
- What it is / does: Creates files, folders or registry keys.
- Example / where you see it: `New-Item -ItemType Directory Lab`
- Practical and security note: Fails safely if the item already exists.

### `Test-Path`
- What it is / does: Checks whether a path exists.
- Example / where you see it: `Test-Path C:\Lab`
- Practical and security note: Use in scripts before reading files.

### `Get-FileHash`
- What it is / does: Computes file hash.
- Example / where you see it: `Get-FileHash file.zip -Algorithm SHA256`
- Practical and security note: Compare with vendor-published hashes.

### `Get-Acl`
- What it is / does: Shows ACL of a file or registry key.
- Example / where you see it: `Get-Acl C:\Data | Format-List`
- Practical and security note: Save output before permission changes.

### `Get-LocalUser`
- What it is / does: Lists local accounts.
- Example / where you see it: `Get-LocalUser`
- Practical and security note: Audit enabled accounts and last logon.

### `Get-LocalGroupMember`
- What it is / does: Lists group members.
- Example / where you see it: `Get-LocalGroupMember Administrators`
- Practical and security note: Unexpected admins need immediate explanation.

### `Get-NetIPAddress`
- What it is / does: Shows IP configuration.
- Example / where you see it: `Get-NetIPAddress -AddressFamily IPv4`
- Practical and security note: Replaces much ipconfig parsing.

### `Get-NetTCPConnection`
- What it is / does: Shows TCP connections with owning process.
- Example / where you see it: `Get-NetTCPConnection -State Listen`
- Practical and security note: Listening ports plus process names equal attack surface.

### `Test-NetConnection`
- What it is / does: Tests ping, port and route.
- Example / where you see it: `Test-NetConnection server -Port 443`
- Practical and security note: Better than guessing whether a port is open.

### `Resolve-DnsName`
- What it is / does: DNS lookup with record types.
- Example / where you see it: `Resolve-DnsName example.com -Type MX`
- Practical and security note: Check MX, TXT and CNAME during mail troubleshooting.

### `Get-CimInstance`
- What it is / does: Queries management data.
- Example / where you see it: `Get-CimInstance Win32_OperatingSystem`
- Practical and security note: Modern replacement for wmic.

### `Get-HotFix`
- What it is / does: Lists installed updates.
- Example / where you see it: `Get-HotFix`
- Practical and security note: Absence of a KB does not always mean unpatched; cumulative updates supersede.

### `Get-ComputerInfo`
- What it is / does: Detailed system summary.
- Example / where you see it: `Get-ComputerInfo`
- Practical and security note: Long output; select needed properties.

### `Get-ExecutionPolicy`
- What it is / does: Shows script execution policy.
- Example / where you see it: `Get-ExecutionPolicy -List`
- Practical and security note: Policy is not a malware defence by itself.

### `Set-ExecutionPolicy`
- What it is / does: Changes script policy.
- Example / where you see it: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`
- Practical and security note: Prefer signed scripts and narrow scope.

### `Invoke-WebRequest`
- What it is / does: Downloads web content.
- Example / where you see it: `Invoke-WebRequest https://example.com -OutFile page.html`
- Practical and security note: Heavily abused by malware; monitor in logs.

### `Invoke-Expression`
- What it is / does: Runs a string as code.
- Example / where you see it: `iex $code`
- Practical and security note: Avoid in production scripts; it hides what will run.

### `Start-Transcript`
- What it is / does: Records a PowerShell session to a file.
- Example / where you see it: `Start-Transcript lab.txt`
- Practical and security note: Great for lab evidence; may capture secrets if you type them.

### `Export-Csv`
- What it is / does: Writes objects to CSV.
- Example / where you see it: `Get-Service | Export-Csv services.csv`
- Practical and security note: Spreadsheets make audits repeatable.

### `ConvertTo-Json`
- What it is / does: Converts objects to JSON.
- Example / where you see it: `Get-Process | ConvertTo-Json`
- Practical and security note: Useful for tool integration.

### `Where-Object`
- What it is / does: Filters pipeline objects.
- Example / where you see it: `Where-Object CPU -gt 100`
- Practical and security note: The heart of PowerShell data work.

### `Select-Object`
- What it is / does: Chooses properties or first/last items.
- Example / where you see it: `Select-Object Name,Id -First 10`
- Practical and security note: Reduces noise before export.

### `Sort-Object`
- What it is / does: Sorts objects by property.
- Example / where you see it: `Sort-Object StartTime`
- Practical and security note: Combine with Select-Object for top-N lists.

### `Measure-Object`
- What it is / does: Counts, sums and averages.
- Example / where you see it: `Measure-Object -Sum Length`
- Practical and security note: Quick folder-size and log statistics.

### `Get-ScheduledTask`
- What it is / does: Lists scheduled tasks.
- Example / where you see it: `Get-ScheduledTask | Where-Object State -eq Ready`
- Practical and security note: Review actions and triggers, not just names.

### `Get-MpComputerStatus`
- What it is / does: Defender status.
- Example / where you see it: `Get-MpComputerStatus`
- Practical and security note: Check real-time protection and signature age.

### `Update-MpSignature`
- What it is / does: Updates Defender signatures.
- Example / where you see it: `Update-MpSignature`
- Practical and security note: Do this before scanning a suspect machine.

### `Start-MpScan`
- What it is / does: Runs a Defender scan.
- Example / where you see it: `Start-MpScan -ScanType QuickScan`
- Practical and security note: Full and offline scans find deeper persistence.

### `Get-BitLockerVolume`
- What it is / does: BitLocker encryption state.
- Example / where you see it: `Get-BitLockerVolume`
- Practical and security note: Recovery keys must be backed up before you need them.

### `Enable-BitLocker`
- What it is / does: Turns on volume encryption.
- Example / where you see it: `Enable-BitLocker -MountPoint C:`
- Practical and security note: Plan recovery-key storage first.

### `Get-WindowsOptionalFeature`
- What it is / does: Lists optional features.
- Example / where you see it: `Get-WindowsOptionalFeature -Online`
- Practical and security note: Remove features the role does not need.

### `Enable-WindowsOptionalFeature`
- What it is / does: Installs an optional feature.
- Example / where you see it: `Enable-WindowsOptionalFeature -Online -FeatureName TelnetClient`
- Practical and security note: Telnet is cleartext; prefer SSH.

### `Get-AppxPackage`
- What it is / does: Lists Store-style apps.
- Example / where you see it: `Get-AppxPackage *store*`
- Practical and security note: Remove bundled apps only with a tested policy.

### `winget`
- What it is / does: Windows package manager.
- Example / where you see it: `winget upgrade --all`
- Practical and security note: Review sources; keep applications patched.

### `Enter-PSSession`
- What it is / does: Interactive remote PowerShell.
- Example / where you see it: `Enter-PSSession -ComputerName server`
- Practical and security note: Use constrained endpoints and logging on servers.

### `Invoke-Command`
- What it is / does: Runs commands on remote machines.
- Example / where you see it: `Invoke-Command -ComputerName srv -ScriptBlock {hostname}`
- Practical and security note: Powerful fleet tool; one typo affects many machines.

### `New-PSSession`
- What it is / does: Creates a persistent remote session.
- Example / where you see it: `New-PSSession -ComputerName server`
- Practical and security note: Close sessions when finished.

### `Get-Credential`
- What it is / does: Prompts securely for credentials.
- Example / where you see it: `Get-Credential`
- Practical and security note: Never hard-code passwords in scripts.

### `ConvertTo-SecureString`
- What it is / does: Creates an encrypted string object.
- Example / where you see it: `Read-Host -AsSecureString`
- Practical and security note: SecureString is not a vault; protect the script and account.

## 2.9 Windows hardening checklist

- Keep Windows and applications updated; reboot when required.
- Daily account standard; separate admin account with unique password.
- BitLocker on laptops with recovery key backed up.
- Defender real-time and tamper protection on; firewall on for all profiles.
- Disable SMBv1, unused sharing, Remote Desktop if not needed, and Print Spooler on non-print servers.
- Enable LSA protection and Credential Guard where supported.
- PowerShell script-block logging and process command-line auditing on.
- Application control (AppLocker or WDAC) in managed environments.
- Backups tested by actual restore, one copy offline or immutable.
- Review local administrators, scheduled tasks, services and Run keys monthly.

## 2.10 Windows labs

1. Record whoami /all output and explain each group.
2. List listening ports and match five PIDs to process names.
3. Create a standard user, a folder, and test allow and deny ACL behaviour.
4. Export a Run key, add a harmless test value, remove it, compare.
5. Find three failed logons in Event Viewer or prove none exist.
6. Use PowerShell to export running services to CSV and sort by name.
7. Hash a downloaded file and compare with the vendor hash.
8. Create a scheduled task that writes a text file, run it, then delete it.
9. Check BitLocker, Defender and firewall status from PowerShell.
10. Take a VM snapshot, break a harmless setting, restore the snapshot.

# Part 3: Linux Fundamentals

## 3.1 What Linux is

Linux is a kernel. A distribution combines the kernel with GNU tools, package manager, init system,
desktop or server software and security policy. Ubuntu, Debian, Kali, Fedora, Arch and Alpine are
distributions. Most use systemd as init and service manager. Everything is represented as a file
where practical: disks, devices, processes and kernel settings appear in the file tree.

## 3.2 File system hierarchy

### `/`
- What it is / does: Root of the single directory tree; every path starts here.
- Example / where you see it: `ls -ld /`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/bin`
- What it is / does: Essential user commands; often a link to /usr/bin on modern systems.
- Example / where you see it: `ls -ld /bin`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/boot`
- What it is / does: Kernel, initial RAM disk and bootloader files.
- Example / where you see it: `ls -ld /boot`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/dev`
- What it is / does: Device files such as disks, terminals and /dev/null.
- Example / where you see it: `ls -ld /dev`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/etc`
- What it is / does: System-wide configuration files.
- Example / where you see it: `ls -ld /etc`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/home`
- What it is / does: Personal folders for normal users.
- Example / where you see it: `ls -ld /home`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/lib`
- What it is / does: Essential shared libraries and kernel modules.
- Example / where you see it: `ls -ld /lib`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/media`
- What it is / does: Mount points for removable media.
- Example / where you see it: `ls -ld /media`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/mnt`
- What it is / does: Temporary mount point for administrators.
- Example / where you see it: `ls -ld /mnt`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/opt`
- What it is / does: Optional third-party software packages.
- Example / where you see it: `ls -ld /opt`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/proc`
- What it is / does: Virtual files exposing process and kernel information.
- Example / where you see it: `ls -ld /proc`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/root`
- What it is / does: Home folder of the root account; not the same as /.
- Example / where you see it: `ls -ld /root`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/run`
- What it is / does: Runtime data such as PID files and sockets; cleared at boot.
- Example / where you see it: `ls -ld /run`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/sbin`
- What it is / does: System administration commands.
- Example / where you see it: `ls -ld /sbin`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/srv`
- What it is / does: Data served by the machine, such as web or FTP content.
- Example / where you see it: `ls -ld /srv`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/sys`
- What it is / does: Virtual files for devices and kernel parameters.
- Example / where you see it: `ls -ld /sys`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/tmp`
- What it is / does: Temporary files; often world-writable with sticky bit.
- Example / where you see it: `ls -ld /tmp`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/usr`
- What it is / does: User programs, libraries, documentation and source.
- Example / where you see it: `ls -ld /usr`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/usr/local`
- What it is / does: Locally installed software outside the package manager.
- Example / where you see it: `ls -ld /usr/local`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/var`
- What it is / does: Changing data: logs, caches, mail and databases.
- Example / where you see it: `ls -ld /var`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/var/log`
- What it is / does: System and application logs.
- Example / where you see it: `ls -ld /var/log`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

### `/var/tmp`
- What it is / does: Temporary files that survive reboot longer than /tmp.
- Example / where you see it: `ls -ld /var/tmp`
- Practical and security note: World-writable system folders and unexpected files here deserve review.

## 3.3 Users, groups and permission mathematics

Each account has a numeric user ID (UID) and primary group ID (GID). Root is UID 0. Normal users
usually start at UID 1000. /etc/passwd lists accounts and shells; password hashes live in
/etc/shadow, readable only by root. /etc/group lists groups and members. sudo lets authorised users
run specific commands as root after authentication, with logging.

| Number | Letters | Meaning for a file | Meaning for a folder |
| --- | --- | --- | --- |
| 7 | rwx | Read, write, execute | List, create/delete, enter |
| 6 | rw- | Read and write | List and create/delete, but cannot enter properly |
| 5 | r-x | Read and execute | List and enter, no changes |
| 4 | r-- | Read only | List names only |
| 3 | -wx | Write and execute, no read | Change and enter known names, no listing |
| 2 | -w- | Write only | Unusual and confusing |
| 1 | --x | Execute only | Enter known paths, no listing |
| 0 | --- | No access | No access |

Permission digits are owner, group, others. 755 means owner rwx, group r-x, others r-x: normal for
programs and public folders. 644 means owner rw-, group r--, others r--: normal for documents. 600
means only owner can read and write: right for private keys. 700 means only owner can enter a
folder. 777 means everyone can read, write and execute: almost never correct on a real system.

- Read = 4, write = 2, execute = 1; add the numbers you want.
- Folder execute permission means you may access known names inside it.
- Folder write permission controls creating and deleting files, even files owned by others unless sticky bit is set.
- Sticky bit on /tmp stops users deleting each other files.
- Setuid runs a program with the file owner rights; audit setuid binaries.
- Setgid on a folder makes new files inherit the folder group.
- umask removes permissions from newly created files; 022 is common.

## 3.4 Linux command catalogue

### `pwd`
- What it is / does: Print working directory.
- Example / where you see it: `pwd`
- Practical and security note: Know where you are before deleting or overwriting.

### `ls`
- What it is / does: List directory contents.
- Example / where you see it: `ls -la`
- Practical and security note: -a shows dotfiles; -l shows permissions and owners.

### `cd`
- What it is / does: Change directory.
- Example / where you see it: `cd /etc`
- Practical and security note: cd - returns to the previous folder.

### `mkdir`
- What it is / does: Create directories.
- Example / where you see it: `mkdir -p lab/day1`
- Practical and security note: -p creates parents and avoids errors if present.

### `rmdir`
- What it is / does: Remove empty directories.
- Example / where you see it: `rmdir old`
- Practical and security note: Fails safely if the folder is not empty.

### `rm`
- What it is / does: Remove files or folders.
- Example / where you see it: `rm -i file.txt`
- Practical and security note: rm -rf is permanent; check path and use snapshots.

### `cp`
- What it is / does: Copy files or folders.
- Example / where you see it: `cp -a source dest`
- Practical and security note: -a preserves mode, ownership where allowed and timestamps.

### `mv`
- What it is / does: Move or rename.
- Example / where you see it: `mv old.txt new.txt`
- Practical and security note: Moving across file systems copies then deletes.

### `touch`
- What it is / does: Create empty file or update timestamp.
- Example / where you see it: `touch notes.txt`
- Practical and security note: Useful for markers and tests.

### `cat`
- What it is / does: Print file contents.
- Example / where you see it: `cat /etc/os-release`
- Practical and security note: Do not cat binary files or huge logs.

### `less`
- What it is / does: Page through a file.
- Example / where you see it: `less /var/log/syslog`
- Practical and security note: Search with / and quit with q.

### `head`
- What it is / does: Show first lines.
- Example / where you see it: `head -n 20 file`
- Practical and security note: Quick sample of a large file.

### `tail`
- What it is / does: Show last lines; follow growth.
- Example / where you see it: `tail -f /var/log/auth.log`
- Practical and security note: Ideal for watching logins and errors live.

### `grep`
- What it is / does: Search text patterns.
- Example / where you see it: `grep -i failed /var/log/auth.log`
- Practical and security note: Quote patterns; use -r carefully on huge trees.

### `find`
- What it is / does: Find files by name, size, time or permission.
- Example / where you see it: `find /etc -name "*.conf"`
- Practical and security note: Permission errors are normal; redirect them when auditing.

### `locate`
- What it is / does: Find files from an index.
- Example / where you see it: `locate sshd_config`
- Practical and security note: Index may be stale; run updatedb if needed.

### `which`
- What it is / does: Show command path from PATH.
- Example / where you see it: `which python3`
- Practical and security note: Explains version confusion.

### `type`
- What it is / does: Show how the shell interprets a name.
- Example / where you see it: `type ls`
- Practical and security note: Reveals aliases and functions.

### `file`
- What it is / does: Identify file type by content.
- Example / where you see it: `file download.bin`
- Practical and security note: Extensions lie; file type is stronger evidence.

### `stat`
- What it is / does: Detailed file metadata.
- Example / where you see it: `stat /etc/passwd`
- Practical and security note: Shows owner, mode, size and timestamps.

### `chmod`
- What it is / does: Change permissions.
- Example / where you see it: `chmod 600 id_ed25519`
- Practical and security note: Private keys must be 600 or SSH refuses them.

### `chown`
- What it is / does: Change owner and group.
- Example / where you see it: `sudo chown user:group file`
- Practical and security note: Wrong ownership breaks services and web uploads.

### `umask`
- What it is / does: Show or set default permission mask.
- Example / where you see it: `umask 027`
- Practical and security note: 027 keeps group read and others none for new files.

### `ln`
- What it is / does: Create hard or symbolic links.
- Example / where you see it: `ln -s /target link`
- Practical and security note: Broken links and link attacks need target checks.

### `tar`
- What it is / does: Archive files.
- Example / where you see it: `tar -czf backup.tgz folder`
- Practical and security note: List contents with -tzf before extracting unknown archives.

### `zip / unzip`
- What it is / does: Create and extract zip archives.
- Example / where you see it: `unzip -l file.zip`
- Practical and security note: Check for path traversal entries before extraction.

### `gzip / gunzip`
- What it is / does: Compress or decompress single files.
- Example / where you see it: `gzip log.txt`
- Practical and security note: Original file is replaced unless -k is used.

### `df`
- What it is / does: Disk space by file system.
- Example / where you see it: `df -h`
- Practical and security note: Full root or /var stops logging and services.

### `du`
- What it is / does: Disk usage by folder.
- Example / where you see it: `du -sh /var/log`
- Practical and security note: Find what filled the disk.

### `mount`
- What it is / does: Show or attach file systems.
- Example / where you see it: `mount | column -t`
- Practical and security note: Mount options such as noexec reduce risk on data mounts.

### `lsblk`
- What it is / does: List block devices and mounts.
- Example / where you see it: `lsblk -f`
- Practical and security note: Identify disks before formatting anything.

### `blkid`
- What it is / does: Show file system UUIDs and types.
- Example / where you see it: `sudo blkid`
- Practical and security note: UUIDs are stable in /etc/fstab.

### `fdisk`
- What it is / does: Partition table tool.
- Example / where you see it: `sudo fdisk -l`
- Practical and security note: Listing is safe; writing partitions is destructive.

### `mkfs`
- What it is / does: Create a file system.
- Example / where you see it: `sudo mkfs.ext4 /dev/sdX1`
- Practical and security note: Erases the target; triple-check device name.

### `fsck`
- What it is / does: Check and repair file systems.
- Example / where you see it: `sudo fsck /dev/sdX1`
- Practical and security note: Never run on a mounted read-write file system.

### `whoami`
- What it is / does: Current user name.
- Example / where you see it: `whoami`
- Practical and security note: Confirm before sudo work.

### `id`
- What it is / does: UID, GID and groups.
- Example / where you see it: `id`
- Practical and security note: Group membership explains access surprises.

### `who / w`
- What it is / does: Who is logged in and doing what.
- Example / where you see it: `w`
- Practical and security note: Unknown sessions need investigation.

### `last`
- What it is / does: Login history.
- Example / where you see it: `last -n 20`
- Practical and security note: Compare with expected working hours.

### `passwd`
- What it is / does: Change a password.
- Example / where you see it: `passwd`
- Practical and security note: Use long unique passphrases; root can reset others.

### `useradd / usermod / userdel`
- What it is / does: Manage accounts.
- Example / where you see it: `sudo useradd -m -s /bin/bash name`
- Practical and security note: Create home and shell deliberately; lock unused accounts.

### `groupadd / usermod -aG`
- What it is / does: Manage groups and membership.
- Example / where you see it: `sudo usermod -aG sudo name`
- Practical and security note: -a appends; forgetting it can remove other groups.

### `sudo`
- What it is / does: Run a command as root or another user.
- Example / where you see it: `sudo systemctl status ssh`
- Practical and security note: Logged and time-limited; still full power.

### `su`
- What it is / does: Switch user.
- Example / where you see it: `su - name`
- Practical and security note: The dash loads the target environment.

### `visudo`
- What it is / does: Safely edit sudoers with syntax check.
- Example / where you see it: `sudo visudo`
- Practical and security note: Never edit /etc/sudoers directly without validation.

### `ps`
- What it is / does: Process snapshot.
- Example / where you see it: `ps aux`
- Practical and security note: Look at user, command and start time together.

### `top / htop`
- What it is / does: Live process and resource view.
- Example / where you see it: `top`
- Practical and security note: Sort by CPU or memory to find pressure.

### `kill`
- What it is / does: Send a signal to a process.
- Example / where you see it: `kill -TERM 1234`
- Practical and security note: TERM asks politely; KILL cannot be caught and may corrupt data.

### `killall / pkill`
- What it is / does: Signal processes by name or pattern.
- Example / where you see it: `pkill -f pattern`
- Practical and security note: Patterns can match more than intended; preview with pgrep.

### `pgrep`
- What it is / does: Find PIDs by name or pattern.
- Example / where you see it: `pgrep -a sshd`
- Practical and security note: -a shows full command lines.

### `jobs / fg / bg`
- What it is / does: Shell job control.
- Example / where you see it: `jobs`
- Practical and security note: Background jobs die with the session unless detached.

### `nohup`
- What it is / does: Run immune to hangup.
- Example / where you see it: `nohup command >out.log 2>&1 &`
- Practical and security note: Prefer systemd services for real daemons.

### `systemctl`
- What it is / does: Control systemd services.
- Example / where you see it: `systemctl status ssh`
- Practical and security note: status, start, stop, restart, enable, disable are the core verbs.

### `journalctl`
- What it is / does: Read systemd journal logs.
- Example / where you see it: `journalctl -u ssh -f`
- Practical and security note: Filter by unit, time and priority.

### `service`
- What it is / does: Legacy service wrapper.
- Example / where you see it: `service ssh status`
- Practical and security note: On systemd systems it forwards to systemctl.

### `crontab`
- What it is / does: User scheduled jobs.
- Example / where you see it: `crontab -l`
- Practical and security note: Review root and user crontabs for persistence.

### `at`
- What it is / does: One-time scheduled job.
- Example / where you see it: `at now + 1 hour`
- Practical and security note: Forgotten at jobs surprise administrators.

### `ip addr`
- What it is / does: Network interfaces and addresses.
- Example / where you see it: `ip -br addr`
- Practical and security note: Modern replacement for ifconfig.

### `ip route`
- What it is / does: Routing table.
- Example / where you see it: `ip route`
- Practical and security note: Default route shows the gateway.

### `ip link`
- What it is / does: Interface state and MAC addresses.
- Example / where you see it: `ip link show`
- Practical and security note: Down interfaces explain missing networks.

### `ss`
- What it is / does: Sockets and listening ports.
- Example / where you see it: `ss -tulpn`
- Practical and security note: Shows process names with sufficient rights.

### `netstat`
- What it is / does: Legacy socket tool.
- Example / where you see it: `netstat -tulpn`
- Practical and security note: ss is faster and current.

### `ping`
- What it is / does: ICMP reachability test.
- Example / where you see it: `ping -c 4 192.168.1.1`
- Practical and security note: Blocked ICMP does not prove downtime.

### `traceroute`
- What it is / does: Route hops to destination.
- Example / where you see it: `traceroute example.com`
- Practical and security note: Stars mean no reply, not always failure.

### `dig`
- What it is / does: DNS query tool.
- Example / where you see it: `dig example.com MX`
- Practical and security note: Shows full answer, authority and timing.

### `nslookup`
- What it is / does: Simple DNS lookup.
- Example / where you see it: `nslookup example.com`
- Practical and security note: Available on most systems.

### `host`
- What it is / does: Short DNS lookup.
- Example / where you see it: `host example.com`
- Practical and security note: Quick forward and reverse checks.

### `curl`
- What it is / does: Transfer data from URLs.
- Example / where you see it: `curl -I https://example.com`
- Practical and security note: Never pipe curl output straight into a shell.

### `wget`
- What it is / does: Download files.
- Example / where you see it: `wget https://example.com/file.zip`
- Practical and security note: Verify hashes after download.

### `ssh`
- What it is / does: Secure remote shell.
- Example / where you see it: `ssh user@server`
- Practical and security note: Use key authentication and verify host fingerprints.

### `scp`
- What it is / does: Copy files over SSH.
- Example / where you see it: `scp file user@server:/tmp/`
- Practical and security note: Modern OpenSSH uses SFTP protocol under the hood.

### `rsync`
- What it is / does: Efficient synchronisation.
- Example / where you see it: `rsync -av source/ dest/`
- Practical and security note: Trailing slash changes meaning; dry-run with -n.

### `nc (netcat)`
- What it is / does: TCP/UDP connections and listeners.
- Example / where you see it: `nc -vz host 443`
- Practical and security note: Port checks are fine on authorised systems; listeners can be backdoors.

### `tcpdump`
- What it is / does: Packet capture.
- Example / where you see it: `sudo tcpdump -i eth0 port 53`
- Practical and security note: Capture only authorised traffic; packets contain secrets.

### `nmap`
- What it is / does: Network discovery and port scanning.
- Example / where you see it: `nmap -sV 192.168.1.10`
- Practical and security note: Scan only systems you own or may test.

### `ufw`
- What it is / does: Simple firewall front end on Ubuntu/Debian.
- Example / where you see it: `sudo ufw status verbose`
- Practical and security note: Allow SSH before enabling remotely or you lock yourself out.

### `iptables / nftables`
- What it is / does: Packet filtering frameworks.
- Example / where you see it: `sudo nft list ruleset`
- Practical and security note: Rule order matters; test changes with console access.

### `apt update`
- What it is / does: Refresh package lists.
- Example / where you see it: `sudo apt update`
- Practical and security note: Does not install upgrades by itself.

### `apt upgrade`
- What it is / does: Install available upgrades.
- Example / where you see it: `sudo apt upgrade`
- Practical and security note: Read removals and restarts before confirming.

### `apt install`
- What it is / does: Install packages.
- Example / where you see it: `sudo apt install htop`
- Practical and security note: Only from trusted repositories.

### `apt remove / purge`
- What it is / does: Remove package, purge also config.
- Example / where you see it: `sudo apt purge package`
- Practical and security note: Purge deletes configuration you may need later.

### `apt search / apt show`
- What it is / does: Find and inspect packages.
- Example / where you see it: `apt show nginx`
- Practical and security note: Check maintainer, version and dependencies.

### `dpkg`
- What it is / does: Low-level Debian package tool.
- Example / where you see it: `dpkg -l | grep ssh`
- Practical and security note: Installing .deb files bypasses repository trust checks.

### `snap`
- What it is / does: Snap package manager.
- Example / where you see it: `snap list`
- Practical and security note: Snaps auto-update and are confined; check permissions.

### `flatpak`
- What it is / does: Desktop application packages.
- Example / where you see it: `flatpak list`
- Practical and security note: Review file and device permissions per app.

### `uname`
- What it is / does: Kernel and machine information.
- Example / where you see it: `uname -a`
- Practical and security note: Kernel version matters for vulnerability checks.

### `lsb_release / os-release`
- What it is / does: Distribution identity.
- Example / where you see it: `cat /etc/os-release`
- Practical and security note: First step in any Linux support report.

### `uptime`
- What it is / does: Load averages and time since boot.
- Example / where you see it: `uptime`
- Practical and security note: Load above CPU count means queueing.

### `free`
- What it is / does: Memory and swap usage.
- Example / where you see it: `free -h`
- Practical and security note: Available memory matters more than free memory.

### `vmstat`
- What it is / does: CPU, memory and IO statistics.
- Example / where you see it: `vmstat 1 5`
- Practical and security note: Watch swap in/out for thrashing.

### `iostat`
- What it is / does: Disk IO statistics.
- Example / where you see it: `iostat -xz 1`
- Practical and security note: High await means storage bottleneck.

### `dmesg`
- What it is / does: Kernel ring buffer messages.
- Example / where you see it: `sudo dmesg -T | tail`
- Practical and security note: Driver and hardware errors appear here.

### `lscpu`
- What it is / does: CPU architecture details.
- Example / where you see it: `lscpu`
- Practical and security note: Cores, threads and virtualisation support.

### `lsmem / dmidecode`
- What it is / does: Memory and hardware details.
- Example / where you see it: `sudo dmidecode -t memory`
- Practical and security note: Serial numbers are sensitive inventory data.

### `lspci / lsusb`
- What it is / does: PCI and USB devices.
- Example / where you see it: `lsusb`
- Practical and security note: Identify unknown adapters and dongles.

### `modprobe / lsmod`
- What it is / does: Load and list kernel modules.
- Example / where you see it: `lsmod`
- Practical and security note: Unknown modules are serious; verify origin.

### `sysctl`
- What it is / does: View or set kernel parameters.
- Example / where you see it: `sysctl net.ipv4.ip_forward`
- Practical and security note: Persistent settings live in /etc/sysctl.d.

### `env / printenv`
- What it is / does: Environment variables.
- Example / where you see it: `printenv PATH`
- Practical and security note: Secrets in environment leak to child processes.

### `export`
- What it is / does: Set variable for child processes.
- Example / where you see it: `export EDITOR=nano`
- Practical and security note: Shell-local until exported.

### `alias`
- What it is / does: Shortcuts for commands.
- Example / where you see it: `alias ll="ls -la"`
- Practical and security note: Aliases in root profile can hide trojan commands.

### `history`
- What it is / does: Shell command history.
- Example / where you see it: `history | tail`
- Practical and security note: Never type passwords as command arguments.

### `man`
- What it is / does: Manual pages.
- Example / where you see it: `man chmod`
- Practical and security note: The authoritative local reference; press q to quit.

### `apropos / whatis`
- What it is / does: Find commands by keyword.
- Example / where you see it: `apropos permission`
- Practical and security note: Discovery when you forget a tool name.

### `echo`
- What it is / does: Print text or variables.
- Example / where you see it: `echo $HOME`
- Practical and security note: Quoting controls word splitting.

### `printf`
- What it is / does: Formatted output.
- Example / where you see it: `printf "%s\n" "$var"`
- Practical and security note: Safer than echo for exact formats.

### `sed`
- What it is / does: Stream editor for text.
- Example / where you see it: `sed -n "1,20p" file`
- Practical and security note: Test patterns before in-place -i edits.

### `awk`
- What it is / does: Column and pattern processing.
- Example / where you see it: `awk "{print $1}" file`
- Practical and security note: Powerful for logs and reports.

### `sort / uniq`
- What it is / does: Sort lines and collapse repeats.
- Example / where you see it: `sort file | uniq -c`
- Practical and security note: Classic log-counting pair.

### `cut`
- What it is / does: Extract columns or characters.
- Example / where you see it: `cut -d: -f1 /etc/passwd`
- Practical and security note: Delimiter choice is everything.

### `tr`
- What it is / does: Translate or delete characters.
- Example / where you see it: `tr a-z A-Z < file`
- Practical and security note: Useful in pipelines.

### `wc`
- What it is / does: Count lines, words and bytes.
- Example / where you see it: `wc -l file`
- Practical and security note: Quick size sanity check.

### `diff`
- What it is / does: Compare files.
- Example / where you see it: `diff -u old new`
- Practical and security note: Review config changes before applying.

### `sha256sum`
- What it is / does: Compute or verify SHA-256 hashes.
- Example / where you see it: `sha256sum file.zip`
- Practical and security note: Compare with vendor values over a trusted channel.

### `gpg`
- What it is / does: Encryption and signatures.
- Example / where you see it: `gpg --verify file.sig file`
- Practical and security note: Verify key fingerprints out of band.

### `openssl`
- What it is / does: TLS and certificate toolkit.
- Example / where you see it: `openssl s_client -connect example.com:443`
- Practical and security note: Check expiry, chain and protocol support.

### `ssh-keygen`
- What it is / does: Create SSH keys.
- Example / where you see it: `ssh-keygen -t ed25519`
- Practical and security note: Protect private keys with passphrase and 600 permissions.

### `ssh-copy-id`
- What it is / does: Install public key on a server.
- Example / where you see it: `ssh-copy-id user@server`
- Practical and security note: Then disable password login if policy allows.

### `fail2ban-client`
- What it is / does: Ban abusive login sources.
- Example / where you see it: `sudo fail2ban-client status sshd`
- Practical and security note: A layer, not a substitute for key authentication.

### `ausearch / auditctl`
- What it is / does: Linux audit framework queries.
- Example / where you see it: `sudo ausearch -m USER_LOGIN`
- Practical and security note: Audit rules must be planned before incidents.

### `getcap / setcap`
- What it is / does: File capabilities.
- Example / where you see it: `getcap /usr/bin/ping`
- Practical and security note: Capabilities grant slices of root power; audit them.

### `getfacl / setfacl`
- What it is / does: POSIX ACLs beyond owner/group/others.
- Example / where you see it: `getfacl folder`
- Practical and security note: ACLs explain access that mode bits cannot.

### `lsattr / chattr`
- What it is / does: Extended file attributes.
- Example / where you see it: `lsattr file`
- Practical and security note: Immutable files resist deletion even by root until cleared.

### `findmnt`
- What it is / does: Mounted file systems tree.
- Example / where you see it: `findmnt -t ext4`
- Practical and security note: Check noexec, nosuid and nodev options.

### `timedatectl`
- What it is / does: Time, date and NTP status.
- Example / where you see it: `timedatectl status`
- Practical and security note: Correct time is a security control.

### `hostnamectl`
- What it is / does: Hostname and machine identity.
- Example / where you see it: `hostnamectl`
- Practical and security note: Static, transient and pretty names differ.

### `loginctl`
- What it is / does: Sessions and seats.
- Example / where you see it: `loginctl list-sessions`
- Practical and security note: Find forgotten remote sessions.

### `resolvectl`
- What it is / does: DNS resolver status on systemd systems.
- Example / where you see it: `resolvectl status`
- Practical and security note: See which DNS server each link uses.

### `networkctl / nmcli`
- What it is / does: Network configuration tools.
- Example / where you see it: `nmcli device status`
- Practical and security note: Desktop and server tools differ; know which manages your link.

## 3.5 Shell essentials

- Single quotes preserve text literally; double quotes allow variable expansion.
- > overwrites, >> appends, 2> redirects errors, | pipes output.
- && runs the next command only after success; || runs it after failure.
- Wildcards such as *.txt are expanded by the shell before the command runs.
- Tab completion prevents typos; Ctrl+C stops, Ctrl+Z suspends, Ctrl+R searches history.
- Scripts should start with a shebang such as #!/usr/bin/env bash and use set -euo pipefail carefully.
- Quote variables: "$file" survives spaces, $file may split into many words.

## 3.6 systemd essentials

- Unit types: service, socket, timer, mount, target.
- systemctl enable creates boot links; start runs now; both are often needed.
- systemctl cat shows the unit file; systemctl edit creates an override safely.
- journalctl --since today and -p err narrow log review.
- Timers replace many cron jobs and log through the journal.
- Failed units: systemctl --failed is the first check after boot problems.

## 3.7 Linux hardening checklist

- Automatic security updates or a strict patch routine.
- SSH keys, no root password login, fail2ban or equivalent rate limiting.
- Firewall default deny inbound; open only role ports.
- Remove unused packages and services; audit listening sockets with ss.
- Separate users, sudo only for named administrators, review sudoers.
- File permissions: private keys 600, home folders 700 or 750.
- Enable AppArmor or SELinux in enforcing mode where supported.
- Centralise logs and monitor authentication failures.
- Backups with restore tests; snapshots are not backups.
- Audit setuid binaries, cron jobs, systemd timers and authorised_keys files.

# Part 4: Kali Linux

## 4.1 Purpose and safe setup

Kali is a Debian-based distribution built for authorised penetration testing, forensics and security
research. It bundles hundreds of tools, a custom kernel configuration and services that are off by
default. It is not a hardened daily desktop and not a magic hacking button: the same tools exist
elsewhere, Kali simply saves installation time. Run it in a VM with snapshots, NAT or host-only
networking for labs, and a separate user account with sudo rather than living as root.

- Download only from kali.org and verify the SHA-256 checksum.
- Snapshot before updates and before risky tool practice.
- Use host-only or isolated lab networks for scanning practice.
- Never scan school, office, ISP or client networks without written scope.
- Keep evidence organised: date, target, command, output and conclusion.
- Update with apt update and apt full-upgrade, then reboot if the kernel changed.

## 4.2 Tool categories and representative tools

### Nmap
- What it is / does: Network discovery, port scanning and service version detection.
- Example / where you see it: `nmap -sV -oA scan target`
- Practical and security note: Save output in all formats with -oA for reports.

### Wireshark
- What it is / does: Graphical packet analysis with display filters.
- Example / where you see it: `wireshark`
- Practical and security note: Capture only authorised traffic; filters such as http.request narrow noise.

### tcpdump
- What it is / does: Command-line packet capture.
- Example / where you see it: `tcpdump -i eth0 -w lab.pcap`
- Practical and security note: Write pcap first, analyse later, protect the file.

### Burp Suite
- What it is / does: Intercepting web proxy and web testing platform.
- Example / where you see it: `burpsuite`
- Practical and security note: Use only on applications in scope; install its CA only in a lab browser profile.

### OWASP ZAP
- What it is / does: Open-source web application scanner and proxy.
- Example / where you see it: `zaproxy`
- Practical and security note: Automated scans can create data and load; agree limits first.

### Nikto
- What it is / does: Web server misconfiguration scanner.
- Example / where you see it: `nikto -h http://lab.local`
- Practical and security note: Noisy and obvious; useful for quick checks, not stealth.

### Gobuster
- What it is / does: Directory, DNS and virtual-host brute forcing.
- Example / where you see it: `gobuster dir -u http://lab.local -w wordlist`
- Practical and security note: Wordlist quality beats raw speed.

### ffuf
- What it is / does: Fast web fuzzer for parameters and paths.
- Example / where you see it: `ffuf -u http://lab.local/FUZZ -w words.txt`
- Practical and security note: Filter by size and status to find real differences.

### SQLMap
- What it is / does: Automated SQL injection detection and exploitation in labs.
- Example / where you see it: `sqlmap -u "http://lab.local/item?id=1"`
- Practical and security note: Only authorised targets; dumping data needs explicit permission.

### Hydra
- What it is / does: Online password guessing against services.
- Example / where you see it: `hydra -l user -P words.txt ssh://lab.local`
- Practical and security note: Account lockout and abuse rules apply; lab only.

### John the Ripper
- What it is / does: Offline password hash cracking.
- Example / where you see it: `john --wordlist=rockyou.txt hashes.txt`
- Practical and security note: Crack only hashes you are authorised to test.

### Hashcat
- What it is / does: GPU-accelerated hash cracking.
- Example / where you see it: `hashcat -m 0 hashes.txt rockyou.txt`
- Practical and security note: Mode number must match hash type; heat and power are real costs.

### Metasploit Framework
- What it is / does: Exploit development and authorised exploitation platform.
- Example / where you see it: `msfconsole`
- Practical and security note: Understand the module before running it; record options and results.

### Searchsploit
- What it is / does: Offline Exploit-DB search.
- Example / where you see it: `searchsploit apache 2.4`
- Practical and security note: Public exploit code is untrusted; read before running.

### NetExec
- What it is / does: Network service enumeration and administration testing.
- Example / where you see it: `netexec smb lab.local -u user -p pass`
- Practical and security note: Credential testing needs strict scope and lockout awareness.

### Impacket
- What it is / does: Python network protocol tools for Windows environments.
- Example / where you see it: `impacket-smbclient user@lab.local`
- Practical and security note: Powerful AD tools; lab domain only unless engaged.

### BloodHound
- What it is / does: Active Directory attack-path graphing.
- Example / where you see it: `bloodhound`
- Practical and security note: Collection itself is visible; plan with the client.

### Responder
- What it is / does: LLMNR/NBT-NS poisoning in controlled labs.
- Example / where you see it: `responder -I eth0`
- Practical and security note: Can disrupt a real network; isolated lab only.

### Aircrack-ng suite
- What it is / does: Wi-Fi capture and key testing.
- Example / where you see it: `airodump-ng wlan0mon`
- Practical and security note: Test only your own access point; monitor mode needs compatible adapter.

### Bettercap
- What it is / does: Network attack and monitoring framework.
- Example / where you see it: `bettercap -iface eth0`
- Practical and security note: ARP spoofing breaks connectivity if misused.

### Ettercap
- What it is / does: Man-in-the-middle suite for labs.
- Example / where you see it: `ettercap -G`
- Practical and security note: Modern HTTPS and HSTS limit old tricks; learn the principle.

### Maltego
- What it is / does: Link analysis for OSINT.
- Example / where you see it: `maltego`
- Practical and security note: Verify OSINT findings; graphs can imply false connections.

### theHarvester
- What it is / does: Email, subdomain and host OSINT gathering.
- Example / where you see it: `theHarvester -d example.com -b all`
- Practical and security note: Respect source terms and privacy law.

### Recon-ng
- What it is / does: Modular reconnaissance framework.
- Example / where you see it: `recon-ng`
- Practical and security note: API keys belong in its key store, not screenshots.

### Amass
- What it is / does: Subdomain enumeration.
- Example / where you see it: `amass enum -d example.com`
- Practical and security note: Passive first; active probing needs scope.

### Subfinder
- What it is / does: Fast passive subdomain discovery.
- Example / where you see it: `subfinder -d example.com`
- Practical and security note: Combine several sources and deduplicate.

### WhatWeb
- What it is / does: Web technology fingerprinting.
- Example / where you see it: `whatweb https://example.com`
- Practical and security note: Fingerprints suggest versions; verify before claiming vulnerability.

### WPScan
- What it is / does: WordPress security scanner.
- Example / where you see it: `wpscan --url http://lab.local`
- Practical and security note: API token improves vulnerability data; respect rate limits.

### Enum4linux-ng
- What it is / does: SMB and Windows enumeration.
- Example / where you see it: `enum4linux-ng -A lab.local`
- Practical and security note: Anonymous enumeration findings show hardening gaps.

### SMBMap
- What it is / does: SMB share enumeration.
- Example / where you see it: `smbmap -H lab.local`
- Practical and security note: Share permissions often expose sensitive folders.

### Ldapsearch
- What it is / does: Query LDAP directories.
- Example / where you see it: `ldapsearch -x -H ldap://lab.local`
- Practical and security note: Directory data is sensitive; minimise collection.

### Kerbrute
- What it is / does: Kerberos user enumeration and password spraying in labs.
- Example / where you see it: `kerbrute userenum users.txt -d lab.local`
- Practical and security note: Lockout risk is high; authorised AD lab only.

### Mimikatz
- What it is / does: Windows credential research tool.
- Example / where you see it: `mimikatz`
- Practical and security note: Defenders flag it instantly; use only in isolated labs with permission.

### Volatility
- What it is / does: Memory forensics framework.
- Example / where you see it: `vol -f memory.raw windows.pslist`
- Practical and security note: Work on a copy of the image; hash evidence first.

### Autopsy / Sleuth Kit
- What it is / does: Disk forensics analysis.
- Example / where you see it: `autopsy`
- Practical and security note: Write-block originals; document chain of custody.

### Binwalk
- What it is / does: Firmware and embedded file analysis.
- Example / where you see it: `binwalk firmware.bin`
- Practical and security note: Extracted code is untrusted; analyse in a VM.

### Ghidra
- What it is / does: Reverse engineering suite.
- Example / where you see it: `ghidra`
- Practical and security note: Use on software you may legally analyse.

### Radare2 / Rizin
- What it is / does: Command-line reverse engineering.
- Example / where you see it: `rizin binary`
- Practical and security note: Steep learning curve; start with strings and functions.

### Apktool
- What it is / does: Android APK decoding and rebuilding.
- Example / where you see it: `apktool d app.apk`
- Practical and security note: Only apps you own or may test.

### JADX
- What it is / does: Android DEX to Java decompiler.
- Example / where you see it: `jadx app.apk`
- Practical and security note: Decompiled code is approximate; verify behaviour dynamically.

### Frida
- What it is / does: Dynamic instrumentation for apps.
- Example / where you see it: `frida -U -f com.example.app`
- Practical and security note: Bypassing controls needs authorisation and a test device.

### Setoolkit
- What it is / does: Social-engineering simulation framework.
- Example / where you see it: `setoolkit`
- Practical and security note: Phishing simulation requires written approval and careful handling.

### BeEF
- What it is / does: Browser exploitation framework for labs.
- Example / where you see it: `beef-xss`
- Practical and security note: Hook only lab browsers.

### CrackMapExec successor tools
- What it is / does: See NetExec entry.
- Example / where you see it: `netexec --help`
- Practical and security note: Tool names change; check current documentation.

### Chisel
- What it is / does: TCP/UDP tunnelling over HTTP.
- Example / where you see it: `chisel server -p 8080 --reverse`
- Practical and security note: Tunnels bypass network controls; engagement rules govern use.

### Ligolo-ng
- What it is / does: Tunnelling and pivoting for labs.
- Example / where you see it: `ligolo-proxy`
- Practical and security note: Pivoting expands scope; stay inside agreed segments.

### Proxychains
- What it is / does: Route tools through proxies.
- Example / where you see it: `proxychains nmap -sT target`
- Practical and security note: UDP and DNS may leak outside the proxy.

### Tor / torsocks
- What it is / does: Anonymity network client and wrapper.
- Example / where you see it: `torsocks curl example.com`
- Practical and security note: Tor is not a licence to break rules or law.

### Macchanger
- What it is / does: Change interface MAC address.
- Example / where you see it: `sudo macchanger -r eth0`
- Practical and security note: Useful in labs; spoofing on managed networks may violate policy.

### Airmon-ng
- What it is / does: Enable Wi-Fi monitor mode.
- Example / where you see it: `sudo airmon-ng start wlan0`
- Practical and security note: Adapter and driver must support monitor mode.

### Kismet
- What it is / does: Wireless network detector and sniffer.
- Example / where you see it: `kismet`
- Practical and security note: Passive listening still has legal and policy limits.

### Scapy
- What it is / does: Python packet crafting library.
- Example / where you see it: `scapy`
- Practical and security note: Crafted packets can disrupt services; lab network only.

### Hping3
- What it is / does: Packet crafting and firewall testing.
- Example / where you see it: `hping3 -S -p 443 target`
- Practical and security note: Flooding modes are denial-of-service; do not use outside a lab.

### Masscan
- What it is / does: Very fast port scanner.
- Example / where you see it: `masscan 10.0.0.0/24 -p80 --rate 1000`
- Practical and security note: Speed can overwhelm networks; rate-limit and get scope.

### RustScan
- What it is / does: Fast scanner that feeds Nmap.
- Example / where you see it: `rustscan -a target`
- Practical and security note: Same authorisation rules as Nmap.

### Feroxbuster
- What it is / does: Recursive content discovery.
- Example / where you see it: `feroxbuster -u http://lab.local`
- Practical and security note: Control depth and threads to avoid accidental load.

### Dirsearch
- What it is / does: Web path brute forcing.
- Example / where you see it: `dirsearch -u http://lab.local`
- Practical and security note: Use relevant extensions and wordlists.

### Nuclei
- What it is / does: Template-based vulnerability scanning.
- Example / where you see it: `nuclei -u http://lab.local`
- Practical and security note: Templates vary in safety; read tags before running.

### OpenVAS / Greenbone
- What it is / does: Full vulnerability management scanning.
- Example / where you see it: `gvm-start`
- Practical and security note: Credentialed scans find far more than unauthenticated scans.

### Lynis
- What it is / does: Linux security auditing.
- Example / where you see it: `lynis audit system`
- Practical and security note: Great hardening checklist generator for your own machines.

### LinPEAS
- What it is / does: Linux privilege-escalation enumeration script.
- Example / where you see it: `./linpeas.sh`
- Practical and security note: Read output critically; scripts produce false positives.

### WinPEAS
- What it is / does: Windows privilege-escalation enumeration.
- Example / where you see it: `winpeas.exe`
- Practical and security note: Antivirus will flag it; lab systems only.

### PEASS suite
- What it is / does: Enumeration scripts for several platforms.
- Example / where you see it: `ls /usr/share/peass`
- Practical and security note: Enumeration is not exploitation; verify each lead manually.

### GTFOBins reference
- What it is / does: Unix binaries that can break restricted shells.
- Example / where you see it: `https://gtfobins.github.io`
- Practical and security note: Knowledge reference; use only in authorised privilege tests.

### LOLBAS reference
- What it is / does: Windows living-off-the-land binaries.
- Example / where you see it: `https://lolbas-project.github.io`
- Practical and security note: Defenders monitor these binaries closely.

### CyberChef
- What it is / does: Browser-based data transformation.
- Example / where you see it: `cyberchef`
- Practical and security note: Do not paste client secrets into online tools.

### ExifTool
- What it is / does: File metadata reader and writer.
- Example / where you see it: `exiftool photo.jpg`
- Practical and security note: Metadata leaks location and device details.

### Steghide / stegseek
- What it is / does: Steganography tools for CTF and labs.
- Example / where you see it: `steghide info file.jpg`
- Practical and security note: Use on files you may analyse.

### Foremost / Scalpel
- What it is / does: File carving from disk images.
- Example / where you see it: `foremost -i image.dd`
- Practical and security note: Carved files need validation and careful handling.

### YARA
- What it is / does: Pattern matching for malware research.
- Example / where you see it: `yara rules.yar sample`
- Practical and security note: Rules need testing against clean files to avoid false positives.

### ClamAV
- What it is / does: Open-source antivirus scanner.
- Example / where you see it: `clamscan -r folder`
- Practical and security note: Update signatures before scanning.

## 4.3 Kali workflow for a lab target

- Define scope: target IP, allowed ports, forbidden actions, time window.
- Discover hosts and ports; save raw output.
- Enumerate services and versions; research each version.
- Form one hypothesis at a time and test it manually where possible.
- Capture evidence: command, output, screenshot and timestamp.
- Explain impact in business language, not tool language.
- Give a fix: patch, configuration change, permission change or network rule.
- Clean up accounts, files and listeners created during the test.

## 4.4 Kali versus Ubuntu

| Point | Kali | Ubuntu |
| --- | --- | --- |
| Purpose | Security testing and forensics | General desktop and server |
| Default tools | Hundreds of security tools | Everyday applications and server stack |
| Hardening | Not a hardened daily driver | Better defaults for daily use |
| Updates | Rolling, tool-focused | Regular and LTS releases |
| Best place | VM or dedicated lab machine | Main laptop, server, cloud instance |

# Part 5: Ubuntu

## 5.1 Editions and flavours

| Variant | Desktop / role | Who it suits |
| --- | --- | --- |
| Ubuntu Desktop | GNOME | General users and developers |
| Ubuntu Server | No GUI by default | Web, database and cloud servers |
| Kubuntu | KDE Plasma | Users who like deep customisation |
| Xubuntu | Xfce | Older or lighter hardware |
| Lubuntu | LXQt | Very light machines |
| Ubuntu MATE | MATE | Traditional desktop layout |
| Ubuntu Studio | Media creation tools | Audio, video and graphics work |
| Ubuntu Core | Snap-based appliance OS | IoT and embedded products |

Long Term Support releases receive five years of standard security maintenance, with extended
options for organisations. Interim releases suit users who need newer packages. For a study or
server machine, LTS stability usually beats novelty.

## 5.2 Ubuntu-specific administration

### `apt`
- What it is / does: Debian package manager for .deb software.
- Example / where you see it: `sudo apt update && sudo apt upgrade`
- Practical and security note: Read the plan before confirming removals.

### `snap`
- What it is / does: Confined packages with automatic updates.
- Example / where you see it: `snap list`
- Practical and security note: Check snap connections for home and device access.

### `flatpak`
- What it is / does: Cross-distribution desktop packages.
- Example / where you see it: `flatpak list`
- Practical and security note: Review permissions with Flatseal or command line.

### `GNOME Settings`
- What it is / does: Desktop, network, user and privacy settings.
- Example / where you see it: `gnome-control-center`
- Practical and security note: Privacy toggles include location, history and screen lock.

### `Software Updater`
- What it is / does: Graphical update tool.
- Example / where you see it: `update-manager`
- Practical and security note: Do not postpone security updates for weeks.

### `Ubuntu Software / App Center`
- What it is / does: Graphical package installation.
- Example / where you see it: `snap-store`
- Practical and security note: Verify publisher for similarly named apps.

### `ufw`
- What it is / does: Uncomplicated Firewall.
- Example / where you see it: `sudo ufw allow OpenSSH`
- Practical and security note: Allow SSH before enabling on a remote server.

### `AppArmor`
- What it is / does: Mandatory access control profiles.
- Example / where you see it: `sudo aa-status`
- Practical and security note: Complain mode logs; enforce mode blocks.

### `systemd`
- What it is / does: Init and service manager.
- Example / where you see it: `systemctl --failed`
- Practical and security note: Failed units after update need attention.

### `netplan`
- What it is / does: YAML network configuration on servers.
- Example / where you see it: `sudo netplan try`
- Practical and security note: Try mode rolls back if you lose connection.

### `NetworkManager`
- What it is / does: Desktop network management.
- Example / where you see it: `nmcli device status`
- Practical and security note: Wi-Fi passwords are stored for the user or system.

### `cloud-init`
- What it is / does: First-boot cloud instance configuration.
- Example / where you see it: `cloud-init status`
- Practical and security note: User data can contain secrets; protect metadata access.

### `landscape`
- What it is / does: Canonical fleet management.
- Example / where you see it: `landscape-client`
- Practical and security note: Central patching beats manual server visits.

### `ubuntu-drivers`
- What it is / does: Recommended hardware drivers.
- Example / where you see it: `ubuntu-drivers devices`
- Practical and security note: Graphics and Wi-Fi drivers affect security and stability.

### `do-release-upgrade`
- What it is / does: Upgrade to a newer Ubuntu release.
- Example / where you see it: `sudo do-release-upgrade`
- Practical and security note: Back up and snapshot before release upgrades.

### `lsb_release`
- What it is / does: Release identification.
- Example / where you see it: `lsb_release -a`
- Practical and security note: Include in every support request.

### `pro / ubuntu-advantage`
- What it is / does: Ubuntu Pro subscription status and services.
- Example / where you see it: `pro status`
- Practical and security note: Expanded security maintenance covers more packages.

### `livepatch`
- What it is / does: Kernel live patching service.
- Example / where you see it: `canonical-livepatch status`
- Practical and security note: Reduces reboot urgency, does not replace rebooting forever.

### `timeshift`
- What it is / does: System snapshot tool often added by users.
- Example / where you see it: `timeshift --list`
- Practical and security note: Snapshots on the same disk are not backups.

### `deja-dup / Backups`
- What it is / does: GNOME backup tool.
- Example / where you see it: `deja-dup`
- Practical and security note: Test restores, not just backup success messages.

### `gnome-disks`
- What it is / does: Disk and partition GUI.
- Example / where you see it: `gnome-disks`
- Practical and security note: Formatting is one click from data loss; check device.

### `gparted`
- What it is / does: Partition editor.
- Example / where you see it: `gparted`
- Practical and security note: Resize operations need backups and power stability.

### `baobab`
- What it is / does: Disk usage analyser.
- Example / where you see it: `baobab`
- Practical and security note: Finds large folders visually.

### `seahorse`
- What it is / does: Passwords and keys manager.
- Example / where you see it: `seahorse`
- Practical and security note: Protect the login keyring with a strong password.

### `remmina`
- What it is / does: Remote desktop client.
- Example / where you see it: `remmina`
- Practical and security note: Verify server certificates for RDP and VNC.

### `file-roller`
- What it is / does: Archive manager.
- Example / where you see it: `file-roller archive.zip`
- Practical and security note: Inspect archive contents before extracting.

### `nautilus`
- What it is / does: GNOME file manager.
- Example / where you see it: `nautilus ~/Documents`
- Practical and security note: Show hidden files only when needed.

### `gnome-terminal`
- What it is / does: Default terminal.
- Example / where you see it: `gnome-terminal`
- Practical and security note: Profiles can run custom commands; review imported profiles.

### `gedit / gnome-text-editor`
- What it is / does: Graphical text editor.
- Example / where you see it: `gedit notes.txt`
- Practical and security note: Use a code editor for scripts to see syntax errors.

### `vim / nano`
- What it is / does: Terminal editors.
- Example / where you see it: `nano /etc/hosts`
- Practical and security note: Learn save and exit before editing critical files.

## 5.3 Ubuntu server first-hour checklist

- Create a named admin user with SSH key; disable root password login.
- Update packages and enable automatic security updates.
- Set hostname, timezone and NTP.
- Firewall: deny inbound by default, allow SSH from trusted sources, open only role ports.
- Install fail2ban or rate-limit SSH.
- Enable log rotation and send logs off-box for important servers.
- Back up configuration and data; test restore.
- Document every service, port, owner and renewal date.

## 5.4 Common Ubuntu problems and first checks

| Symptom | First checks |
| --- | --- |
| No internet | ip addr, ip route, resolvectl status, ping gateway then DNS |
| Disk full | df -h, du on /var/log, journalctl --disk-usage, old kernels |
| Service will not start | systemctl status, journalctl -u service, config test command |
| SSH refused | ss -tlnp, ufw status, sshd config, fail2ban bans |
| Update failure | apt update output, disk space, broken sources in /etc/apt |
| Slow desktop | top, free -h, disk health, browser tab load, graphics driver |
| Permission denied | ls -l, id, namei -l path, AppArmor denials in journal |

# Part 6: macOS

## 6.1 Foundations

macOS is built on Darwin, an open-source Unix foundation. The XNU kernel combines Mach and BSD
components. APFS is the file system, optimised for SSDs with snapshots, cloning and encryption.
launchd starts services and user agents. System Integrity Protection (SIP) restricts even root from
modifying protected system locations. Gatekeeper checks downloaded applications. XProtect provides
built-in malware signatures. TCC (Transparency, Consent and Control) asks permission for camera,
microphone, contacts, location and full disk access.

| Feature | Purpose | User action |
| --- | --- | --- |
| SIP | Protect system files and processes | Leave enabled; check csrutil status |
| Gatekeeper | Verify downloaded app signing and notarisation | Do not bypass warnings for unknown developers |
| XProtect | Built-in malware detection updates | Keep macOS updated |
| FileVault | Full-disk encryption | Store recovery key safely |
| TCC prompts | Per-app privacy permissions | Review Privacy and Security settings monthly |
| Find My Mac | Locate, lock or erase a lost Mac | Enable before loss, use strong Apple ID password and MFA |
| Time Machine | Versioned backups | Encrypt backup disk and test restore |
| Activation Lock | Stops reuse of a stolen Mac | Keep Apple ID credentials protected |

## 6.2 Important macOS paths

### `/Applications`
- What it is / does: Installed applications for all users.
- Example / where you see it: `ls -ld /Applications`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/System`
- What it is / does: Protected operating system files; SIP guards much of it.
- Example / where you see it: `ls -ld /System`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/Library`
- What it is / does: System-wide support files, launch daemons and preferences.
- Example / where you see it: `ls -ld /Library`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `~/Library`
- What it is / does: Per-user application support, preferences and caches.
- Example / where you see it: `ls -ld ~/Library`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `~/Library/LaunchAgents`
- What it is / does: Programs started when that user logs in.
- Example / where you see it: `ls -ld ~/Library/LaunchAgents`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/Library/LaunchAgents`
- What it is / does: Agents started for users at login.
- Example / where you see it: `ls -ld /Library/LaunchAgents`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/Library/LaunchDaemons`
- What it is / does: Root daemons started at boot.
- Example / where you see it: `ls -ld /Library/LaunchDaemons`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/etc`
- What it is / does: Unix configuration, much of it linked into /private/etc.
- Example / where you see it: `ls -ld /etc`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/private/var/log`
- What it is / does: System logs.
- Example / where you see it: `ls -ld /private/var/log`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/Users/<name>`
- What it is / does: Home folder for a user.
- Example / where you see it: `ls -ld /Users/<name>`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/Volumes`
- What it is / does: Mounted disks and disk images.
- Example / where you see it: `ls -ld /Volumes`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/opt/homebrew`
- What it is / does: Homebrew on Apple silicon Macs.
- Example / where you see it: `ls -ld /opt/homebrew`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/usr/local`
- What it is / does: Homebrew on Intel Macs and local software.
- Example / where you see it: `ls -ld /usr/local`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `~/Library/Keychains`
- What it is / does: Keychain databases for passwords and certificates.
- Example / where you see it: `ls -ld ~/Library/Keychains`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

### `/Library/Application Support`
- What it is / does: Shared application data.
- Example / where you see it: `ls -ld /Library/Application Support`
- Practical and security note: LaunchAgents and LaunchDaemons are persistence locations; review unknown plists.

## 6.3 macOS command catalogue

### `sw_vers`
- What it is / does: macOS version and build.
- Example / where you see it: `sw_vers`
- Practical and security note: Include build number in support reports.

### `system_profiler`
- What it is / does: Hardware and software inventory.
- Example / where you see it: `system_profiler SPHardwareDataType`
- Practical and security note: Serial numbers are sensitive; redact before sharing.

### `csrutil status`
- What it is / does: System Integrity Protection state.
- Example / where you see it: `csrutil status`
- Practical and security note: Disabled SIP needs a strong reason.

### `spctl --status`
- What it is / does: Gatekeeper state.
- Example / where you see it: `spctl --status`
- Practical and security note: Keep assessments enabled.

### `fdesetup status`
- What it is / does: FileVault state.
- Example / where you see it: `fdesetup status`
- Practical and security note: Encryption plus recovery key equals laptop safety.

### `diskutil list`
- What it is / does: Disks and partitions.
- Example / where you see it: `diskutil list`
- Practical and security note: Identify the correct disk before erase commands.

### `diskutil info`
- What it is / does: Volume details.
- Example / where you see it: `diskutil info /`
- Practical and security note: Check APFS container and encryption state.

### `tmutil status`
- What it is / does: Time Machine status.
- Example / where you see it: `tmutil status`
- Practical and security note: A backup that never completes is not a backup.

### `launchctl list`
- What it is / does: Loaded launchd jobs.
- Example / where you see it: `launchctl list`
- Practical and security note: Unknown labels deserve plist inspection.

### `launchctl print`
- What it is / does: Detailed job information.
- Example / where you see it: `launchctl print gui/$(id -u)`
- Practical and security note: Modern replacement for old load and unload habits.

### `plutil`
- What it is / does: Validate and convert plist files.
- Example / where you see it: `plutil -lint file.plist`
- Practical and security note: Check syntax before loading a daemon.

### `defaults read`
- What it is / does: Read preference values.
- Example / where you see it: `defaults read com.apple.finder`
- Practical and security note: Preferences are per-domain; back up before writes.

### `defaults write`
- What it is / does: Change preference values.
- Example / where you see it: `defaults write com.apple.finder ShowPathbar -bool true`
- Practical and security note: Some changes need app restart or logout.

### `open`
- What it is / does: Open files, folders and apps.
- Example / where you see it: `open .`
- Practical and security note: Opens Finder at the current folder.

### `pbcopy / pbpaste`
- What it is / does: Clipboard from terminal.
- Example / where you see it: `echo test | pbcopy`
- Practical and security note: Clipboard contents leak between apps; clear secrets.

### `screencapture`
- What it is / does: Screenshot from command line.
- Example / where you see it: `screencapture -i shot.png`
- Practical and security note: Redact notifications and personal data.

### `caffeinate`
- What it is / does: Prevent sleep while a command runs.
- Example / where you see it: `caffeinate -i long-task`
- Practical and security note: Useful for backups and downloads.

### `pmset`
- What it is / does: Power management settings.
- Example / where you see it: `pmset -g`
- Practical and security note: Wake settings affect remote access and battery.

### `networksetup`
- What it is / does: Network service configuration.
- Example / where you see it: `networksetup -listallhardwareports`
- Practical and security note: DNS changes here affect the whole machine.

### `scutil --dns`
- What it is / does: DNS resolver configuration.
- Example / where you see it: `scutil --dns`
- Practical and security note: See per-interface resolvers and search domains.

### `route get default`
- What it is / does: Default gateway details.
- Example / where you see it: `route get default`
- Practical and security note: First check for no-internet reports.

### `ifconfig`
- What it is / does: Interface configuration.
- Example / where you see it: `ifconfig en0`
- Practical and security note: Legacy but still present; ipconfig has DHCP details.

### `ipconfig getifaddr`
- What it is / does: IP address of an interface.
- Example / where you see it: `ipconfig getifaddr en0`
- Practical and security note: Quick address check for sharing and labs.

### `lsof -i`
- What it is / does: Processes using network sockets.
- Example / where you see it: `sudo lsof -i -P -n`
- Practical and security note: Match listening ports to applications.

### `netstat -an`
- What it is / does: Sockets and routes.
- Example / where you see it: `netstat -an -p tcp`
- Practical and security note: Numeric output avoids DNS delays.

### `pfctl`
- What it is / does: Packet filter firewall control.
- Example / where you see it: `sudo pfctl -s info`
- Practical and security note: Application firewall and pf are different layers.

### `socketfilterfw`
- What it is / does: Application firewall tool.
- Example / where you see it: `/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate`
- Practical and security note: Check state before assuming protection.

### `codesign -dv`
- What it is / does: Inspect code signature.
- Example / where you see it: `codesign -dv /Applications/App.app`
- Practical and security note: Unsigned or ad-hoc signed apps need scrutiny.

### `xattr`
- What it is / does: Extended attributes including quarantine.
- Example / where you see it: `xattr -l file.dmg`
- Practical and security note: Quarantine flag triggers Gatekeeper checks.

### `mdls`
- What it is / does: Spotlight metadata for a file.
- Example / where you see it: `mdls file.pdf`
- Practical and security note: Metadata can reveal author and download source.

### `mdfind`
- What it is / does: Spotlight search from terminal.
- Example / where you see it: `mdfind "kMDItemFSName == *.pdf"`
- Practical and security note: Fast indexed search across the disk.

### `brew`
- What it is / does: Homebrew package manager.
- Example / where you see it: `brew update && brew upgrade`
- Practical and security note: Third-party taps are code trust decisions.

### `softwareupdate`
- What it is / does: Apple software updates from terminal.
- Example / where you see it: `softwareupdate -l`
- Practical and security note: List first, install with a restart plan.

### `dscl`
- What it is / does: Directory Service command line.
- Example / where you see it: `dscl . -list /Users`
- Practical and security note: Account changes need admin rights and care.

### `id / groups`
- What it is / does: Identity and group membership.
- Example / where you see it: `id`
- Practical and security note: Admin group membership is the key question.

### `sudo`
- What it is / does: Run as root after admin authentication.
- Example / where you see it: `sudo -l`
- Practical and security note: Lists what sudo allows you to run.

### `security find-certificate`
- What it is / does: Keychain certificate lookup.
- Example / where you see it: `security find-certificate -a`
- Practical and security note: Private keys need stricter handling than certificates.

### `log show`
- What it is / does: Unified log query.
- Example / where you see it: `log show --last 1h --predicate "eventMessage CONTAINS[c] error"`
- Practical and security note: Unified logs are huge; filter by time and subsystem.

### `log stream`
- What it is / does: Live unified log.
- Example / where you see it: `log stream --level error`
- Practical and security note: Useful while reproducing a fault.

### `top`
- What it is / does: Live processes.
- Example / where you see it: `top -o cpu`
- Practical and security note: Activity Monitor is the graphical equivalent.

### `ps aux`
- What it is / does: Process list.
- Example / where you see it: `ps aux | grep -i app`
- Practical and security note: Check user and command path together.

### `kill`
- What it is / does: Signal a process.
- Example / where you see it: `kill -TERM PID`
- Practical and security note: Force quit can lose unsaved work.

### `df -h / du -sh`
- What it is / does: Disk space and folder size.
- Example / where you see it: `du -sh ~/Library/Caches`
- Practical and security note: APFS snapshots can hold space invisibly.

### `tmutil listlocalsnapshots`
- What it is / does: Local Time Machine snapshots.
- Example / where you see it: `tmutil listlocalsnapshots /`
- Practical and security note: Explains missing free space.

### `hdiutil`
- What it is / does: Disk image creation and mounting.
- Example / where you see it: `hdiutil attach file.dmg`
- Practical and security note: Verify downloaded images before mounting.

### `installer`
- What it is / does: Install .pkg packages from terminal.
- Example / where you see it: `sudo installer -pkg file.pkg -target /`
- Practical and security note: Packages run scripts as root; trust the source.

### `pkgutil`
- What it is / does: Package receipts and contents.
- Example / where you see it: `pkgutil --pkgs`
- Practical and security note: Audit what installers placed on disk.

### `xcode-select`
- What it is / does: Command line developer tools.
- Example / where you see it: `xcode-select --install`
- Practical and security note: Needed for git and compilers on many Macs.

### `git`
- What it is / does: Version control.
- Example / where you see it: `git status`
- Practical and security note: SSH keys for Git need passphrases and correct permissions.

### `ssh / scp / rsync`
- What it is / does: Remote access and copying as on Linux.
- Example / where you see it: `ssh user@server`
- Practical and security note: Same key discipline as Linux.

### `say`
- What it is / does: Text to speech.
- Example / where you see it: `say "backup complete"`
- Practical and security note: Fun in labs, annoying in offices.

### `afplay`
- What it is / does: Play audio file.
- Example / where you see it: `afplay sound.aiff`
- Practical and security note: Media tools are built in.

### `sips`
- What it is / does: Scriptable image processing.
- Example / where you see it: `sips -g pixelWidth image.png`
- Practical and security note: Batch resize without opening an editor.

### `mdutil`
- What it is / does: Spotlight index control.
- Example / where you see it: `mdutil -s /`
- Practical and security note: Indexing state explains search gaps.

### `bless`
- What it is / does: Set boot volume.
- Example / where you see it: `sudo bless --info`
- Practical and security note: Wrong boot settings can strand a Mac.

### `nvram`
- What it is / does: Firmware variables.
- Example / where you see it: `nvram -p`
- Practical and security note: Some variables affect security; change with knowledge.

### `profiles`
- What it is / does: Configuration profiles.
- Example / where you see it: `profiles list`
- Practical and security note: MDM profiles control mail, Wi-Fi and restrictions.

## 6.4 macOS hardening checklist

- Automatic updates on; restart for security releases promptly.
- FileVault on, recovery key stored separately, strong login password.
- Firewall on with stealth mode where appropriate.
- Standard account for daily work; admin only for changes.
- Review Privacy and Security: full disk access, accessibility, screen recording, camera and microphone.
- Remove unknown LaunchAgents, LaunchDaemons and configuration profiles.
- Time Machine encrypted backups plus a second copy for important work.
- Find My Mac and Activation Lock enabled.
- Download software from the App Store or vendor site; verify signatures for tools.

# Part 7: Android

## 7.1 Architecture

Android runs on a Linux kernel with hardware abstraction layers, native libraries, the Android
Runtime (ART) and a Java/Kotlin framework. Each app normally receives its own Linux user ID, runs in
its own process and is confined by file permissions, SELinux policy and runtime permissions. Apps
are signed; updates must match the original signing key. Verified Boot checks the boot chain. File-
based encryption protects user data with keys tied to the lock screen credential and hardware-backed
keystore where available.

| Layer | Examples | Security role |
| --- | --- | --- |
| Linux kernel | Drivers, SELinux, cgroups | Isolation and resource control |
| HAL | Camera, audio, sensors, radio | Vendor code boundary |
| Native libraries | SQLite, OpenSSL/BoringSSL, media codecs | Parser bugs here are high value |
| ART runtime | App bytecode execution | Sandbox and permission enforcement support |
| Framework APIs | Activity, service, content provider | Permission checks at API boundaries |
| Applications | Browser, mail, banking, games | Least privilege per app |

## 7.2 Permissions and app safety

- Install from Google Play or a trusted enterprise store; sideloading bypasses review layers.
- Runtime permissions: camera, microphone, location, contacts, SMS, files. Grant while-in-use where possible.
- Accessibility service, device admin, VPN and notification access are powerful; grant rarely.
- Review apps with install-unknown-apps permission.
- Keep Play Protect on and read its warnings.
- Remove unused apps; every app is code, data collection and update risk.
- Banking and mail apps deserve biometric lock and strong account MFA.

## 7.3 Android settings and checks

### Security patch level
- What it is / does: Settings, About phone shows patch date.
- Example / where you see it: `Settings > About phone`
- Practical and security note: Old patch level means known kernel and framework holes remain.

### Play Protect
- What it is / does: Built-in app scanning.
- Example / where you see it: `Play Store > profile > Play Protect`
- Practical and security note: Run a scan after sideloading anything.

### App permissions
- What it is / does: Per-app permission manager.
- Example / where you see it: `Settings > Privacy > Permission manager`
- Practical and security note: Location, microphone and camera lists should be short.

### Device admin apps
- What it is / does: Apps that can enforce policy or wipe.
- Example / where you see it: `Settings > Security > Device admin apps`
- Practical and security note: Unknown admins can block removal.

### Accessibility services
- What it is / does: Apps that can read screen and act.
- Example / where you see it: `Settings > Accessibility > Installed apps`
- Practical and security note: Malware abuses this to steal codes and approve actions.

### VPN apps
- What it is / does: Traffic routing through an app.
- Example / where you see it: `Settings > Network > VPN`
- Practical and security note: A VPN app sees destinations and may log heavily.

### Notification access
- What it is / does: Apps reading notifications.
- Example / where you see it: `Settings > Notifications > Device and app notifications`
- Practical and security note: One-time codes appear in notifications.

### Install unknown apps
- What it is / does: Per-source sideload permission.
- Example / where you see it: `Settings > Apps > Special app access`
- Practical and security note: Browser and chat apps should normally be denied.

### Screen lock
- What it is / does: PIN, password, pattern, fingerprint, face.
- Example / where you see it: `Settings > Security > Screen lock`
- Practical and security note: Six-digit PIN minimum; password is stronger.

### Find My Device
- What it is / does: Locate, ring, lock or erase.
- Example / where you see it: `google.com/android/find`
- Practical and security note: Enable before loss and test sign-in.

### Backup
- What it is / does: Google One or manufacturer backup.
- Example / where you see it: `Settings > System > Backup`
- Practical and security note: Check what is excluded, especially authenticator data.

### Private DNS
- What it is / does: Encrypted DNS over TLS hostname.
- Example / where you see it: `Settings > Network > Private DNS`
- Practical and security note: Use a resolver you trust; some networks block it.

### Developer options
- What it is / does: USB debugging and advanced settings.
- Example / where you see it: `Settings > System > Developer options`
- Practical and security note: Turn USB debugging off when not developing.

### OEM unlocking
- What it is / does: Allows bootloader unlock.
- Example / where you see it: `Developer options`
- Practical and security note: Unlocking wipes data and weakens verified boot.

### Work profile
- What it is / does: Separate managed apps and data.
- Example / where you see it: `Settings > Passwords and accounts`
- Practical and security note: Keeps employer control away from personal apps.

## 7.4 ADB command catalogue

Android Debug Bridge is a developer tool. Enable it only on your own device, authorise only
computers you trust, and turn it off afterwards. ADB access is powerful: it can install apps, read
logs and copy data from debuggable apps.

### `adb devices`
- What it is / does: List connected authorised devices.
- Example / where you see it: `adb devices`
- Practical and security note: Unauthorised means approve the prompt on the phone.

### `adb shell`
- What it is / does: Open a shell on the device.
- Example / where you see it: `adb shell`
- Practical and security note: You are the shell user, not root on production builds.

### `adb shell getprop`
- What it is / does: Device properties and build fingerprint.
- Example / where you see it: `adb shell getprop ro.build.fingerprint`
- Practical and security note: Identifies exact build for vulnerability research.

### `adb shell pm list packages`
- What it is / does: Installed package names.
- Example / where you see it: `adb shell pm list packages -3`
- Practical and security note: -3 shows third-party apps only.

### `adb shell dumpsys package`
- What it is / does: Package details and permissions.
- Example / where you see it: `adb shell dumpsys package com.example.app`
- Practical and security note: Check requested and granted permissions.

### `adb install`
- What it is / does: Install an APK.
- Example / where you see it: `adb install app.apk`
- Practical and security note: Only install APKs from trusted sources.

### `adb uninstall`
- What it is / does: Remove an app.
- Example / where you see it: `adb uninstall com.example.app`
- Practical and security note: Data is removed unless -k keeps it.

### `adb pull / adb push`
- What it is / does: Copy files from or to device.
- Example / where you see it: `adb pull /sdcard/Download/file.txt`
- Practical and security note: Respect privacy; shared storage holds personal files.

### `adb logcat`
- What it is / does: System and app logs.
- Example / where you see it: `adb logcat -d | tail`
- Practical and security note: Logs can contain tokens and personal data.

### `adb bugreport`
- What it is / does: Full diagnostic report.
- Example / where you see it: `adb bugreport bug.zip`
- Practical and security note: Contains sensitive device data; share carefully.

### `adb shell dumpsys battery`
- What it is / does: Battery state and health clues.
- Example / where you see it: `adb shell dumpsys battery`
- Practical and security note: Useful for power troubleshooting.

### `adb shell dumpsys wifi`
- What it is / does: Wi-Fi state and scan info.
- Example / where you see it: `adb shell dumpsys wifi`
- Practical and security note: Saved network details are sensitive.

### `adb shell settings list secure`
- What it is / does: Secure settings values.
- Example / where you see it: `adb shell settings list secure`
- Practical and security note: Changing settings can break features.

### `adb shell cmd appops`
- What it is / does: App operations and permission modes.
- Example / where you see it: `adb shell cmd appops get com.example.app`
- Practical and security note: See background location and sensor access modes.

### `adb shell netstat / ss`
- What it is / does: Sockets on device where available.
- Example / where you see it: `adb shell ss -tulpn`
- Practical and security note: Limited without root; still useful.

### `adb shell ps -A`
- What it is / does: Processes.
- Example / where you see it: `adb shell ps -A`
- Practical and security note: Match packages to processes.

### `adb shell top`
- What it is / does: Live CPU and memory.
- Example / where you see it: `adb shell top -n 1`
- Practical and security note: Find runaway apps.

### `adb shell df -h`
- What it is / does: Storage usage.
- Example / where you see it: `adb shell df -h /data`
- Practical and security note: Full storage breaks updates and apps.

### `adb shell screencap`
- What it is / does: Screenshot to device file.
- Example / where you see it: `adb shell screencap -p /sdcard/shot.png`
- Practical and security note: Redact notifications before sharing.

### `adb shell screenrecord`
- What it is / does: Record screen video.
- Example / where you see it: `adb shell screenrecord /sdcard/demo.mp4`
- Practical and security note: Time limit applies; stop with Ctrl+C.

### `adb reboot`
- What it is / does: Restart device or bootloader/recovery.
- Example / where you see it: `adb reboot`
- Practical and security note: Bootloader mode is for flashing; know the exit path.

### `fastboot devices`
- What it is / does: List devices in bootloader mode.
- Example / where you see it: `fastboot devices`
- Practical and security note: Flashing wrong images can brick a phone.

### `fastboot flashing unlock`
- What it is / does: Unlock bootloader on supported devices.
- Example / where you see it: `fastboot flashing unlock`
- Practical and security note: Wipes data and changes security state; research devices only.

### `adb backup`
- What it is / does: Legacy backup; limited on modern Android.
- Example / where you see it: `adb backup -apk com.example.app`
- Practical and security note: Many apps opt out; do not rely on it.

### `adb shell am start`
- What it is / does: Start an activity by intent.
- Example / where you see it: `adb shell am start -a android.settings.SETTINGS`
- Practical and security note: Exported components are an app security topic.

### `adb shell service list`
- What it is / does: Binder services list.
- Example / where you see it: `adb shell service list`
- Practical and security note: Framework internals for advanced study.

### `adb shell cmd package resolve-activity`
- What it is / does: Resolve intent handlers.
- Example / where you see it: `adb shell cmd package resolve-activity --brief -a android.intent.action.VIEW`
- Practical and security note: Shows which app handles a link or file.

### `adb tcpip`
- What it is / does: ADB over network on older workflows.
- Example / where you see it: `adb tcpip 5555`
- Practical and security note: Network ADB is dangerous on shared Wi-Fi; prefer USB or paired wireless debugging.

### `adb pair`
- What it is / does: Pair wireless debugging with code.
- Example / where you see it: `adb pair 192.168.1.10:37123`
- Practical and security note: Pair only on trusted networks.

### `adb kill-server`
- What it is / does: Stop ADB server.
- Example / where you see it: `adb kill-server`
- Practical and security note: Clears stuck connections.

## 7.5 Root, custom ROMs and risk

Root access removes the app sandbox boundary for anything granted superuser rights. It enables deep
customisation and research, and also lets malware or a careless app modify the system, read other
app data and defeat banking checks. Custom ROMs can extend life of old phones, but update speed,
verified boot, SELinux mode and signing quality decide whether they are safer or weaker than stock.
For a main phone holding banking and identity, a supported stock device with current patches is
usually the safer choice. For research, use a separate test phone with no personal accounts.

## 7.6 Android hardening checklist

- Buy devices with long, prompt security update commitments.
- Strong screen lock, biometrics as convenience, Find My Device on.
- Play Protect on; sideloading off; remove unused apps.
- Review accessibility, device admin, VPN, notification and unknown-install access.
- Per-app permissions minimal; location approximate and while-in-use.
- USB debugging off; revoke authorised computers you no longer use.
- Back up photos, contacts and authenticator recovery codes.
- Separate work profile or second phone for high-risk work.

# Part 8: iOS and iPadOS

## 8.1 Architecture and protections

iOS shares the Darwin foundation with macOS but is far more locked down. Apps come from the App
Store or managed enterprise distribution, run in sandboxes, and declare entitlements for special
capabilities. Code signatures are checked at launch and runtime. The Secure Enclave is a separate
processor handling keys for encryption, Face ID and Touch ID. Data protection classes encrypt files
with keys tied to device state and passcode. System updates are the main defence; jailbreaking
removes many protections.

| Protection | Purpose | Note |
| --- | --- | --- |
| App sandbox | Each app has its own container | Documents sharing is explicit |
| Entitlements | Signed permission for special capabilities | Examples: iCloud, push, associated domains |
| Code signing | Only approved code runs | Sideloading is limited and risky |
| Secure Enclave | Isolated key and biometric processing | Passcode still matters |
| Data Protection | Per-file encryption classes | Before first unlock, much data stays sealed |
| App Tracking Transparency | Ask before cross-app tracking | Deny by default for most apps |
| Lockdown Mode | Extra protection for targeted users | Reduces features; for high-risk people |
| Rapid Security Responses | Fast security fixes between releases | Install promptly |

## 8.2 iOS checks and settings

### Software update
- What it is / does: Settings, General, Software Update.
- Example / where you see it: `Settings > General > Software Update`
- Practical and security note: Automatic updates on; install security responses quickly.

### Passcode and Face ID
- What it is / does: Device unlock and biometric settings.
- Example / where you see it: `Settings > Face ID and Passcode`
- Practical and security note: Alphanumeric passcode is strongest; require passcode immediately.

### App privacy report
- What it is / does: Sensor and network access by apps.
- Example / where you see it: `Settings > Privacy and Security > App Privacy Report`
- Practical and security note: Review camera, microphone, location and tracking domains.

### Location services
- What it is / does: Per-app location access.
- Example / where you see it: `Settings > Privacy and Security > Location Services`
- Practical and security note: Precise location only where truly needed.

### Tracking
- What it is / does: Cross-app tracking requests.
- Example / where you see it: `Settings > Privacy and Security > Tracking`
- Practical and security note: Turn off Allow Apps to Request to Track if you always deny.

### Photos access
- What it is / does: Full or limited library access.
- Example / where you see it: `Settings > Privacy and Security > Photos`
- Practical and security note: Limited access is enough for most apps.

### Microphone and camera
- What it is / does: Sensor permissions.
- Example / where you see it: `Settings > Privacy and Security`
- Practical and security note: Lists should be short and expected.

### Local network
- What it is / does: Apps discovering devices on Wi-Fi.
- Example / where you see it: `Settings > Privacy and Security > Local Network`
- Practical and security note: Deny for apps with no local-device feature.

### VPN and device management
- What it is / does: Profiles and VPN configurations.
- Example / where you see it: `Settings > General > VPN and Device Management`
- Practical and security note: Unknown profiles can control mail, Wi-Fi and trust.

### Certificates trust
- What it is / does: Root certificate trust settings.
- Example / where you see it: `Settings > General > About > Certificate Trust Settings`
- Practical and security note: Manually trusted roots can intercept TLS; review them.

### Find My iPhone
- What it is / does: Locate, Lost Mode, erase, Activation Lock.
- Example / where you see it: `Settings > Apple ID > Find My`
- Practical and security note: Enable before loss; keep Apple ID MFA strong.

### iCloud backup
- What it is / does: Encrypted cloud backup options.
- Example / where you see it: `Settings > Apple ID > iCloud > iCloud Backup`
- Practical and security note: Advanced Data Protection strengthens iCloud encryption where available.

### Screen Time
- What it is / does: Restrictions and content limits.
- Example / where you see it: `Settings > Screen Time`
- Practical and security note: Can block account and passcode changes with a separate code.

### Lockdown Mode
- What it is / does: High-risk targeted attack protection.
- Example / where you see it: `Settings > Privacy and Security > Lockdown Mode`
- Practical and security note: Trade-off: some attachments, links and features limited.

### Stolen Device Protection
- What it is / does: Extra checks away from familiar places.
- Example / where you see it: `Settings > Face ID and Passcode`
- Practical and security note: Delays sensitive changes if passcode is observed.

### Background app refresh
- What it is / does: Apps updating in background.
- Example / where you see it: `Settings > General > Background App Refresh`
- Practical and security note: Battery and data control; not a primary security control.

### Analytics and improvements
- What it is / does: Diagnostics sharing.
- Example / where you see it: `Settings > Privacy and Security > Analytics and Improvements`
- Practical and security note: Share only if you accept the data flow.

### Safety Check
- What it is / does: Review people and app access quickly.
- Example / where you see it: `Settings > Privacy and Security > Safety Check`
- Practical and security note: Important in coercive or shared-account situations.

## 8.3 iOS versus Android security

| Point | iOS | Android |
| --- | --- | --- |
| App source | App Store centred | Play Store plus possible sideloading |
| Customisation | Limited | Broad, including launchers and ROMs |
| Update control | Apple directly, long support | Vendor and carrier vary; Pixel and Samsung lead |
| Sandbox | Strong, entitlement based | Strong, UID plus SELinux based |
| File access | App containers, Files app | Shared storage with scoped access |
| Research access | Restricted; jailbreak needed for deep access | ADB and unlockable devices aid research |
| Main risk | Phishing, profiles, Apple ID theft | Sideloading, accessibility malware, old patch level |

## 8.4 Jailbreak and sideloading risk

Jailbreaking exploits the system to remove signature and sandbox restrictions. It enables tweaks and
research, and also lets any installed tweak run with high privilege, weakens banking and enterprise
checks, and often delays updates. Sideloaded or enterprise-signed apps outside the App Store can be
revoked, malicious or privacy-invasive. Use a separate research device, never the phone holding your
main Apple ID, banking and authenticator.

## 8.5 iOS hardening checklist

- Automatic updates and rapid security responses on.
- Strong passcode, Face ID, Stolen Device Protection, Find My on.
- Apple ID with unique password, MFA and recovery contacts or key where appropriate.
- Review profiles, VPNs, trusted certificates and device management.
- Privacy permissions minimal; App Privacy Report reviewed.
- Lockdown Mode for high-risk users who accept feature limits.
- Encrypted backup and tested restore path.

# Part 9: Server Operating Systems

## 9.1 Server roles

### Domain controller / directory
- What it is / does: Central identity, authentication and policy.
- Example / where you see it: `Active Directory Domain Services, LDAP`
- Practical and security note: Tier-zero asset; protect like the keys to the kingdom.

### DNS server
- What it is / does: Name resolution for clients and services.
- Example / where you see it: `Windows DNS, BIND, Unbound`
- Practical and security note: Poisoning or outage breaks everything by name.

### DHCP server
- What it is / does: Automatic IP configuration.
- Example / where you see it: `Windows DHCP, ISC Kea`
- Practical and security note: Rogue DHCP redirects clients; use snooping on switches.

### File server
- What it is / does: Shared folders with ACLs.
- Example / where you see it: `SMB, NFS`
- Practical and security note: Share permissions plus file permissions both apply on Windows.

### Web server
- What it is / does: HTTP and HTTPS applications.
- Example / where you see it: `IIS, Apache, Nginx`
- Practical and security note: Patch the server, framework and application together.

### Database server
- What it is / does: Structured data storage and queries.
- Example / where you see it: `SQL Server, PostgreSQL, MySQL`
- Practical and security note: Never expose directly to the internet.

### Mail server
- What it is / does: SMTP, IMAP and POP3 services.
- Example / where you see it: `Exchange, Postfix and Dovecot`
- Practical and security note: SPF, DKIM and DMARC protect domain reputation.

### Proxy server
- What it is / does: Intermediary for web traffic.
- Example / where you see it: `Squid, Nginx reverse proxy`
- Practical and security note: Logs contain browsing history; protect them.

### VPN server
- What it is / does: Remote access tunnel endpoint.
- Example / where you see it: `WireGuard, OpenVPN, RRAS`
- Practical and security note: MFA and device checks before network access.

### Backup server
- What it is / does: Stores and manages backups.
- Example / where you see it: `Veeam, Bacula, rsync targets`
- Practical and security note: Immutable copies defeat ransomware deletion.

### Monitoring server
- What it is / does: Metrics, alerts and dashboards.
- Example / where you see it: `Zabbix, Prometheus, Grafana`
- Practical and security note: Monitoring credentials often have broad read access.

### Log server / SIEM
- What it is / does: Collects and correlates events.
- Example / where you see it: `Splunk, Elastic, Wazuh`
- Practical and security note: Time sync and retention decide usefulness.

### Virtualisation host
- What it is / does: Runs virtual machines.
- Example / where you see it: `Hyper-V, ESXi, Proxmox, KVM`
- Practical and security note: Host compromise equals every guest compromised.

### Container host
- What it is / does: Runs containers and orchestrators.
- Example / where you see it: `Docker, Kubernetes nodes`
- Practical and security note: Image provenance and runtime policy are key.

### Print server
- What it is / does: Central printing.
- Example / where you see it: `Windows Print Services, CUPS`
- Practical and security note: Spooler vulnerabilities argue for isolation.

### Update server
- What it is / does: Distributes patches.
- Example / where you see it: `WSUS, apt mirrors, Satellite`
- Practical and security note: Compromised update path reaches every client.

### Certificate authority
- What it is / does: Issues internal certificates.
- Example / where you see it: `AD CS, step-ca, OpenSSL CA`
- Practical and security note: Protect CA keys offline or in HSM where possible.

### RADIUS / NPS
- What it is / does: Network authentication for Wi-Fi and VPN.
- Example / where you see it: `FreeRADIUS, Windows NPS`
- Practical and security note: Shared secrets and certificate validation matter.

### FTP / SFTP server
- What it is / does: File transfer.
- Example / where you see it: `vsftpd, OpenSSH SFTP`
- Practical and security note: Plain FTP sends passwords in clear; use SFTP or FTPS.

### Terminal / RDS server
- What it is / does: Remote desktops and applications.
- Example / where you see it: `Remote Desktop Services, xrdp`
- Practical and security note: Session hosts are high-value lateral-movement points.

## 9.2 Windows Server versus Linux server

| Point | Windows Server | Linux server |
| --- | --- | --- |
| Identity | Active Directory, Group Policy | LDAP, Kerberos, local users, SSSD |
| Management | GUI, PowerShell, RSAT | SSH, shell, Ansible and similar automation |
| Web stack | IIS and .NET | Nginx/Apache with many languages |
| Patching | Windows Update, WSUS | apt/dnf with repositories |
| Licensing | Per-core and CAL costs | Mostly free distributions, paid support optional |
| Attack surface | SMB, RDP, WinRM, AD services | SSH, web stack, exposed services |
| Best fit | Microsoft estates and AD | Cloud, web, containers and automation |

## 9.3 Network service ports to know

| Port | Protocol / service | Note |
| --- | --- | --- |
| 21 | FTP | Cleartext; replace with SFTP |
| 22 | SSH / SFTP | Key authentication, rate limiting |
| 23 | Telnet | Cleartext; disable |
| 25 | SMTP | Mail relay rules must prevent open relay |
| 53 | DNS UDP/TCP | Restrict recursion to clients |
| 67 | DHCP server UDP | Authorise servers, watch rogue offers |
| 80 | HTTP | Redirect to HTTPS |
| 88 | Kerberos | Domain authentication |
| 110 | POP3 | Use TLS version 995 |
| 123 | NTP UDP | Time source integrity |
| 135 | Windows RPC endpoint mapper | Restrict to management networks |
| 137 | NetBIOS name service | Legacy; disable where possible |
| 139 | NetBIOS session | Legacy SMB transport |
| 143 | IMAP | Use TLS version 993 |
| 161 | SNMP UDP | Change community strings; prefer SNMPv3 |
| 389 | LDAP | Use LDAPS 636 or StartTLS |
| 443 | HTTPS | Certificate expiry monitoring |
| 445 | SMB | Patch urgently, never expose to internet |
| 465 | SMTPS | Mail submission over TLS |
| 514 | Syslog UDP | Prefer TCP/TLS forwarding |
| 587 | SMTP submission | Authenticated client mail |
| 636 | LDAPS | Directory over TLS |
| 993 | IMAPS | Mail over TLS |
| 995 | POP3S | Mail over TLS |
| 1433 | Microsoft SQL Server | Database; internal only |
| 3306 | MySQL / MariaDB | Database; internal only |
| 3389 | Remote Desktop | VPN or gateway plus MFA only |
| 5432 | PostgreSQL | Database; internal only |
| 5900 | VNC | Tunnel through SSH or VPN |
| 5985 | WinRM HTTP | Prefer HTTPS 5986 and source limits |
| 5986 | WinRM HTTPS | Remote PowerShell management |
| 8080 | Alternate HTTP | Admin panels often hide here; authenticate strongly |
| 8443 | Alternate HTTPS | Check certificate and default credentials |

## 9.4 Server hardening rules

- One role per server where practical; no browsing or mail on servers.
- Patch OS, firmware, applications and dependencies on a schedule.
- Admin access through jump host or VPN with MFA; unique admin accounts.
- Firewall allow-list by source and port; deny by default.
- Disable unused services, shares, protocols and default accounts.
- Central logging with alerts for logon failure, privilege change and service install.
- Backups immutable or offline, restore tested, retention matched to ransomware discovery time.
- Configuration managed as code or documented gold image.
- Vulnerability scans authenticated and regular; fix by risk, not only score.
- End-of-life operating systems isolated or replaced; compensating controls are temporary.

# Part 10: Embedded Systems and RTOS

## 10.1 Where embedded operating systems live

### Home router
- What it is / does: Linux-based firmware, web admin, DHCP, DNS, NAT and Wi-Fi.
- Example / where you see it: `Home router`
- Practical and security note: Change default admin password, update firmware, disable remote admin and UPnP if unused.

### IP camera
- What it is / does: Embedded Linux, RTSP stream, web interface.
- Example / where you see it: `IP camera`
- Practical and security note: Unique password, isolated VLAN, no direct internet exposure.

### Printer
- What it is / does: Firmware, web panel, print protocols.
- Example / where you see it: `Printer`
- Practical and security note: Stored documents and address books are sensitive; patch and restrict.

### Smart TV
- What it is / does: Android TV, Tizen, webOS or similar.
- Example / where you see it: `Smart TV`
- Practical and security note: Microphone and viewing data privacy; separate network where possible.

### NAS storage
- What it is / does: Linux-based file services and apps.
- Example / where you see it: `NAS storage`
- Practical and security note: Ransomware target; snapshots, MFA, no exposed admin panel.

### Industrial controller
- What it is / does: RTOS or embedded Linux in PLC and HMI.
- Example / where you see it: `Industrial controller`
- Practical and security note: Safety first; network segmentation and change control are strict.

### Medical device
- What it is / does: Regulated embedded software.
- Example / where you see it: `Medical device`
- Practical and security note: Patching needs vendor validation; isolate and monitor.

### Vehicle systems
- What it is / does: Many ECUs, infotainment Linux or Android Automotive.
- Example / where you see it: `Vehicle systems`
- Practical and security note: Update signing and diagnostic access control are critical.

### Point-of-sale terminal
- What it is / does: Windows IoT, Android or Linux.
- Example / where you see it: `Point-of-sale terminal`
- Practical and security note: Card data rules, allow-listing and segmentation.

### Access control panel
- What it is / does: Door controllers and badge readers.
- Example / where you see it: `Access control panel`
- Practical and security note: Physical security depends on network and credential protection.

### Drone / robot
- What it is / does: RTOS flight control plus Linux companion computer.
- Example / where you see it: `Drone / robot`
- Practical and security note: Failsafe behaviour and signed updates matter.

### Smart meter
- What it is / does: Constrained embedded OS and radio.
- Example / where you see it: `Smart meter`
- Practical and security note: Privacy, tamper resistance and long update life.

### Wearable
- What it is / does: WatchOS, Wear OS or RTOS.
- Example / where you see it: `Wearable`
- Practical and security note: Health data sensitivity and phone pairing security.

### Game console
- What it is / does: Custom OS based on BSD, Linux or Windows ideas.
- Example / where you see it: `Game console`
- Practical and security note: Account MFA and parental controls.

### ATM / kiosk
- What it is / does: Hardened Windows or Linux.
- Example / where you see it: `ATM / kiosk`
- Practical and security note: Allow-listing, physical tamper checks, encrypted disks.

## 10.2 RTOS concepts

- Deterministic timing: worst-case response is designed and measured.
- Tasks have priorities; the highest ready task preempts lower ones.
- Interrupt latency and context-switch time are specified, not hoped for.
- Memory is often static to avoid allocation failure at runtime.
- Watchdog timers reset a hung system into a safe state.
- Examples: FreeRTOS, Eclipse ThreadX, Zephyr, QNX, VxWorks.

## 10.3 Embedded security failures

- Default or hard-coded credentials shared across all devices.
- Unsigned firmware updates accepted from the network.
- Debug interfaces such as UART and JTAG left enabled in production.
- Old TLS libraries and expired certificates that users are trained to ignore.
- No update mechanism, or updates stop after two years while device lives for ten.
- Cloud dependency that bricks the device when the vendor shuts down.
- Unencrypted storage of Wi-Fi passwords, tokens and personal data.

## 10.4 IoT owner checklist

- Change default passwords; unique password per device.
- Update firmware; enable automatic updates where offered.
- Put IoT on a separate Wi-Fi network or VLAN.
- Disable remote administration, UPnP and unused services.
- Turn off microphones, cameras and cloud features you do not use.
- Replace devices that no longer receive security updates.
- Factory-reset before selling or disposing of a device.

# Part 11: Cross-Platform Comparison

| Point | Windows | Linux | macOS | Android | iOS |
| --- | --- | --- | --- | --- | --- |
| Kernel | NT kernel | Linux | XNU (Darwin) | Linux | XNU (Darwin) |
| File system | NTFS | ext4, XFS, Btrfs | APFS | ext4/F2FS | APFS |
| Admin identity | Administrator, SYSTEM | root via sudo | admin via sudo | App sandbox, no root normally | No user root; system controlled |
| Terminal | PowerShell, CMD | Bash, zsh | zsh, Bash | Limited; ADB shell | No general shell |
| Packages | winget, MSI, Store | apt, dnf, pacman, snap | App Store, Homebrew | Play Store, APK | App Store |
| Services | Windows services | systemd units | launchd daemons/agents | Android services | System daemons, app extensions |
| Logs | Event Log | journal, /var/log | Unified log | logcat | Unified log, sysdiagnose |
| Encryption | BitLocker | LUKS | FileVault | File-based encryption | Data Protection |
| App isolation | User ACLs, AppContainer | Users, namespaces, AppArmor/SELinux | Sandbox, TCC, SIP | UID sandbox, SELinux | Sandbox, entitlements |
| Update control | Microsoft | Distribution | Apple | Vendor and Google | Apple |

## 11.1 Choosing an operating system for a job

- Daily office and gaming with Microsoft software: Windows.
- Development, servers, containers and security labs: Linux.
- Apple hardware, iOS development and design tools: macOS.
- Affordable phones and research flexibility: Android with long updates.
- Privacy-focused phone with long support and simple management: iPhone.
- Penetration testing lab: Kali in a VM, not as the only daily system.
- Old laptop revival: lightweight Linux flavour with current security support.

## 11.2 Permission models compared

Windows uses ACLs with allow and deny entries, inheritance and privileges. Linux traditionally uses
owner/group/others mode bits, with ACLs and capabilities as extensions, plus SELinux or AppArmor
mandatory policy. macOS combines Unix permissions with SIP, TCC privacy prompts and app sandbox
entitlements. Android assigns each app a UID and mediates sensitive capabilities through runtime
permissions. iOS uses sandbox containers and signed entitlements. The names differ; the principle is
identical: identity plus least privilege plus audit.

## 11.3 Incident first checks by platform

| Question | Windows | Linux / macOS | Mobile |
| --- | --- | --- | --- |
| Who is logged in? | quser, Event 4624 | who, last, log show | Account and device sessions in settings |
| What is listening? | netstat -ano, Get-NetTCPConnection | ss -tulpn, lsof -i | VPN/profile/app review; limited visibility |
| What starts automatically? | Services, tasks, Run keys | systemd units, cron, LaunchAgents | Device admin, accessibility, profiles |
| What changed recently? | Event Log, update history | journal, package logs | App installs, profile changes, OS update |
| Is disk encrypted? | Get-BitLockerVolume | lsblk, fdesetup status | Passcode state and Find My status |

# Part 12: Hardening and Incident Checks

## 12.1 Universal hardening order

- Inventory: know devices, owners, OS versions and exposed services.
- Patch: OS, browser, applications, firmware and drivers.
- Identity: unique accounts, MFA, least privilege, remove dormant access.
- Network: firewall default deny, segment IoT and servers, VPN for admin.
- Data: encryption at rest, backups with restore tests, sharing review.
- Logging: centralise, synchronise time, alert on high-value events.
- Recovery: rebuild images, recovery keys, incident contacts and communication plan.

## 12.2 Signs that need investigation

- New administrator account or group member you cannot explain.
- Security log cleared, Defender disabled, firewall turned off.
- Unknown service, scheduled task, LaunchAgent or systemd unit running from a temp folder.
- Browser extensions or configuration profiles nobody installed deliberately.
- Password reset emails, MFA prompts or login alerts you did not trigger.
- Fans, CPU or network busy when the machine should be idle.
- Files renamed with strange extensions or ransom notes: disconnect and escalate.

## 12.3 What to record in a lab or incident note

- Date, time and timezone.
- Machine name, OS version and owner.
- Exact command or action taken.
- Output or screenshot reference.
- Interpretation: what it proves and what it does not prove.
- Next step and who approved it.
- Cleanup performed and verification result.

# Part 13: Labs and Practice Plan

## 13.1 Thirty practical exercises

1. Identify OS, version, kernel, hostname, user and groups on Windows and Linux.
2. Draw the boot sequence for your PC and phone from power button to login.
3. List listening ports on your machine and explain each process.
4. Create users and groups; test file access as each user.
5. Practise chmod values 400, 600, 644, 700, 750, 755 on test files.
6. Write the permission table from memory and check it.
7. Find five services on Windows and five systemd units on Linux; state their purpose.
8. Read authentication logs and find successful and failed logons.
9. Use PowerShell pipeline to list top ten processes by CPU.
10. Use grep, sort and uniq to count failed login sources in a sample log.
11. Hash a file on Windows, Linux and macOS or phone; compare results.
12. Create a VM snapshot, change a setting, restore and verify.
13. Install Ubuntu Server in a VM and complete the first-hour checklist.
14. Install Kali in a VM, update it, scan only the lab VM network.
15. Capture DNS traffic in Wireshark on your own machine and filter queries.
16. Inspect a web request in Burp against a local lab application.
17. Check Android patch level, permissions, accessibility and device admin apps.
18. Check iOS profiles, VPN, privacy report and trusted certificates.
19. Review macOS LaunchAgents, TCC permissions and FileVault state.
20. Map a home network: router, clients, open services, update state.
21. Change a router default password in a lab or document why it is already changed.
22. Test backup restore of one folder to a different location.
23. Create an SSH key pair, copy public key to a lab VM, disable password login there.
24. Configure ufw on a lab VM without locking out SSH.
25. Read a systemd unit file and explain ExecStart, User and Restart.
26. Read a Windows scheduled task XML and explain trigger and action.
27. Compare NTFS ACL, Linux mode bits and Android permission for one shared file scenario.
28. Write a one-page hardening report for your own laptop with evidence.
29. Explain process versus thread using a browser example.
30. Teach one concept from this note to another person in five minutes.

## 13.2 Four-week practice rhythm

| Week | Focus | Proof of work |
| --- | --- | --- |
| 1 | Fundamentals, Windows and Linux commands | Command notebook with outputs |
| 2 | Permissions, users, services and logs | Hardening checklist completed on lab VM |
| 3 | Kali tools against isolated lab targets | Short report with scope, evidence and fixes |
| 4 | Mobile, macOS, server and embedded review | Comparison table and home-network inventory |

Study in daily blocks: read, practise, write notes, then explain aloud. Four focused hours with
output beat eight passive hours. Keep a public GitHub note of sanitised lab learning; never publish
client data, passwords, private keys or unredacted logs.

# Part 14: Interview Questions and Answers

### What does an operating system do?
It manages hardware resources, schedules processes, protects memory, provides file systems and security, and gives applications a consistent interface.

### Kernel mode versus user mode?
Kernel mode has full hardware and memory access for the kernel and drivers. User mode is restricted; applications request services through system calls.

### Process versus thread?
A process has its own memory and resources. Threads run inside a process and share its memory, making them lighter but riskier for race conditions.

### What is a system call?
A controlled request from a program to the kernel, such as opening a file or creating a process.

### What is virtual memory?
Per-process address spaces mapped by page tables to RAM and disk, giving isolation and the illusion of large memory.

### What is a page fault?
Access to a page not currently in RAM; the OS loads or creates it. Constant faults cause thrashing.

### Deadlock conditions?
Mutual exclusion, hold and wait, no preemption and circular wait, all together.

### How do you prevent deadlock?
Consistent lock ordering, timeouts, avoiding nested locks and releasing resources promptly.

### What is least privilege?
Only the access required for a task, only for the time required.

### NTFS versus FAT32?
NTFS supports ACLs, journaling, encryption and large files. FAT32 is compatible but has almost no security.

### What is the Windows registry?
Hierarchical configuration database for system, hardware, services and applications.

### Why is SYSTEM powerful?
It is the OS identity with broad local rights; code running as SYSTEM can control the machine.

### Event 4625 means what?
Failed logon. Repeated events suggest password guessing or a broken service credential.

### PowerShell versus CMD?
PowerShell passes objects through pipelines and manages modern Windows; CMD is legacy text-based.

### Linux root UID?
Zero. Sudo grants controlled, logged elevation to authorised users.

### /etc/passwd versus /etc/shadow?
Passwd lists accounts and shells; shadow stores password hashes and is root-readable only.

### Permission 755 and 644?
755 is rwxr-xr-x for programs and folders. 644 is rw-r--r-- for normal files.

### Why is 777 dangerous?
Everyone can read, write and execute; any compromised account can modify the file.

### Folder execute permission?
It allows access to known names inside the folder; read allows listing names.

### What is systemd?
Init system and service manager on most Linux distributions; systemctl controls units and journalctl reads logs.

### apt update versus upgrade?
Update refreshes package lists. Upgrade installs available newer packages.

### Kali purpose?
Authorised security testing distribution with bundled tools; best in a VM or lab machine.

### Ubuntu LTS meaning?
Long Term Support release with years of security maintenance; preferred for servers and study machines.

### macOS SIP purpose?
System Integrity Protection restricts modification of protected system files even by root.

### Gatekeeper purpose?
Checks downloaded applications for signing and notarisation before first run.

### Android sandbox?
Each app gets its own UID, process, private storage and SELinux confinement, plus runtime permissions.

### Android root risk?
Root removes sandbox boundaries for granted apps and weakens banking and integrity checks.

### iOS entitlements?
Signed capabilities an app is allowed to use, such as iCloud or push notifications.

### Secure Enclave purpose?
Isolated processor for keys, encryption and biometric matching.

### Server hardening first steps?
Patch, unique admin with MFA, firewall allow-list, disable unused services, central logs, tested backups.

### Embedded device main risks?
Default passwords, unsigned or absent updates, exposed debug interfaces and flat networks.

### RTOS difference?
Deterministic deadlines by design for control and safety systems.

### Hypervisor type 1 versus 2?
Type 1 runs on hardware; type 2 runs as an application on a host OS.

### Container versus VM?
Containers share the host kernel; VMs run separate kernels on virtual hardware.

### What is ASLR?
Randomised memory layout so exploits cannot rely on fixed addresses.

### What is code signing?
Cryptographic proof of publisher and integrity checked before code runs.

### How do you find listening ports?
Windows netstat or Get-NetTCPConnection; Linux ss; macOS lsof. Match PID to process.

### How do you investigate failed logons?
Check source, account, time pattern, success after failures, and whether a service uses stale credentials.

### Backup rule 3-2-1?
Three copies, two media types, one off-site or offline; test restores.

### Why synchronise time?
Certificates, Kerberos, MFA and log correlation depend on correct clocks.

# Part 15: Glossary

- **ACL**: Access control list of who may do what to an object.
- **APFS**: Apple File System used by macOS and iOS.
- **ART**: Android Runtime that executes app bytecode.
- **ASLR**: Address space layout randomisation.
- **BIOS**: Legacy firmware interface replaced by UEFI.
- **Bootloader**: Program that loads the kernel.
- **Daemon**: Background service process, mainly Unix terminology.
- **DEP**: Data execution prevention; data memory is non-executable.
- **DHCP**: Dynamic Host Configuration Protocol for IP settings.
- **DNS**: Domain Name System translating names to addresses.
- **Driver**: Software controlling a hardware device.
- **Entitlement**: Signed iOS or macOS capability permission.
- **ext4**: Common Linux journaling file system.
- **Firmware**: Low-level software stored on hardware.
- **Gatekeeper**: macOS downloaded-app verification.
- **GID**: Numeric group identifier.
- **HAL**: Hardware abstraction layer.
- **Hypervisor**: Software that runs virtual machines.
- **Init**: First user process that starts services.
- **Journaling**: File system change logging for crash recovery.
- **Kernel**: Privileged OS core.
- **LaunchAgent**: macOS job started at user login.
- **LaunchDaemon**: macOS job started at boot as root.
- **LUKS**: Linux disk encryption standard.
- **MFA**: Multi-factor authentication.
- **NAT**: Network address translation.
- **NTFS**: Windows file system with ACLs and journaling.
- **Page fault**: Access to a memory page not in RAM.
- **PID**: Process identifier.
- **Plist**: Apple property list configuration file.
- **PowerShell**: Microsoft object-based shell and scripting language.
- **Registry**: Windows configuration database.
- **Root**: Linux superuser, UID 0.
- **RTOS**: Real-time operating system with deterministic deadlines.
- **Sandbox**: Isolation limiting a program access.
- **SELinux**: Mandatory access control in Linux and Android.
- **Service**: Background program providing a function.
- **Shell**: Command interpreter.
- **SID**: Windows security identifier.
- **SIP**: System Integrity Protection on macOS.
- **Snapshot**: Point-in-time VM or file system state.
- **SSH**: Secure Shell remote access protocol.
- **Sudo**: Controlled elevation to root on Unix-like systems.
- **Swap**: Disk space used as overflow memory.
- **System call**: Program request to the kernel.
- **systemd**: Linux init and service manager.
- **TCC**: macOS and iOS privacy consent framework.
- **TPM**: Trusted Platform Module for keys and measured boot.
- **UAC**: User Account Control elevation prompt on Windows.
- **UEFI**: Modern firmware interface.
- **UID**: Numeric user identifier.
- **Verified Boot**: Cryptographic boot-chain verification.
- **Virtual memory**: Per-process mapped address space.
- **VPN**: Virtual private network encrypted tunnel.
- **XNU**: Kernel used by macOS and iOS.

# Appendix A: Configuration Files and Data Locations

### `/etc/passwd`
- What it is / does: Linux account list: name, UID, GID, home and shell.
- Example / where you see it: `getent passwd user`
- Practical and security note: World-readable by design; password hashes are not here.

### `/etc/shadow`
- What it is / does: Linux password hashes and ageing policy.
- Example / where you see it: `sudo getent shadow user`
- Practical and security note: Root only; theft enables offline cracking.

### `/etc/group`
- What it is / does: Linux group list and members.
- Example / where you see it: `getent group sudo`
- Practical and security note: Check privileged groups during audits.

### `/etc/sudoers`
- What it is / does: Who may elevate and to what.
- Example / where you see it: `sudo visudo -c`
- Practical and security note: Edit with visudo only; syntax errors can lock out admin.

### `/etc/hosts`
- What it is / does: Local hostname overrides.
- Example / where you see it: `cat /etc/hosts`
- Practical and security note: Checked before DNS on many systems.

### `/etc/resolv.conf`
- What it is / does: DNS resolver configuration.
- Example / where you see it: `cat /etc/resolv.conf`
- Practical and security note: Often managed by systemd-resolved or NetworkManager.

### `/etc/fstab`
- What it is / does: File systems mounted at boot.
- Example / where you see it: `findmnt --verify`
- Practical and security note: Wrong entries can drop a server to emergency mode.

### `/etc/ssh/sshd_config`
- What it is / does: OpenSSH server policy.
- Example / where you see it: `sudo sshd -T`
- Practical and security note: Test with sshd -t before restarting.

### `/etc/crontab`
- What it is / does: System scheduled jobs.
- Example / where you see it: `cat /etc/crontab`
- Practical and security note: Review with /etc/cron.d and user crontabs.

### `/etc/apt/sources.list`
- What it is / does: Debian/Ubuntu package repositories.
- Example / where you see it: `apt policy`
- Practical and security note: Untrusted repositories equal untrusted root code.

### `/etc/systemd/system`
- What it is / does: Local systemd unit overrides.
- Example / where you see it: `systemctl cat ssh`
- Practical and security note: Overrides survive package updates.

### `/var/log/auth.log`
- What it is / does: Debian/Ubuntu authentication log.
- Example / where you see it: `sudo tail /var/log/auth.log`
- Practical and security note: First stop for SSH login investigation.

### `/var/log/syslog`
- What it is / does: General system log on Debian/Ubuntu.
- Example / where you see it: `tail /var/log/syslog`
- Practical and security note: Rotate and forward logs on servers.

### `~/.ssh/authorized_keys`
- What it is / does: Public keys allowed to log in as the user.
- Example / where you see it: `ls -l ~/.ssh`
- Practical and security note: Unknown keys are persistence; permissions 600.

### `~/.bashrc`
- What it is / does: Bash interactive shell startup.
- Example / where you see it: `cat ~/.bashrc`
- Practical and security note: Malicious aliases and PATH changes hide here.

### `~/.profile`
- What it is / does: Login shell startup.
- Example / where you see it: `cat ~/.profile`
- Practical and security note: Review for unknown commands.

### `C:\Windows\System32\drivers\etc\hosts`
- What it is / does: Windows local name overrides.
- Example / where you see it: `type C:\Windows\System32\drivers\etc\hosts`
- Practical and security note: Admin rights needed to edit; tampering redirects traffic.

### `HKLM Run key`
- What it is / does: Machine logon persistence location.
- Example / where you see it: `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`
- Practical and security note: Compare against known-good software.

### `Task Scheduler Library`
- What it is / does: Windows scheduled tasks.
- Example / where you see it: `Get-ScheduledTask`
- Practical and security note: Actions running from Temp or AppData are suspicious.

### `Windows Startup folders`
- What it is / does: Shortcuts run at logon.
- Example / where you see it: `shell:startup`
- Practical and security note: Per-user and all-users folders both matter.

### `~/Library/LaunchAgents`
- What it is / does: macOS user persistence location.
- Example / where you see it: `ls ~/Library/LaunchAgents`
- Practical and security note: Inspect plist ProgramArguments.

### `/Library/LaunchDaemons`
- What it is / does: macOS root persistence location.
- Example / where you see it: `ls /Library/LaunchDaemons`
- Practical and security note: Root daemons need vendor justification.

### `~/Library/Preferences`
- What it is / does: macOS per-user plist preferences.
- Example / where you see it: `ls ~/Library/Preferences`
- Practical and security note: Defaults domains map to these files.

### `AndroidManifest.xml`
- What it is / does: Android app components and permissions declaration.
- Example / where you see it: `aapt dump xmltree app.apk AndroidManifest.xml`
- Practical and security note: Exported components and permissions define attack surface.

### `Info.plist`
- What it is / does: iOS app metadata and usage descriptions.
- Example / where you see it: `plutil -p Info.plist`
- Practical and security note: Privacy strings should match real behaviour.

### `Entitlements.plist`
- What it is / does: Signed iOS/macOS capabilities.
- Example / where you see it: `codesign -d --entitlements - App.app`
- Practical and security note: Extra entitlements expand what a compromised app can do.

# Appendix B: Troubleshooting Scenarios

### Computer will not boot to login
- Likely area: Firmware, disk, bootloader, driver or update failure.
- First checks: Check firmware boot order, disk health, recovery environment and recent updates.
- Caution: Do not reinstall before copying important data from recovery or another machine.

### Login works, desktop is black
- Likely area: Shell, profile or graphics driver problem.
- First checks: Try safe mode, another user, restart Explorer or display manager, check logs.
- Caution: Profile corruption is different from account compromise.

### Internet works by IP, not by name
- Likely area: DNS failure.
- First checks: Test gateway, then DNS server, then nslookup or dig, check hosts file.
- Caution: Wrong DNS can also be hijacking; compare trusted resolver.

### One website fails, others work
- Likely area: Site, TLS, proxy or local cache issue.
- First checks: Test another browser and network, check certificate date and system clock.
- Caution: Do not bypass certificate warnings for banking or mail.

### Disk suddenly full
- Likely area: Logs, updates, snapshots, downloads or runaway application.
- First checks: df and du on Linux, Storage settings on Windows and macOS, journal size.
- Caution: Deleting logs destroys evidence; archive first if incident suspected.

### CPU always at 100 percent
- Likely area: Runaway process, malware, update or driver loop.
- First checks: Sort processes by CPU, check parent, path, signature and network activity.
- Caution: Mining malware often hides behind legitimate process names.

### Password stopped working
- Likely area: Expiry, keyboard layout, account lock, directory outage or compromise.
- First checks: Check caps lock, account status, lockout events and password age.
- Caution: Repeated guessing worsens lockout; use official reset path.

### SSH connection refused
- Likely area: Service down, firewall, wrong port or fail2ban ban.
- First checks: ss listening check, service status, firewall rules, auth log.
- Caution: Keep a console session open while changing SSH or firewall.

### SMB share access denied
- Likely area: Share permission, NTFS ACL, credentials or protocol version.
- First checks: Test effective access, group membership, saved credentials and SMB signing policy.
- Caution: Guest access fixes are security regressions.

### Printer prints garbage
- Likely area: Wrong driver, corrupted queue or firmware issue.
- First checks: Clear queue, reinstall vendor driver, test from another machine.
- Caution: Print spooler on servers should be isolated.

### Phone battery drains fast
- Likely area: App background activity, weak signal, old battery or malware.
- First checks: Battery usage by app, patch level, recently installed apps and profiles.
- Caution: Factory reset is last step after backup and account recovery check.

### App crashes after update
- Likely area: Bug, corrupted cache, OS incompatibility or storage full.
- First checks: Update OS and app, clear cache where safe, check storage and logs.
- Caution: Reinstall loses local data in some apps; back up first.

### Wi-Fi connects but no internet
- Likely area: Gateway, DNS, captive portal or ISP issue.
- First checks: Check IP, gateway, DNS, portal page and another device.
- Caution: Forget rogue open networks with similar names.

### Files changed extension
- Likely area: Ransomware or bulk rename mistake.
- First checks: Disconnect from network, preserve evidence, identify scope, escalate.
- Caution: Do not pay or run unknown decryptors without expert and legal advice.

### Browser redirects searches
- Likely area: Extension, DNS change, proxy setting or malware.
- First checks: Review extensions, proxy, hosts file, DNS and recently installed software.
- Caution: Reset browser only after recording suspicious extension IDs.

### MFA prompts you did not start
- Likely area: Password may be compromised and attacker is pushing approval.
- First checks: Deny prompt, change password from clean device, revoke sessions, check logins.
- Caution: Never approve to make prompts stop.

### Unknown device on home Wi-Fi
- Likely area: Guest, neighbour, IoT device or intruder.
- First checks: Compare MAC and hostname with inventory, change Wi-Fi password if unknown.
- Caution: Use WPA3 or WPA2-AES with long unique passphrase.

### Server time is wrong
- Likely area: NTP failure or virtualisation drift.
- First checks: timedatectl or w32tm status, check NTP sources and firewall UDP 123.
- Caution: Fix before troubleshooting certificates or Kerberos.

### Update keeps failing
- Likely area: Disk space, corrupted cache, policy or dependency conflict.
- First checks: Read exact error, free space, run DISM/SFC or apt fix-broken, check logs.
- Caution: Do not disable update service as a fix.

### USB device not recognised
- Likely area: Port, cable, driver, file system or device failure.
- First checks: Try another port and machine, check disk management or lsblk, inspect cable.
- Caution: Unknown USB storage can carry malware; scan and do not autorun.

# Part 16: References for Further Reading

- Microsoft Learn: Windows security, PowerShell, Event Log and registry documentation. https://learn.microsoft.com
- Linux man pages: chmod, systemctl, daemon, hier and command manuals. https://man7.org/linux/man-pages
- Debian and Ubuntu documentation: apt, server guide and security notices. https://documentation.ubuntu.com
- Kali Linux documentation and tool pages. https://www.kali.org/docs
- Apple Support and Platform Security guide: SIP, Gatekeeper, FileVault, iOS security. https://support.apple.com/guide/security
- Android Open Source Project: architecture, app sandbox and verified boot. https://source.android.com/docs
- OWASP: web and mobile security testing guides. https://owasp.org
- NIST Cybersecurity Framework and SP 800 series hardening guidance. https://www.nist.gov/cyberframework
- CIS Benchmarks for Windows, Linux, macOS and mobile hardening. https://www.cisecurity.org/cis-benchmarks

## Final note

Operating systems are the ground every other security skill stands on. If you know where files live,
who owns them, which process is running, what port is listening and which log records the truth,
tools stop being magic and become instruments. Practise on systems you own, write down what you did,
and keep every claim honest.

---
Md Esrafil Hossen
Cybersecurity Researcher, Dhaka

