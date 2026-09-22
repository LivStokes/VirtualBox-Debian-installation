# VirtualBox-Debian-installation Guide
A guide on how to create a Virtual Machine using Debian OS through VirtualBox hypervisor.

## Table of Contents
- [Overview](#overview)
- [1. Installation Process](#1-installation-process)
- [2. Hardware Setup](#2-hardware-setup)
- [3. Installing Debian](#3-installing-debian)
- [4. Manual Partitioning with Encrypted LVM](#4-manual-partitioning-with-encrypted-lvm)
- [5. Finishing the Installation](#5-finishing-the-installation)
- [6. Sudo, Users & Groups](#6-sudo-users--groups)
- [7. SSH Configuration](#7-ssh-configuration)
- [8. UFW Firewall](#8-ufw-firewall)
- [9. Sudo Policies](#9-sudo-policies)
- [10. Password Policy](#10-password-policy)
- [11. monitoring.sh Script](#11-monitoringsh-script)
- [12. Cron](#12-cron)
- [13. signature.txt](#13-signaturetxt)

## Overview
- **Oracle VirtualBox** is a hosted hypervisor for x86 and ARM virtualization developed by Oracle. It lets a single host OS run and manage multiple independent guest VMs.
- **Debian** is a free, open-source operating system powered by the Linux kernel — one of the oldest actively developed Linux distributions.
- **LVM (Logical Volume Manager)** provides a flexible way to allocate storage space on disks, offering advantages over traditional fixed partitioning.
- **AppArmor** is a Linux Mandatory Access Control (MAC) system that supplements the standard Discretionary Access Control (DAC) model, restricting what applications can do even if they're compromised.

## 1. Installation Process
1. Install Oracle VirtualBox (https://www.virtualbox.org/) and download the Debain ISO(https://www.debian.org/download).
2. Boot VirtualBox by typing `VirtualBox` or `virtualbox` in your terminal, depending on your host OS.
3. Check which Linux distro your host is running to determine which VirtualBox package to get:
   ```
   cat /etc/os-release
   ```
4. To install VirtualBox from the command line on a Debian/Ubuntu host:
   ```
   sudo apt-get update
   sudo apt-get install virtualbox-7.1
   ```
   > VirtualBox is the hypervisor — it runs on your host machine. Once installed, everything from partitioning through SSH, sudo hardening, and monitoring.sh happens inside the guest Debian VM, not on the host.

## 2. Hardware Setup
Inside VirtualBox, select "New", then fill in the following: Name, Folder, ISO Image, Type, Subtype, Version, Skip Unattended Installation.
It is important to note skip unattended installations.
Select yes if you want to set up the configuration manually, or no if you want a VirtualBox feature to automatically configure the OS install.

## Configuration
**Base memory and processors:**
- Base memory: 2048 MB
- Processors: 2

**Virtual hard disk:**
- Disk size: 20–30 GB
- Pre-allocate Full Size: No
- Use an Existing Virtual Hard Drive File: No
- Do Not Add a Virtual Hard Disk: No

Review the summary and select "Finish".

Then:
1. Open Settings and select Storage.
2. Select the empty optical drive, click the disk icon, and choose your Debian ISO to attach it.
3. Start the VM.

## 3. Installing Debian
Once booted from the ISO, select "Install".

**Locale configuration:**
- Language: English
- Country: your region Europe
- Locale: en_US.UTF-8
- Keymap: American English

**Network configuration:**
- Hostname: hostname
- Domain name: left it blank
- Root password: set and confirm.
- Full name for new user, username, and password: set and confirm.

## 4. Manual Partitioning with Encrypted LVM
**Some definitions:**
- **Primary partition**: the only kind an OS can boot from directly. A disk can have up to 4 primary partitions (or 3 primary + 1 extended).
- **Extended/logical partition**: works around the 4-primary-partition limit; a disk can have only one extended partition, which then holds logical partitions.

### Steps
1. Select your disk (e.g. SCSI3 (0,0,0) (sda)), confirm to create a new empty partition table.
2. On the resulting "FREE SPACE", create a new partition:
   - Size: 500 MB
   - Type: Primary
   - Location: Beginning
   - Mount point: /boot
   - Done setting up the partition.
3. On the remaining "FREE SPACE", create a second partition:
   - Size: `max` (all remaining space)
   - Type: **Logical**
   - Mount point: **Do not mount it**
   - Done setting up the partition.
4. Choose **"Configure encrypted volumes"** → **Yes** to write changes and set up encryption.
5. Select the logical partition (e.g. `/dev/sda5`) → **Done setting up the partition** → **Finish**.
6. Confirm erasing the partition (safe — it's empty) → **Yes**, then cancel the wipe since there's nothing to overwrite.
7. Set an **encryption passphrase** — remember this, you'll need it every boot.
8. Back at the partitioning overview, select **"Configure the Logical Volume Manager"** → confirm writing the partition change.

### Creating the volume group and logical volumes
1. **Create volume group**: name it (e.g. `LVMGroup`), and select `/dev/mapper/sda5_crypt` as its physical volume.
2. **Create logical volume** for each of the following (name + suggested size — adjust to your subject's requirements):

   | Logical Volume | Size |
   |---|---|
   | root | 10 GB |
   | swap | 2.3 GB |
   | home | 5 GB |
   | var | 3 GB |
   | srv | 3 GB |
   | tmp | 3 GB |
   | var-log | 4 GB |

3. Select **Finish**.

### Assigning filesystems and mount points
For each new logical volume, edit it:
- **Use as**: `Ext4 journaling file system` (the standard Linux filesystem) — except **swap**, which uses **swap area**.
- **Mount point**: matching path (`/`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log` — enter `/var/log` manually if not listed).
- **Done setting up the partition** for each.

Once all volumes are configured:
- Select **Finish partitioning and write changes to disk** → **Yes**.

---

## 5. Finishing the Installation
1. **Package manager configuration**:
   - Scan extra installation media: **No**
   - Country: your region
   - Debian archive mirror: `deb.debian.org`
   - HTTP proxy: leave blank
   - Participate in package usage survey: **No**
   - Software selection: leave default/blank (no desktop environment — keep it minimal for a server)
2. **GRUB bootloader**:
   - Install GRUB to your primary drive: **Yes**
   - Device: `/dev/sda`
3. Click **Continue** to finish and reboot.
4. On reboot, you'll be asked to unlock the encrypted disk (`sda5_crypt`) with your encryption passphrase, then log in with your user account.

To power off the VM cleanly: **Machine → ACPI Shutdown** in the VirtualBox menu (or, if that doesn't respond, close the window and choose **Power off the machine**).

---

## 6. Sudo, Users & Groups

Useful commands:
- `su -` — log in as root.
- `apt-get update` — refresh the local package index.
- `apt-get upgrade` — upgrade all installed packages.
- `lsblk` — list block devices (drives/partitions) in a tree view.

Since `sudo` isn't installed yet, use `apt-get` directly as root:
```
su -
apt-get update
apt-get upgrade
apt install sudo
sudo reboot
```

After reboot, verify:
```
su -
sudo -V
```

**Create a group and add your user to it:**
```
su -
sudo addgroup user42
getent group user42
sudo adduser <username> user42
sudo adduser <username> sudo
getent group sudo user42
```
- `getent group <name>` queries the system's Name Service Switch (NSS) database to show group membership.
- The output format is `group_name:password:GID:members`.

---

## 7. SSH Configuration
```
sudo apt update
sudo apt install openssh-server
sudo service ssh status
```
`sshd` is the **SSH daemon** — the background service that listens for and handles incoming SSH connections.

Install `vim` if needed:
```
sudo apt install vim
```

Edit `/etc/ssh/sshd_config` (server-side config):
```
sudo vim /etc/ssh/sshd_config
```
- Change `#Port 22` → `Port 4242`
- Change `#PermitRootLogin prohibit-password` → `PermitRootLogin no`

Edit `/etc/ssh/ssh_config` (client-side config):
```
sudo vim /etc/ssh/ssh_config
```
- Change `#Port 22` → `Port 4242`

**Why change the port?**
SSH listens on port 22 by default, which is well known and heavily scanned by bots. Since the firewall will only allow port 4242 through, `sshd` must actually listen on 4242 for connections to get through. This isn't true security on its own ("security through obscurity"), but combined with the firewall rule it cuts down on automated scanning noise.

Restart and verify:
```
sudo service ssh restart
sudo service ssh status
```

**Port forwarding (to reach the VM from your host):**
1. VM **Settings → Network → Advanced → Port Forwarding**.
2. Add a rule forwarding host port `4242` to guest port `4242` (IPs can be left blank).

**Connect via SSH:**
```
ssh <username>@localhost -p 4242
```
Accept the fingerprint prompt with `yes` on first connection.

> If you get a "Broken pipe" / timeout error, check the logs:
> ```
> sudo systemctl status ssh
> sudo journalctl -u ssh -n 50
> ```
> A `"timeout before authentication"` message usually just means you didn't complete the login prompt (host key confirmation + password) within the default `LoginGraceTime` window (commonly 120s). Just reconnect and complete the prompts promptly.

---

## 8. UFW Firewall
```
sudo apt install ufw
sudo ufw enable
sudo ufw allow 4242
sudo ufw status
```
UFW (Uncomplicated Firewall) is a user-friendly frontend for managing firewall rules. Allowing port 4242 lets SSH traffic through on the port you configured above.

---

## 9. Sudo Policies
Create a dedicated sudoers config file and log directory:
```
sudo touch /etc/sudoers.d/sudo_config
sudo mkdir /var/log/sudo
sudo vim /etc/sudoers.d/sudo_config
```

Add the following directives:
```
Defaults passwd_tries=3
Defaults badpass_message="Wrong password, please try again"
Defaults logfile="/var/log/sudo/sudo_config"
Defaults log_input, log_output
Defaults iolog_dir="/var/log/sudo"
Defaults requiretty
Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

| Directive | Meaning |
|---|---|
| `passwd_tries=3` | Max attempts to enter the sudo password |
| `badpass_message` | Custom message shown on failed password attempts |
| `logfile` | Where sudo logs are written |
| `log_input`, `log_output` | Log full input/output of sudo sessions |
| `iolog_dir` | Directory for I/O logs |
| `requiretty` | Requires a real TTY to run sudo |
| `secure_path` | Restricts the `PATH` sudo commands can use |

---

## 10. Password Policy
Edit `/etc/login.defs`:
```
sudo vim /etc/login.defs
```
Change:
- `PASS_MAX_DAYS 99999` → `PASS_MAX_DAYS 30`
- `PASS_MIN_DAYS 0` → `PASS_MIN_DAYS 2`

| Setting | Meaning |
|---|---|
| `PASS_MAX_DAYS` | Max days before a password expires |
| `PASS_MIN_DAYS` | Min days before a password can be changed again |
| `PASS_WARN_AGE` | Days before expiry that a warning is shown |

Install and configure password quality rules:
```
sudo apt install libpam-pwquality
sudo vim /etc/pam.d/common-password
```
On the `password requisite pam_pwquality.so retry=3` line, add:
```
minlen=10 ucredit=-1 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
```

| Option | Meaning |
|---|---|
| `minlen=10` | Minimum password length |
| `ucredit=-1` | Requires at least 1 uppercase letter |
| `dcredit=-1` | Requires at least 1 digit |
| `lcredit=-1` | Requires at least 1 lowercase letter |
| `maxrepeat=3` | No character repeated more than 3 times in a row |
| `reject_username` | Password can't contain the username |
| `difok=7` | Must differ from the previous password by at least 7 characters |
| `enforce_for_root` | Applies this policy to root too |

---

## 11. monitoring.sh Script
`monitoring.sh` is a shell script — a sequence of commands stored in a file that runs top-to-bottom when executed. It reports on:
- OS architecture and kernel version
- Physical & virtual CPU count
- RAM usage and percentage
- Disk usage and percentage
- CPU load percentage
- Last reboot date/time
- Whether LVM is active
- Active TCP connections
- Number of logged-in users
- IPv4 and MAC address
- Number of commands run via `sudo`

```bash
#!/bin/bash

# ARCHITECTURE
arch=$(uname -a)

# CPU PHYSICAL
cpuf=$(nproc)

# CPU VIRTUAL
cpuv=$(grep "processor" /proc/cpuinfo | wc -l)

# RAM
ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
ram_use=$(free --mega | awk '$1 == "Mem:" {print $3}')
ram_percent=$(free --mega | awk '$1 == "Mem:" {printf("%.2f"), $3/$2*100}')

# DISK
disk_total=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_t += $2} END {printf ("%.1fGb\n"), disk_t/1024}')
disk_use=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_u += $3} END {print disk_u}')
disk_percent=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_u += $3} {disk_t += $2} END {printf("%d"), disk_u/disk_t*100}')

# CPU LOAD
cpul=$(vmstat 1 2 | tail -1 | awk '{print $15}')
cpu_op=$(expr 100 - $cpul)
cpu_fin=$(printf "%.1f" $cpu_op)

# LAST BOOT
lb=$(who -b | awk '{print $3 " " $4}')

# LVM USE
lvmu=$(if [ $(lsblk | grep "lvm" | wc -l) -gt 0 ]; then echo yes; else echo no; fi)

# TCP CONNECTIONS
tcpc=$(ss -ta | grep ESTAB | wc -l)

# USER LOG
ulog=$(users | wc -w)

# NETWORK
ip=$(hostname -I)
mac=$(ip link | grep "link/ether" | awk '{print $2}')

# SUDO
cmnd=$(journalctl _COMM=sudo | grep COMMAND | wc -l)

wall "
    Architecture: $arch
    CPU physical: $cpuf
    vCPU: $cpuv
    Memory Usage: $ram_use/${ram_total}MB ($ram_percent%)
    Disk Usage: $disk_use/${disk_total} ($disk_percent%)
    CPU load: $cpu_fin%
    Last boot: $lb
    LVM use: $lvmu
    Connections TCP: $tcpc ESTABLISHED
    User log: $ulog
    Network: IP $ip ($mac)
    Sudo: $cmnd cmd"
```

### Notes on key commands used
- `uname -a` — prints kernel name, hostname, kernel release/version, and architecture.
- `lscpu` / `/proc/cpuinfo` — CPU details; `nproc` gives the number of processing units available.
- `free --mega` — memory usage in megabytes.
- `df -m` — disk usage per filesystem, in megabytes; filtered to real devices (`/dev/`) and excluding `/boot`.
- `vmstat 1 2` — sampled system stats; column 15 is idle CPU %, so `100 - idle` gives load.
- `who -b` — shows the time of the last system boot.
- `lsblk` — lists block devices; used here to detect LVM usage.
- `ss -ta` — socket statistics filtered to TCP, then filtered to `ESTAB` (established) connections.
- `hostname -I` / `ip link` — IPv4 address and MAC address.
- `journalctl _COMM=sudo` — journal entries logged by the `sudo` binary, used to count sudo invocations.

`wall` broadcasts a message to the terminal of every logged-in user — this is how `monitoring.sh` displays its report to all sessions.

Run the script directly by its name once it's executable and on your `PATH`, or with `./monitoring.sh` if it's not.

---

## 12. Cron
Cron runs scheduled jobs on a repeating time loop:
```
* * * * * <command to execute>
| | | | |
| | | | +--- day of week (0–6, Sunday=0, sometimes 7=Sunday too)
| | | +----- month (1–12)
| | +------- day of month (1–31)
| +--------- hour (0–23)
+----------- minute (0–59)
```

Edit root's crontab:
```
sudo crontab -u root -e
```

To run `monitoring.sh` every 10 minutes:
```
*/10 * * * * /path/to/monitoring.sh
```

---

## 13. signature.txt
For submission, generate a signature (checksum) of your VM's disk image:

1. Shut down the VM completely — the signature changes every time the VM is started or modified.
2. Navigate to the folder containing your VM files (`.vbox`, `.vbox-prev`, `.vdi`), e.g.:
   ```
   cd sgoinfre/Perso/<login>
   ```
3. Generate the checksum:
   ```
   shasum born2beroot.vdi
   ```
   `shasum` computes a SHA-1 checksum of a file, used here to verify the integrity/authenticity of your submitted VM disk.
4. Save the resulting hash into `signature.txt`.
