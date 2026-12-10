# Windows Systems and Help Desk Lab

## Overview

Built a Windows 11 virtual machine in UTM on an M1 MacBook Pro, resolved installation and guest-driver issues, and checked the system before testing local user accounts and privileges.

## Environment

| Component | Configuration |
| --- | --- |
| Host | M1 MacBook Pro |
| Virtualization | UTM |
| Guest OS | Windows 11, ARM-based system |
| Resources configured | 8 GB RAM, 8 CPU cores, 80 GB virtual disk |
| Hostname | `WIN11-LAB01` |

## Troubleshooting and configuration

### 1. Complete initial setup without working network drivers

**Problem:** Windows setup required a network connection before the guest network drivers were available.

**Action:** Opened Command Prompt during setup and used `oobe\bypassnro` to complete the initial offline setup on this Windows build.

**Result:** Reached the Windows desktop and continued with guest-driver installation.

### 2. Restore networking and improve display integration

**Problem:** The installed VM had no network connectivity, limited display resolution, and incomplete integration with the host.

**Action:** Removed the Windows installation ISO from the virtual CD drive, mounted the UTM guest tools package, installed the guest drivers, and restarted Windows.

**Verification:** Checked Device Manager for the display and network adapters. Confirmed that networking worked and display integration improved after the restart.

### 3. Verify the baseline configuration

- Confirmed the hostname as `WIN11-LAB01`.
- Installed available Windows updates and restarted as required.
- Used `ipconfig /all` to inspect the adapter, IP configuration, gateway, and DNS settings.
- Ran `ping 1.1.1.1` to check external IP connectivity.
- Ran `ping microsoft.com` to check hostname resolution and connectivity.

**Observed result:** The captured ping tests each show four packets sent, four received, and zero packet loss. The hostname test resolved `microsoft.com` to an IP address.

### 4. Create local accounts and test privilege separation

**Action:** Created `labadmin` as a local administrator and `testuser` as a standard user using Command Prompt. Used `net localgroup Administrators labadmin /add` to add the administrator account to the local group and `net user` to review the accounts.

**Verification:** Signed in as the standard user and attempted to launch an elevated Command Prompt. User Account Control requested administrator credentials.

**Result:** Demonstrated the difference between a standard account and a local administrator account during elevation.

## Screenshots

### System information

![Windows 11 VM system information](screenshots/system-information.jpeg)

### Guest display and network drivers

![Device Manager showing the VirtIO display and Ethernet adapters](screenshots/device-manager.jpeg)

### Network and DNS checks

Selected identifiers were obscured in the source screenshot before publication.

![IP configuration and successful IP and hostname ping tests](screenshots/network-verification.jpeg)

### Local account creation

![Command Prompt showing local accounts and administrator group configuration](screenshots/local-account-creation.jpeg)

### UAC elevation test

![UAC requesting administrator credentials during the standard-user test](screenshots/uac-elevation-test.jpeg)

## Skills demonstrated

Windows deployment, virtual-machine configuration, guest-driver troubleshooting, basic networking and DNS checks, local account management, privilege separation, and documentation of results.
