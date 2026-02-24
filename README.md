# 🛠 VM Snapshot Disk Recovery  
### Snapshot Analysis and Password Recovery in a Kali Linux Virtual Machine

**Author:** Marduk-James  
**Date:** 2026  
**Environment:** VirtualBox, Kali Linux (Live ISO)  
**Focus Areas:** Virtualization Security, Disk Forensics, Snapshot Chain Analysis  

---

## 🧠 Overview
In this write-up, I will demonstrate how I recovered files from an old [**Kali Linux**](https://www.kali.org/get-kali/#kali-platforms) virtual machine after forgetting my password.

It was one of the first machines I had built on an [**Oracle VM VirtualBox**](https://www.virtualbox.org/wiki/Downloads).

The disk was not encrypted, which made recovery possible.

**This walkthrough will cover:**  
- Identifying virtual disk files (.vdi)
- Understanding VirtualBox snapshot behavior
- Mounting a snapshot disk in a live environment
- Extracting files safely
- Resetting a Linux password via chroot
- Security lessons learned

## 🚨 The Problem
This Kali VM was one of the first virtual machines I had ever built. I had not used it in years and had forgotten the password to get into it. The VM booted just fine, but since I did not know the password, I could not login the traditional way.

I knew the disk was not encrypted (*I hadn't learned the importance yet*), which meant recovery would likely be possible.

This is also a **🚨security warning🚨**:
> A VM login password does **NOT** protect your data from someone with host access.

If an attacker gains access to your host system, they can mount your .vdi files and extract data exactly as shown here.

## 🔍 Step 1 — Locate All Virtual Disk Files
A **VDI file**, or Virtual Disk Image, is a file format used by Oracle VM VirtualBox to store a virtual hard drive. It contains everything needed for a virtual machine to operate, including the operating system, applications, and **user data**.

I had several .vdi files on my host machine, in a few different locations. I had to narrow down which one I was going to use.

In Windows Command Line I used:
```bash
dir C:\*.vdi /s /b
```
This command:
- **dir** - Lists files and directories
- **C:\\** - The root of the C drive
- **\*.vdi** - *Anything* ending with '*.vdi*'
- **/s** - Search recursively
- **/b** - Only print the full file path

Which produced a lot of results. Each snapshot creates a new differencing disk (.vdi), which stores changes made after the snapshot was taken.
```bash
C:\Users\username>dir C:\*.vdi /s /b
...
C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\kali-linux-2023.2-virtualbox-amd64.vdi
C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\Snapshots\{5bd66a56-0755-4ee0-9c79-e87596c393a8}.vdi
C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\Snapshots\{ab0e3cf1-4230-4104-94a8-dc9b09707217}.vdi
C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\Snapshots\{ea822708-51be-4802-99e9-ccb65d578729}.vdi
C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\Snapshots\{faf665ec-8f28-4ba7-9bb7-e5f0ca402553}.vdi
C:\Users\username\VirtualBox VMs\kali-linux-2025\kali-linux-2025.vdi
...
```
### 🧩 Understanding Snapshots

**VirtualBox snapshots work like this:**  
- When you first create a new VM, it uses a base disk: ***Base.vdi***.
- Once you take your first snapshot, the base disk becomes read-only.
- A new differencing disk is created: ***Snapshot1.vdi*** (stores changes made after the snapshot was taken).
- If you take another snapshot, another differencing disk is created: ***Snapshot2.vdi*** (stores changes made after Snapshot1).
- This continues, forming a chain of snapshot disks.
- The most recently created snapshot represents the current working state of the VM.

When the VM runs, VirtualBox combines the base disk and all snapshot disks in the chain to present a complete filesystem.

Mounting only the base disk would not include files created after the first snapshot, which is why identifying the most recent snapshot was critical for full data recovery.

My target machine was the ***kali-linux-2023.2-virtualbox-amd64***. To ensure I recovered all files, I identified and used the most recently modified snapshot disk.

I first changed to the */Snapshots/* directory of the target machine, then searched and sorted the results using:
```bash
dir *.vdi /od
```

This command:
- **dir \*.vdi** - Searching for *anything* that ends with '*.vdi*'
- **/o** - Sort
- **d** - Date

```bash
C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\Snapshots>dir *.vdi /od

 Directory of C:\Users\username\VirtualBox VMs\kali-linux-2023.2-virtualbox-amd64\Snapshots

08/04/2023  06:50 PM     2,964,324,352 {ea822708-51be-4802-99e9-ccb65d578729}.vdi
08/22/2023  01:02 PM    15,625,879,552 {ab0e3cf1-4230-4104-94a8-dc9b09707217}.vdi
03/26/2024  04:09 PM    69,664,243,712 {faf665ec-8f28-4ba7-9bb7-e5f0ca402553}.vdi
04/20/2024  02:14 PM    77,189,873,664 {5bd66a56-0755-4ee0-9c79-e87596c393a8}.vdi
               4 File(s) 165,444,321,280 bytes
               0 Dir(s)  300,765,663,232 bytes free
```

The snapshot with the most recent "Date Modified" timestamp is typically the active differencing disk representing the current state of the VM.

## 🛠 Step 2 — Create a Recovery VM

Now that I have identified the correct .vdi file to use, I need to create another basic Linux machine to mount it to. Fittingly, I called this one **Recovery**.

Instead of creating a standard working VM, I created a temporary recovery environment designed specifically for disk analysis. A **recovery workstation**.

The goal was not to install an operating system, but to:
- Boot into a live environment
- Attach the old virtual disk
- Mount it without modifying it
- Extract data safely

![image of the VirtualBox dashboard show the target machine and the Recovery machine](img/01.jpg)

Since the target machine was running Kali Linux (Debian-based), I wanted to match the operating system type. This is not mandatory, but it does help reduce compatibility friction.

Instead of installing a new OS, I attached a [**Kali Linux Live ISO**](https://www.kali.org/get-kali/#kali-live) as the optical drive.

Why use a live environment?
- Runs entirely in memory
- Does not modify attached disks automatically
- Allows safe forensic-style mounting

When building a recovery machine the only real difference will be using the Kali Linux Live ISO (not installer). However, after selecting the live ISO, I noticed the '*Unattended installation*' box automatically checks. That box needs to be **unchecked**.

After creating the Recovery VM, I attached the old .vdi disk under: **Settings** **>** **Storage** **>** **Controller:SATA** **>** **Add attachment** **>** **Hard disk**.

![Settings > Storage view showing where 'Add attachment' button is](img/06.png)

Attaching the disk as a SATA device ensures it is detected as a standard block device inside Linux, simplifying identification and mounting.

In the file browser, I navigated through the directory tree to locate the target machine's folder and selected the last .vdi after verifying it against the most recent 'Date Modified' timestamp (as identified earlier).

![placeholder](img/07.png)

I can now see the target machines old .vdi file attached under '**Controller: SATA**'. Now it's time to boot the machine.

## 💾 Booting Up

After powering on the Recovery VM, I selected '*Live system (amd64)*' from the choices on the Kali boot menu.

![Kali boot menu](img/10.png)

This loads Kali entirely into memory without touching the attached disks. The mounted disk should be treated as external storage.

Once the live environment boots, I opened a terminal and ran:  
```bash
sudo fdisk -l
```

This lists all detected block devices.

Recovery responded with:
```bash
Disk /dev/sdb: 80.09 GiB
...
Device     Boot Start       End   Sectors  Size Id Type
/dev/sdb1  *     2048 167968749 167966702 80.1G 83 Linux
```
Showing that */dev/sdb1* was identified as the Linux root partition of the attached snapshot disk.

## 📁 Mounting the Filesystem (Read-Only)

I mounted the filesystem of the old .vdi as read-only to prevent accidental modification. Not strictly necessary on a personal machine, but a valuable habit for forensic-style workflows.
```bash
sudo mkdir /mnt/oldkali
sudo mount -o ro /dev/sdb1 /mnt/oldkali
```

Now that I have the filesystem properly mounted, before entering the old environment, I must provide access to:
- **/dev** - device files
- **/proc** - process/kernel info
- **/sys** - hardware/kernel interfaces
```bash
sudo mount --bind /dev /mnt/oldkali/dev
sudo mount --bind /proc /mnt/oldkali/proc
sudo mount --bind /sys /mnt/oldkali/sys
```

I needed to reset the login password for that machine, and without access to these, *passwd* may fail inside the chroot.

## 🔐 Enter the Old System (chroot)

Once proper access was provided, I entered the old filesystem using **chroot**.
```bash
sudo chroot /mnt/oldkali
```

The shell prompt changed to root (#), indicating I was now operating inside the mounted system.

Before resetting the password, I wanted to verify I had mounted the correct snapshot by checking for expected files:
```bash
ls /home/kali/

Desktop
Documents
Downloads
GitHub
...
nmap_initial_subdomains.txt
...
```

## 🔑 Reset the Password

From here, I could copy any file over to a share folder, if I needed to. However, in this case, I just want to change my login password so I can use the machine in the future.

```bash
passwd kali
```

Enter and confirm the new password (jotted down for safe keeping).

Since I was root inside chroot, no old password was required. That is why this method works.

## 🚪 Exit & Reboot

After resetting the password:

```bash
exit
```

Then powered off Recovery.

Detached the snapshot disk from Recovery. I ensured the original VM remained powered off during this entire process to prevent snapshot chain corruption.

Booted the old Kali machine normally.

**The new password worked!**

## 🧭 Lessons Learned

### For Users & VM Administrators
- **VM login passwords provide access control, not data protection** - As demonstrated, credentials can be bypassed by anyone with host-level access. Treat VM passwords as user separation mechanisms, not as a security boundary.
- **Snapshot chains are both feature and liability** - Snapshot chains enable rollback and experimentation, but they also increase recovery complexity and expand the attack surface. Maintain awareness of your snapshot structure.
- **Documentation reduces operational risk** - A simple text file noting passwords, purposes, and snapshot dates would have saved hours of recovery work.

### For Security Professionals
- **Full disk encryption is mandatory for sensitive workloads** - Without LUKS (or equivalent), disk images remain fully readable if the host is compromised. Encryption protects data at rest. Even when credentials fail.
- **Live environments are dual-use tools** - The same techniques used here for recovery are routinely used in forensic acquisition and incident response. Understanding disk mounting, chroot, and read-only workflows is foundational.
- **Historical data persists in snapshot chains** - Host access grants visibility not only into the current VM state, but potentially into previous states stored in differencing disks. Snapshot hygiene matters.

## 🧾 Final Thoughts

This recovery worked because the disk was not encrypted and because I had full access to the host system. In a professional environment, those same conditions would represent a serious security failure.

What began as a forgotten password exercise became a reminder of something more important:

Security is not about whether you can get back into your own system.
It’s about ensuring no one else can.

Virtualization makes experimentation easy. It also makes data portable, extractable, and historically persistent through snapshots. Without encryption and proper operational discipline, convenience quickly becomes exposure.

Sometimes the most valuable lab isn’t the one you build intentionally. It’s the one you forget about and are forced to understand deeply later.
