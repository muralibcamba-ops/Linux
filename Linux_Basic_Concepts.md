## How to use this guide

-   **Highlighted headings** are the interview questions. Under each one: a short **"Say this"** opening answer, then supporting points and commands.

-   Commands are RHEL 8 first. RHEL 6/7 differences are mentioned only where an interviewer is likely to probe them.

-   For 10+ years, always finish an answer with **what you verified**, **the risk you considered** and **how you would prevent it**.

## Answer pattern for scenario questions

-   **1. Clarify and scope** – what is affected, since when, what changed, how many servers?

-   **2. Check the basics** – logs, resources, recent changes.

-   **3. Fix with the least risk** – snapshot/backup first, change window, rollback plan.

-   **4. Validate** – commands that prove the fix.

-   **5. Prevent** – monitoring, documentation, automation.

## Contents

[How to use this guide 1](#how-to-use-this-guide)

[Answer pattern for scenario questions 1](#answer-pattern-for-scenario-questions)

[Contents 1](#contents)

[Part 1: Boot Process, GRUB2 and System Recovery 2](#part-1-boot-process-grub2-and-system-recovery)

[1.1 Boot process (RHEL 7/8) 3](#part-1-boot-process-grub2-and-system-recovery)

[1.2 GRUB2 recovery 3](#grub2-recovery)

[1.3 Emergency, rescue and single-user modes 4](#_Toc249437821)

[Part 2: Storage, LVM, Filesystems and Swap 6](#part-2-storage-lvm-filesystems-and-swap)

[2.1 LVM fundamentals 6](#part-2-storage-lvm-filesystems-and-swap)

[2.2 LUNs, multipath and SAN 8](#luns-multipath-and-san)

[2.3 Swap, /boot and inodes 9](#swap-boot-and-inodes)

[Part 3: Networking 10](#part-3-networking)

[3.1 Configuration on RHEL 8 10](#part-3-networking)

[3.2 NIC bonding and teaming 11](#q32.-how-do-you-find-the-uuid-of-a-nic-connection)

[3.3 DNS, firewall and troubleshooting 11](#dns-firewall-and-troubleshooting)

[Part 4: Users, Permissions and Security 12](#part-4-users-permissions-and-security)

[4.1 Users, sudo and permissions 12](#part-4-users-permissions-and-security)

[4.2 SELinux, limits and hardening 14](#selinux-limits-and-hardening)

[Part 5: SSH 15](#part-5-ssh)

[Part 6: NFS, Autofs and Samba 17](#part-6-nfs-autofs-and-samba)

[Part 7: Package Management, Patching and Upgrades 19](#q63.-basic-samba-setup)

[7.1 RPM, YUM and DNF 19](#part-7-package-management-patching-and-upgrades)

[7.2 Patching 20](#patching)

[7.3 OS upgrades and installation 21](#os-upgrades-and-installation)

[Part 8: Services, Cron, Time Sync and Logs 21](#part-8-services-cron-time-sync-and-logs)

[Part 9: Performance Troubleshooting and Process Management 23](#part-9-performance-troubleshooting-and-process-management)

[Part 10: Linux Concepts, RHEL Version Differences and Misc Topics 25](#part-10-linux-concepts-rhel-version-differences-and-misc-topics)

[Part 11 (Added): RAID – Concepts, Software RAID and Real-Time Scenarios 27](#part-11-added-raid-concepts-software-raid-and-real-time-scenarios)

[11.1 RAID basics 27](#part-11-added-raid-concepts-software-raid-and-real-time-scenarios)

[11.2 Replacing a failed hard drive on physical Dell / HPE servers 29](#replacing-a-failed-hard-drive-on-physical-dell-hpe-servers)

[11.3 Real-time RAID and disk interview scenarios 31](#real-time-raid-and-disk-interview-scenarios)

[Part 12 (Added): Red Hat Satellite – Interview Questions and Answers 32](#part-12-added-red-hat-satellite-interview-questions-and-answers)

[Part 13: Rapid-Fire Questions (one-line answers) 36](#part-13-rapid-fire-questions-one-line-answers)

[Final Revision Checklist 37](#part-14-added-senior-level-real-time-scenarios-for-10-years-experience)

[• Boot/recovery: GRUB2 files, rescue vs emergency, rd.break root reset, dracut, kernel panic steps. 37](#_Toc249437849)

[• Storage: LVM create/extend/restore, XFS cannot shrink, pvmove, multipath, RAID levels, mdadm and Dell/HPE disk replacement. 37](#_Toc249437850)

[• Network: nmcli, bonding modes (1 and 4), firewalld, tcpdump/mtr. 38](#_Toc249437851)

[• Security: SELinux (never disable), sudo, ACLs, SSH hardening, limits/sysctl. 38](#_Toc249437852)

[• Operations: patching procedure with pre/post checks, Leapp upgrade, systemd, chrony, cron, logs. 38](#_Toc249437853)

[• Performance: USE method, vmstat/iostat/sar, D and Z states. 38](#_Toc249437854)

[• Satellite: Library → LCE, content view publish/promote, activation key, errata, Capsule, REX. 38](#_Toc249437855)

[• Always: snapshot/backup first, change record, validate, document, and mention prevention. 38](#_Toc249437856)

> **Command formatting:** Terminal commands appear in copy-pasteable `bash` blocks. Replace sample device names, paths, hostnames, and IDs before running. Commands that change storage, boot, security, or networking require appropriate validation and a rollback plan.

> **Command safety review (RHEL 6/7/8, BIOS/UEFI, XFS/ext4, LVM/non-LVM, SAN/VM/cloud):** Commands have been reviewed statically for dangerous operations, mismatched platforms and obvious syntax issues. They have **not** been executed against live systems. `#`-commented commands are intentionally disabled until device identity, backups, downtime, release compatibility and rollback are confirmed. Some legacy illustrative examples remain and are **not production runbooks**. Always read the entire variant before copying any block.

# Part 1: Boot Process, GRUB2 and System Recovery

## 1.1 Boot process (RHEL 7/8)
## Link for Booting Process https://www.thegeekstuff.com/2011/02/linux-boot-process/
### Complete boot sequence: BIOS/MBR and UEFI/GPT

**Legacy BIOS boot:** Power on → POST → BIOS selects boot disk → reads and executes **MBR boot code** (first sector, LBA 0) → GRUB2 core image → GRUB2 menu → kernel and initramfs → root filesystem discovery → `switch_root` → `systemd` (PID 1) → services and login.

**MBR (Master Boot Record):** The traditional 512-byte sector has 446 bytes for initial boot code, a 64-byte partition table (four 16-byte entries), and the `0x55AA` boot signature (2 bytes). GRUB2 cannot fit entirely inside the MBR; additional bootloader code is loaded from elsewhere on disk. Traditional MBR partitioning normally has a ~2 TiB limit with 512-byte sectors and four primary entries (or an extended partition).

**UEFI boot:** Firmware → NVRAM boot entry → EFI executable on the FAT32 **EFI System Partition (ESP)** (often `shimx64.efi` then `grubx64.efi` with Secure Boot) → GRUB2/BLS entry → kernel/initramfs → `systemd`. GPT has a **protective MBR**, but UEFI does not execute legacy MBR boot code. BIOS can boot GPT when a BIOS Boot Partition is available.

**Important files:** `/boot/grub2/grub.cfg`, `/boot/loader/entries/*.conf` (RHEL 8 BLS), `/boot/vmlinuz-*`, `/boot/initramfs-*.img`, `/etc/default/grub`, `/etc/fstab`. On some UEFI RHEL 8 systems, the ESP `EFI/redhat/grub.cfg` is a forwarding stub; do not overwrite it blindly.

```bash
# Firmware mode
if [ -d /sys/firmware/efi ]; then echo UEFI; else echo BIOS; fi
# Partitioning and boot mounts
lsblk -o NAME,SIZE,PTTYPE,FSTYPE,MOUNTPOINTS
parted -l
findmnt /boot
findmnt /boot/efi
# UEFI only
efibootmgr -v
# Kernel and boot entries
uname -r
grubby --info=ALL
systemd-analyze critical-chain
```

**Key distinction:** BIOS/UEFI describe firmware boot modes; MBR/GPT describe partition-table layouts. Corrupt GRUB boot code and a corrupt partition table require different recovery approaches. Never overwrite a disk sector without verified backups and device identity.


### **Q1. Explain the Linux boot process and the important files in each stage.**

**Choose the boot mode first. These are independent boot paths.**

#### Variant A: RHEL 8 on legacy BIOS with an MBR-partitioned disk
1. BIOS runs POST, selects a boot disk, and reads LBA 0.
2. The 512-byte MBR contains initial boot code (446 bytes), four partition entries (64 bytes), and the 0x55AA signature (2 bytes).
3. MBR boot code loads GRUB2 core image; GRUB2 reads its configuration and displays the kernel menu.
4. GRUB2 loads the kernel and initramfs. Initramfs activates required storage, finds root, and switches to the real root.
5. `systemd` starts as PID 1 and reaches the configured target.

```bash
# Run after successful boot
if [ -d /sys/firmware/efi ]; then echo 'Not BIOS mode'; else echo 'BIOS mode'; fi
lsblk -o NAME,PTTYPE,FSTYPE,MOUNTPOINTS
grubby --info=ALL
systemctl get-default
journalctl -b -p err --no-pager
```

#### Variant B: RHEL 8 on legacy BIOS with GPT
1. BIOS still executes initial boot code from the protective MBR sector.
2. GRUB2 core image resides in a dedicated **BIOS Boot Partition** (usually 1 MiB, GPT type `bios_grub`).
3. GRUB2 loads the kernel/initramfs; root discovery and systemd startup follow.

```bash
parted -l  # Look for a partition with the bios_grub flag
lsblk -o NAME,PTTYPE,PARTTYPE,FSTYPE,MOUNTPOINTS
```

#### Variant C: RHEL 8 on UEFI with GPT (Secure Boot may be enabled)
1. UEFI firmware initializes hardware and consults its NVRAM boot entries.
2. Firmware loads the EFI executable from the FAT32 EFI System Partition (ESP), commonly signed shim followed by GRUB2.
3. GRUB2 reads the relevant configuration/BLS entry, loads the kernel and initramfs.
4. Initramfs finds root; systemd starts services. **UEFI does not execute legacy MBR boot code.**

```bash
test -d /sys/firmware/efi && echo 'UEFI mode'
efibootmgr -v
findmnt /boot/efi
ls /boot/loader/entries/
mokutil --sb-state
grubby --info=ALL
```

**RHEL 6 difference:** Legacy GRUB and SysV init (`/boot/grub/grub.conf`, `/etc/inittab`); RHEL 7/8 generally use GRUB2 and systemd. Do not apply RHEL 8 bootloader repair commands to RHEL 6.

### Boot failure symptoms by stage

| Symptom | Investigate first |
|---|---|
| `No bootable device` | Firmware boot order, disk visibility, MBR boot code or UEFI ESP/NVRAM |
| `grub>` / `grub rescue>` | GRUB modules, root/prefix and `/boot` |
| `dracut-initqueue timeout` | Root UUID, initramfs drivers, LVM and multipath |
| Kernel panic mounting root | Kernel/initramfs, root device, storage driver |
| Emergency mode after systemd starts | `/etc/fstab`, failed mounts, filesystem health |

**Secure Boot:** Signed bootloader, kernel and module verification can block startup even when partitions are healthy. Check firmware settings and `mokutil --sb-state` before changing security controls.

## 1.2 GRUB2 recovery

### **Q2. grub.cfg is deleted or corrupted and the server drops to a "grub>" prompt. How do you recover?**

**First identify the firmware mode. Do not run BIOS and UEFI recovery commands in the same procedure.** Back up relevant boot files before changes.

#### Variant A: BIOS + MBR bootloader recovery (RHEL 8)
1. Boot the matching RHEL rescue ISO in **BIOS mode** and choose Troubleshooting → Rescue a Red Hat Enterprise Linux system.
2. Mount the installed system and chroot as instructed by rescue media. Confirm the boot disk using `lsblk`.
3. Reinstall BIOS GRUB to the **disk**, not a partition; rebuild the BIOS GRUB config.

```bash
chroot /mnt/sysroot  # RHEL 8 rescue default; verify actual mount path
lsblk -o NAME,SIZE,PTTYPE,MOUNTPOINTS
grub2-install /dev/sda  # EXAMPLE: verify actual BIOS boot disk first
grub2-mkconfig -o /boot/grub2/grub.cfg
grubby --info=ALL
exit
```

**Validate:** firmware boot order, successful reboot, active kernel. **Risk:** `grub2-install` to the wrong disk can make another OS unbootable.

#### Variant B: BIOS + GPT recovery (RHEL 8)
1. Boot rescue media in BIOS mode; confirm the GPT disk has a BIOS Boot Partition (`bios_grub`).
2. Chroot and reinstall GRUB to the disk; rebuild the config.

```bash
parted -l  # Verify bios_grub partition exists
chroot /mnt/sysroot  # RHEL 8 rescue default; verify actual mount path
grub2-install /dev/sda  # EXAMPLE disk; confirm identity
grub2-mkconfig -o /boot/grub2/grub.cfg
exit
```

#### Variant C: UEFI + GPT recovery (RHEL 8)
1. Boot rescue ISO in **UEFI mode**. Confirm the ESP is mounted at `/boot/efi` and contains the expected EFI files.
2. Check the UEFI NVRAM entry, ESP and installed shim/GRUB EFI packages. Reinstall packages when required. **Do not use BIOS `grub2-install` on UEFI.**
3. On RHEL 8 systems with a forwarding stub on the ESP, regenerate `/boot/grub2/grub.cfg` rather than overwriting the stub. Verify the installed minor version's supported path before proceeding.

```bash
chroot /mnt/sysroot  # RHEL 8 rescue default; verify actual mount path
findmnt /boot/efi
ls -l /boot/efi/EFI/redhat/
rpm -q shim-x64 grub2-efi-x64
dnf reinstall shim-x64 grub2-efi-x64
grub2-mkconfig -o /boot/grub2/grub.cfg
efibootmgr -v
exit
```

**Validate:** NVRAM boot entry points to the correct EFI loader, Secure Boot status is compatible, and the server boots. If the ESP or boot entry is missing, restore it using the vendor-supported procedure for the exact RHEL minor version.

# BIOS system only:  
```bash
grub2-install /dev/sda  
grub2-mkconfig -o /boot/grub2/grub.cfg  
```
# UEFI system (do NOT run grub2-install; reinstall packages instead):  
```bash
dnf reinstall grub2-efi-x64 shim-x64  
grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg  
exit ; exit # reboot
```

**Validate:** ls -l /boot/grub2/grub.cfg (or the EFI path) exists, server boots, grubby --info=ALL lists kernels.

**Correction to common notes:** on UEFI systems grub2-install is not the recommended method; the config path is under /boot/efi/EFI/redhat/. If you are at the grub prompt you can also boot manually: set root=(hd0,msdos1), linux /vmlinuz-... root=/dev/mapper/rhel-root, initrd /initramfs-....img, boot.

### **Q3. How do you set a password on the GRUB bootloader?**

**Say this:** "Use grub2-setpassword, which writes a hashed password to /boot/grub2/user.cfg; editing boot entries then requires the GRUB superuser password."

<span id="_Toc249437821" class="anchor"></span>grub2-setpassword  
```bash
grub2-mkconfig -o /boot/grub2/grub.cfg # BIOS  
```
# UEFI: use /boot/efi/EFI/redhat/grub.cfg

## 1.3 Emergency, rescue and single-user modes

### **Q4. Difference between emergency mode and rescue mode?**

-   **Rescue mode** (systemctl rescue / rescue.target) – basic system, local filesystems mounted read-write, basic services started, root password required. Like single-user mode.

-   **Emergency mode** (systemctl emergency / emergency.target) – minimal environment, only root filesystem mounted **read-only**, almost no services. Used when even rescue fails (bad fstab, corrupt filesystem).

-   From emergency mode remount read-write with mount -o remount,rw /.

-   You can move to rescue mode from emergency with systemctl rescue.

-   Networking is not configured in either mode by default.

-   Note: this is different from booting from ISO in "rescue" (installer) mode, which mounts your system under /mnt/sysimage.

### **Q5. Server drops into emergency mode after reboot. How do you troubleshoot?**

#### Variant A: `/etc/fstab` references a missing non-LVM filesystem
1. Read the failing mount unit and compare UUIDs with the block devices.
2. Correct the UUID/path or temporarily comment out the noncritical entry. Avoid editing the root mount without a rescue plan.

```bash
journalctl -xb --no-pager
systemctl --failed
lsblk -f
blkid
cat /etc/fstab
mount -o remount,rw /
vi /etc/fstab
mount -a
systemctl daemon-reload
systemctl default
```

#### Variant B: `/etc/fstab` references an LVM logical volume
1. Confirm the underlying PVs and multipath devices are visible.
2. Activate the VG/LV; only then test the filesystem mount. Do not recreate PV metadata unless following a verified recovery plan.

```bash
lsblk -f
pvs -a
vgs
lvs -a -o+devices
vgchange -ay
findmnt -a
journalctl -xb --no-pager
```

#### Variant C: XFS corruption on a data filesystem
1. Stop writers and unmount the affected XFS filesystem. Fix storage I/O failures first.
2. Run a **no-modify** check; use repair only with a verified backup and unmounted filesystem.

```bash
findmnt -no SOURCE,FSTYPE /data
umount /data
xfs_repair -n /dev/mapper/datavg-datalv  # EXAMPLE device
# After backup and approval, only if repair is required:
xfs_repair /dev/mapper/datavg-datalv
mount /data
```

#### Variant D: ext4 corruption on a data filesystem
1. Stop writers and unmount the ext4 filesystem.
2. Run `e2fsck` in read-only/no-change mode first; perform repairs with backup and approval.

```bash
findmnt -no SOURCE,FSTYPE /data
umount /data
e2fsck -fn /dev/sdb1  # EXAMPLE ext4 partition
# After backup and approval:
e2fsck -f /dev/sdb1
mount /data
```

**Root filesystem exception:** use rescue media so root is not actively mounted for repair. Never run XFS/ext4 repair against a mounted, writable filesystem.

### **Q6. Root password is lost. How do you reset it on RHEL 8?**

**Say this:** "Interrupt GRUB, add rd.break to the kernel line, remount /sysroot read-write, chroot, set the password and relabel SELinux."

-   Reboot, press e at the GRUB menu, go to the line starting with linux (RHEL 6/7 used linux16), append rd.break at the end, press Ctrl+x.

```bash
mount -o remount,rw /sysroot  
chroot /sysroot  
passwd root  
touch /.autorelabel # mandatory when SELinux is enforcing  
exit ; exit # system relabels and reboots
```

-   Alternative: init=/bin/bash also works, but SELinux context is not handled and you must use exec /sbin/init to continue (reboot commands do not work in that shell).

-   Security point: with physical/console access root reset is always possible, so protect GRUB with a password and console access with iDRAC/iLO controls. On cloud VMs use the provider rescue method.

### **Q7. Kernel panic after patching or reboot. How do you recover (RHEL 8)?**

#### Variant A: BIOS boot, older kernel works
1. Select the previous working kernel from GRUB.
2. Inspect `/boot` space and kernel package integrity. Rebuild the failed kernel's initramfs only after identifying its version.

```bash
uname -r
df -h /boot
grubby --info=ALL
rpm -q kernel-core
# Example: replace VERSION with the installed target kernel version
dracut -f --kver VERSION
grubby --default-kernel
```

#### Variant B: UEFI boot, older kernel works
1. Select the previous kernel. Check Secure Boot status and the signed kernel/module chain.
2. Inspect BLS entries and initramfs; do not use BIOS `grub2-install`.

```bash
test -d /sys/firmware/efi && echo UEFI
mokutil --sb-state
efibootmgr -v
ls /boot/loader/entries/
grubby --info=ALL
df -h /boot
```

#### Variant C: No kernel boots, root LV on LVM
1. Boot matching rescue media, confirm PV/VG/LV visibility and storage paths.
2. Chroot only after the correct root is mounted; rebuild initramfs for an installed kernel.

```bash
lsblk -f
pvs
vgs
lvs
vgchange -ay
# In the installed-system chroot, after confirming the target kernel:
dracut -f --kver VERSION
```

#### Variant D: No kernel boots, root is a non-LVM partition
1. Boot rescue media, confirm the root partition UUID and filesystem type.
2. Check the kernel's `root=` argument and storage drivers; rebuild initramfs in the installed-system chroot.

```bash
lsblk -f
blkid
grubby --info=ALL
# In the installed-system chroot:
dracut -f --kver VERSION
```

**Rollback:** A tested VM snapshot can restore a virtual server rapidly; a physical server needs tested image/backup recovery. Preserve crash evidence (`/var/crash`, console output) before destructive changes.

### **Q8. MBR is corrupted (BIOS server shows "Operating system not found"). How do you fix it?**

-   Boot rescue ISO, mount the system, chroot /mnt/sysroot  # RHEL 8 rescue default; verify actual mount path, run grub2-install /dev/sda then grub2-mkconfig -o /boot/grub2/grub.cfg.

-   Prevention – back up the MBR: dd if=/dev/sda of=/root/mbr.bak bs=512 count=1; restore only the boot code with # BIOS ONLY, destructive boot-code restore: dd if=/root/mbr.bak of=/dev/sda bs=446 count=1 (keeps the partition table intact).

-   GPT disks: gdisk stores a backup table; use sgdisk -b /root/gpt.bak /dev/sda.

### **Q9. initramfs file is missing or wrong. What do you do?**

# rescue mode + chroot, then:  
ls -l /boot/initramfs-\*  
```bash
dracut -f /boot/initramfs-$(uname -r).img $(uname -r) # in chroot use the target kernel version  
lsinitrd /boot/initramfs-<ver>.img | less # verify contents  
grub2-mkconfig -o /boot/grub2/grub.cfg
```

### **Q10. Difference between initrd and initramfs? What is dracut?**

-   **initrd** – older compressed filesystem image (ext2) loaded as a RAM disk. **initramfs** – cpio archive extracted into tmpfs; more flexible, used since kernel 2.6.

-   Both provide early-boot drivers/tools to find and mount the real root.

-   **dracut** generates initramfs on RHEL 6+ (dracut -f, dracut --add-drivers).

### **Q11. How do you skip a service during boot, or set a one-time target?**

-   At GRUB press e, append systemd.unit=rescue.target or systemd.mask=\<service>.service to the linux line.

-   Permanently: systemctl disable \<svc> or systemctl mask \<svc>.

-   Remove rhgb quiet from the kernel line to see boot messages (quiet suppresses kernel messages; rhgb is the graphical boot).

### **Q12. inittab missing (RHEL 6 legacy)?**

RHEL 6 only: find the package with rpm -qf /etc/inittab (initscripts), mount the install media in rescue mode, and rpm -ivh --replacepkgs initscripts-\*.rpm or extract the file. RHEL 7/8 do not use inittab; the default is default.target.

# Part 2: Storage, LVM, Filesystems and Swap

### Important storage distinctions

- A partition, LVM physical volume, logical volume and filesystem are different layers. Confirm which one is being resized.
- SAN multipath devices should be managed via stable `/dev/mapper` WWIDs, not individual `/dev/sdX` paths.
- LVM metadata archives are not backups of application data.
- XFS can grow online but cannot shrink. Verify filesystem type before any resize.

```bash
lsblk -f
blkid
pvs -o+pv_uuid
vgs -o+vg_free
lvs -a -o+devices
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

## 2.1 LVM fundamentals

### **Q13. Explain LVM and how to create a logical volume on RHEL 8.**

**Say this:** "LVM abstracts disks into Physical Volumes (PV), grouped into a Volume Group (VG), from which Logical Volumes (LV) are carved out. It lets me resize online, snapshot and migrate data without downtime."

```bash
pvcreate /dev/sdb  
vgcreate datavg /dev/sdb  
lvcreate -n datalv -L 10G datavg  
mkfs.xfs /dev/datavg/datalv  
mkdir /data  
echo "/dev/mapper/datavg-datalv /data xfs defaults 0 0" >> /etc/fstab  
mount -a ; df -hT /data  
pvs ; vgs ; lvs ; lsblk
```

-   Use UUID or /dev/mapper names in fstab; add nofail for non-critical data.

-   Disks larger than 2 TB need **GPT**: parted /dev/sdb mklabel gpt; an LVM LV itself can be larger than 2 TB, the limit is only on MBR partition tables.

### **Q14. How do you extend a filesystem online?**

#### Variant A: XFS on LVM, VG already has free extents
```bash
findmnt -no SOURCE,FSTYPE /data
vgs
lvs
lvextend -L +5G /dev/datavg/datalv
xfs_growfs /data
df -hT /data
```

#### Variant B: ext4 on LVM, VG already has free extents
```bash
findmnt -no SOURCE,FSTYPE /data
vgs
lvs
lvextend -L +5G /dev/datavg/datalv
resize2fs /dev/datavg/datalv
df -hT /data
```

#### Variant C: XFS on a non-LVM partition after the virtual disk is expanded
1. Confirm backup and the disk's new size. Grow the **correct partition** first (example: partition 1 of `/dev/sdb`).
2. Grow the mounted XFS filesystem.

```bash
lsblk -f
sudo growpart /dev/sdb 1
sudo xfs_growfs /data
df -hT /data
```

#### Variant D: ext4 on a non-LVM partition after the virtual disk is expanded
1. Confirm the partition and backup, then grow the partition.
2. Grow ext4 on the partition device.

```bash
lsblk -f
sudo growpart /dev/sdb 1
sudo resize2fs /dev/sdb1
df -hT /data
```

**Physical SAN LUN:** rescan the LUN/path first, then follow the applicable LVM or non-LVM procedure above. **Never** run both XFS and ext4 resize tools on the same filesystem. Partition changes can require a reboot if the kernel cannot reread the table.

# New disk added:  
```bash
pvcreate /dev/sdc ; vgextend datavg /dev/sdc  
lvextend -r -L +5G /dev/datavg/datalv # -r resizes filesystem too  
lvextend -r -l +100%FREE /dev/datavg/datalv  
```
# or manually:  
```bash
xfs_growfs /data # XFS (mount point)  
resize2fs /dev/datavg/datalv # ext4
```

-   VM disk grown at vCenter: echo 1 > /sys/class/block/sdb/device/rescan, then pvresize /dev/sdb and extend LV.

-   Root disk partition grown: growpart /dev/sda 2 (cloud-utils-growpart), pvresize /dev/sda2, lvextend -r.

### **Q15. Can you shrink a filesystem? What about XFS?**

#### Variant A: ext4 on LVM (offline shrink)
1. Confirm a verified backup and stop application writes. Unmount ext4.
2. Run a filesystem check, then use `lvreduce -r` to shrink filesystem and LV together. Ensure the new size exceeds actual data usage.

```bash
findmnt -no SOURCE,FSTYPE /data
umount /data
e2fsck -f /dev/datavg/datalv
lvreduce -r -L 5G /dev/datavg/datalv
mount /data
df -hT /data
```

#### Variant B: XFS on LVM (cannot shrink)
1. Back up the data with ACLs/xattrs and application consistency.
2. Create a **new smaller LV**, format it XFS, restore data, update mount references and cut over in a maintenance window. Remove the old LV only after validation.

```bash
findmnt -no SOURCE,FSTYPE /data
xfs_info /data
# No xfs_shrink command exists. Plan new LV + backup/restore.
```

#### Variant C: ext4 on a non-LVM partition (offline shrink)
1. Back up, unmount and check ext4.
2. Shrink the ext4 filesystem **before** shrinking the partition end. Use a partition editor with the exact new end sector; verify the partition start does not change.

```bash
umount /data
e2fsck -f /dev/sdb1
resize2fs /dev/sdb1 20G
# Resize the partition boundary separately using a reviewed partition plan.
e2fsck -fn /dev/sdb1
```

#### Variant D: XFS on a non-LVM partition (cannot shrink)
Back up and restore into a newly created smaller partition/filesystem. XFS cannot be shrunk in place regardless of whether LVM is used.

# ext4 only:  
```bash
umount /data  
e2fsck -f /dev/datavg/datalv  
lvreduce -r -L 5G /dev/datavg/datalv # -r shrinks FS first  
mount /data  
```
# XFS: xfsdump/xfsrestore or tar/rsync to a new smaller LV

Always take a backup/snapshot first. Root (/) on XFS cannot be shrunk without rebuilding.

### **Q16. XFS vs ext4 – which is the default in RHEL 8 and why?**

#### Variant A: XFS
- Default filesystem for many RHEL 7/8 installations; suited to large filesystems and parallel I/O.
- Grows while mounted; cannot shrink. For corruption, unmount and use `xfs_repair -n` before considering repair.

```bash
xfs_info /data
xfs_growfs /data
# Unmounted filesystem only:
xfs_repair -n /dev/datavg/datalv
```

#### Variant B: ext4
- General-purpose journaling filesystem with offline shrinking support.
- Online growth is supported; offline repair uses `e2fsck` on an unmounted filesystem.

```bash
tune2fs -l /dev/sdb1 | head
resize2fs /dev/sdb1
# Unmounted filesystem only:
e2fsck -fn /dev/sdb1
```

**Identify the actual filesystem before choosing any command:**
```bash
lsblk -f
findmnt -no SOURCE,FSTYPE /data
```

### **Q17. A VG has no free space and you must replace a disk – how?**

**Say this:** "Add a new disk to the VG, pvmove the data online, then vgreduce the old disk out."

```bash
pvcreate /dev/sdX # new disk  
```
vgextend myvg /dev/sdX  
```bash
pvmove /dev/sdY /dev/sdX # online data migration (can run in background with -b)  
vgreduce myvg /dev/sdY  
pvremove /dev/sdY
```

-   The new PV must be at least as large as the used extents on the old PV.

-   If the old disk has failed (missing PV): # DATA-LOSS RISK: only after verified recovery: vgreduce --removemissing --force myvg after restoring from backup/mirror.

### **Q18. A logical volume was deleted by mistake. How do you restore it?**

**Say this:** "LVM keeps metadata backups in /etc/lvm/archive; I restore the VG metadata with vgcfgrestore and reactivate the LV – provided the space was not reused."

```bash
umount /data # (the scenario: LV removed with lvremove)  
vgcfgrestore --list datavg # find the archive taken BEFORE lvremove  
vgcfgrestore -f /etc/lvm/archive/datavg_00028-1548297834.vg datavg  
lvchange -ay /dev/datavg/datalv # or vgchange -ay datavg  
lvs datavg ; mount -a
```

-   Do not create new LVs in the VG before restoring. Verify data with xfs_repair -n / fsck -n.

-   Prevention: vgcfgbackup, regular backups, restricted sudo for lvremove.

### **Q19. lvremove fails: "Can't remove open logical volume". Why?**

```bash
lsof /data ; fuser -vm /data # who uses it  
umount /data  
dmsetup info -c ; dmsetup ls --tree # holders (multipath, kpartx)  
```
# DESTRUCTIVE: lvremove /dev/datavg/datalv

### **Q20. How do you move a VG to another server?**

```bash
umount /data ; vgchange -an datavg  
vgexport datavg  
```
# present disks to the new server  
```bash
pvscan ; vgimport datavg  
vgchange -ay datavg ; mount /dev/datavg/datalv /data
```

### **Q21. What is an LVM snapshot and where do you use it?**

```bash
lvcreate -s -n snap1 -L 2G /dev/datavg/datalv  
# ROLLBACK / DATA REPLACEMENT: lvconvert --merge /dev/datavg/snap1  
```
lvremove /dev/datavg/snap1 # discard

Use before patching or database changes; the snapshot size must be large enough for changed blocks or it becomes invalid. It is not a backup.

## 2.2 LUNs, multipath and SAN

### **Q22. A storage team presented a new LUN. How do you scan and use it without reboot?**

#### Variant A: Physical server with Fibre Channel SAN and multipath
1. Confirm zoning, LUN masking and WWID with the storage team.
2. Rescan SCSI hosts, verify all paths and the multipath map. Create a PV on the **multipath device**, not an individual path.

```bash
for h in /sys/class/scsi_host/host*/scan; do echo '- - -' > "$h"; done
lsscsi
multipath -ll
lsblk -f
# Only after verifying a new, unused multipath map:
# pvcreate /dev/mapper/mpatha
```

#### Variant B: VMware virtual machine with a newly attached virtual disk
1. Confirm the correct VMDK and controller in vCenter. Rescan guest SCSI and identify the new disk by size/serial.
2. Decide whether to use a whole-disk PV, a partitioned PV or a non-LVM filesystem; do not assume SAN multipath is required.

```bash
for h in /sys/class/scsi_host/host*/scan; do echo '- - -' > "$h"; done
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
udevadm settle
```

#### Variant C: Cloud VM with an expanded existing disk
1. Expand the managed disk in the cloud console; confirm the guest sees the new capacity.
2. For **LVM on a partition**, grow the partition, then `pvresize`, LV and filesystem. For **non-LVM**, grow the partition and filesystem only.

```bash
lsblk -f
# Example for LVM PV on partition 2 of /dev/sda:
growpart /dev/sda 2
pvresize /dev/sda2
vgs
# Then use the XFS or ext4 LVM-specific growth steps in Q14.
```

**Risk:** `pvcreate` and `mkfs` overwrite metadata. Never run them on an existing data LUN merely because it is newly presented to a host.

## 2.3 Swap, /boot and inodes

### **Q23. How do you add or extend swap on RHEL 8?**

# Swap file (do not use bs=1G; use 1M blocks):  
```bash
dd if=/dev/zero of=/swapfile bs=1M count=4096 # or: fallocate -l 4G /swapfile (faster; dd is the safest on all filesystems)  
chmod 600 /swapfile  
mkswap /swapfile ; swapon /swapfile  
echo "/swapfile swap swap defaults 0 0" >> /etc/fstab  
swapon --show ; free -m  
```
  
# Extend swap on LVM:  
```bash
swapoff /dev/mapper/rhel-swap  
lvextend -L 8G /dev/mapper/rhel-swap  
mkswap /dev/mapper/rhel-swap  
swapon -a
```

-   Swap partition: create with fdisk (type 82), mkswap, swapon, add UUID to fstab.

-   Disable: swapoff -a and remove the fstab entry.

### **Q24. What is swappiness?**

vm.swappiness (0–100, default 60) controls how aggressively the kernel moves anonymous pages to swap rather than reclaiming page cache. Databases are often set to 1–10. Check sysctl vm.swappiness; persist in /etc/sysctl.d/99-swap.conf and apply with sysctl --system.

### **Q25. How do you increase the /boot partition size?**

#### Variant A: BIOS physical server with a separate non-LVM `/boot` partition
1. Confirm the partition map and a bootable image backup.
2. Prefer cleaning obsolete kernels. If repartitioning is necessary, use rescue media, restore `/boot`, verify `/etc/fstab`, and reinstall **BIOS GRUB** to the correct disk.

```bash
findmnt /boot
lsblk -f
df -h /boot
rpm -q kernel-core
# BIOS rescue chroot only, after verified partition changes:
# grub2-install /dev/sda
# grub2-mkconfig -o /boot/grub2/grub.cfg
```

#### Variant B: UEFI physical server with ESP and separate `/boot`
1. Identify whether **ESP (`/boot/efi`)** or Linux **`/boot`** is full; they are different partitions.
2. For ESP issues, protect signed EFI files and NVRAM entries. For `/boot` issues, remove obsolete kernels or rebuild the partition from backup. Do not use BIOS `grub2-install`.

```bash
findmnt /boot
findmnt /boot/efi
df -h /boot /boot/efi
efibootmgr -v
rpm -q kernel-core
```

#### Variant C: VMware/cloud VM
1. Take an application-consistent backup or snapshot, inspect the partition adjacency and disk layout.
2. Expanding the virtual disk alone does **not** automatically enlarge `/boot`. Repartitioning may require rescue media or a new boot disk; test the reboot before closing the change.

```bash
lsblk -o NAME,SIZE,PTTYPE,FSTYPE,MOUNTPOINTS
parted -l
df -h /boot
```

### **Q26. Disk is full but df -h and du disagree, or "No space left" while space exists. Why?**

#### Variant A: XFS is full but `du` is smaller than `df`
Deleted-but-open files or hidden files under a mount are common. XFS allocates inodes dynamically, so do not assume an ext4-style fixed inode table.

```bash
df -hT /data
df -i /data
lsof +L1 | grep /data
du -xhd1 /data
```

#### Variant B: ext4 reports `No space left` despite available-looking space
Check both blocks and **fixed inode exhaustion**, as well as reserved blocks. Do not change reserved-block percentages without a capacity plan.

```bash
df -hT /data
df -i /data
tune2fs -l /dev/sdb1 | grep -E 'Block count|Reserved block count|Inode count|Free inodes'
find /data -xdev -type f | wc -l
```

#### Variant C: LVM thin pool is full
A thin-pool data or metadata exhaustion is distinct from filesystem block exhaustion. Check thin-pool usage before attempting a filesystem repair.

```bash
lvs -a -o lv_name,lv_size,segtype,data_percent,metadata_percent
vgs
journalctl -k -p err --no-pager
```

#### Variant D: Non-LVM disk or partition is full
Check the actual mount, partition size, open deleted files and underlying device capacity. Do not run `lvextend` on a non-LVM filesystem.

```bash
findmnt -no SOURCE,FSTYPE /data
lsblk -f
df -hT /data
lsof +L1
```

### **Q27. What are inodes?**

An inode is a data structure storing file metadata (owner, permissions, size, timestamps, block pointers) – everything except the file name, which lives in the directory entry. Commands: ls -i, stat file, df -i. Each filesystem has a fixed number of inodes on ext4 (set at mkfs); XFS allocates them dynamically.

### **Q28. Hard link vs soft (symbolic) link?**

-   **Hard link** – another name for the same inode; same filesystem only; survives deletion of the original name; cannot link directories. ln file hardlink.

-   **Soft link** – separate file containing a path; can cross filesystems and point to directories; breaks if the target is removed. ln -s /target linkname.

### **Q29. How do you recover a deleted file?**

Realistically: restore from backup/snapshot. If a running process still holds the file open, copy it back from /proc/\<pid>/fd/\<n>. For ext4 you can try extundelete/debugfs after unmounting; XFS has no undelete. State clearly in the interview that prevention (backups, snapshots, restricted rm, alias rm policies) is the real answer.

# Part 3: Networking

### Networking checks often missed

- Verify default gateway, source routing, DNS, and link health separately.
- A bond showing UP does not prove redundancy: inspect slave link failures and switch-side LACP where relevant.
- Remote `nmcli` changes can disconnect SSH. Use console access and a tested rollback.

```bash
ip -br address
ip route
ip route get 8.8.8.8
nmcli -f GENERAL,IP4 device show
getent hosts example.com
# If bond0 exists
cat /proc/net/bonding/bond0
```

## 3.1 Configuration on RHEL 8

### **Q30. How is networking configured on RHEL 8 compared to RHEL 6/7?**

**Say this:** "RHEL 8 uses NetworkManager as the default. I use nmcli or nmtui; legacy ifcfg files still exist in /etc/sysconfig/network-scripts but are deprecated (RHEL 9 uses keyfiles in /etc/NetworkManager/system-connections)."

```bash
nmcli device status ; nmcli connection show  
nmcli con mod ens192 ipv4.method manual ipv4.addresses 10.10.10.50/24 ipv4.gateway 10.10.10.1 ipv4.dns "10.10.10.10 10.10.10.11" ipv4.dns-search example.com  
nmcli con up ens192  
hostnamectl set-hostname server01.example.com  
ip a ; ip r ; ip -s link show ens192  
```
ss -tulnp # replaces netstat  
```bash
nmcli con reload
```

-   ifconfig and netstat (net-tools) are deprecated; use ip and ss.

-   RHEL 6: service network restart, chkconfig; RHEL 7/8: nmcli, systemctl restart NetworkManager.

-   DHCP vs static: ipv4.method auto (DHCP) vs manual.

### **Q31. How do you check NIC hardware, speed, duplex and drivers?**

```bash
ethtool ens192 # speed, duplex, link detected  
ethtool -i ens192 # driver/firmware  
ethtool -S ens192 | grep -i err # error/drop counters  
ethtool -s ens192 speed 1000 duplex full autoneg off # not persistent  
lspci | grep -i ethernet ; lshw -class network  
```
ip -s link show ens192 # RX/TX errors and drops

For persistence use nmcli con mod ens192 802-3-ethernet.speed 1000 802-3-ethernet.duplex full or ETHTOOL_OPTS in the ifcfg file. To change ring buffers (RX): ethtool -G ens192 rx 4096.

### **Q32. How do you find the UUID of a NIC / connection?**

```bash
nmcli -f NAME,UUID,DEVICE con show  
nmcli -g connection.uuid con show ens192  
```
uuidgen # generate a new UUID when cloning a VM config

## 3.2 NIC bonding and teaming

### **Q33. What is NIC bonding? Explain the modes and how you configure it on RHEL 8.**

**Say this:** "Bonding combines multiple NICs into one logical interface for redundancy and/or throughput. In production I normally use mode 1 (active-backup) when switches are independent and mode 4 (802.3ad/LACP) when the switch ports are configured in a port-channel."

| **Mode** | **Name**       | **How it works**                                         | **Fault tolerance** | **Load balancing / switch need**                               |
|----------|----------------|----------------------------------------------------------|---------------------|----------------------------------------------------------------|
| 0        | balance-rr     | Packets sent sequentially across slaves                  | Yes                 | Yes; needs static port-channel, can cause out-of-order packets |
| 1        | active-backup  | One NIC active, others standby; failover on link down    | Yes                 | No; no switch config needed (most common)                      |
| 2        | balance-xor    | Slave chosen by hash of MAC/IP/port                      | Yes                 | Yes; needs static port-channel                                 |
| 3        | broadcast      | Transmits on all slaves                                  | Yes                 | No; special use                                                |
| 4        | 802.3ad (LACP) | Dynamic link aggregation, IEEE 802.3ad                   | Yes                 | Yes; switch must support LACP                                  |
| 5        | balance-tlb    | Outgoing traffic balanced by load; incoming on one slave | Yes                 | Partly; no switch support needed                               |
| 6        | balance-alb    | TLB plus receive balancing via ARP negotiation           | Yes                 | Yes; no switch support needed                                  |

```bash
nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup,miimon=100"  
nmcli con add type ethernet slave-type bond con-name bond0-p1 ifname ens192 master bond0  
nmcli con add type ethernet slave-type bond con-name bond0-p2 ifname ens224 master bond0  
nmcli con mod bond0 ipv4.method manual ipv4.addresses 10.10.10.50/24 ipv4.gateway 10.10.10.1  
nmcli con up bond0  
```
cat /proc/net/bonding/bond0 # mode, active slave, MAC, link status  
# Test failover: nmcli dev disconnect ens192 (watch ping)

-   Check MAC of a bond: ip link show bond0. Change active slave: echo ens224 > /sys/class/net/bond0/bonding/active_slave.

-   **Teaming** (teamd) was introduced in RHEL 7 but is **deprecated in RHEL 9**; bonding is recommended.

-   For Active-Active use mode 4 (LACP) or mode 6 (ALB).

## 3.3 DNS, firewall and troubleshooting

### **Q34. How do you open a port with firewalld on RHEL 8?**

```bash
systemctl status firewalld  
firewall-cmd --get-active-zones  
firewall-cmd --permanent --add-port=8080/tcp  
firewall-cmd --permanent --add-service=https  
firewall-cmd --reload  
firewall-cmd --list-all  
```
# Custom service: /etc/firewalld/services/xyz.xml then  
```bash
firewall-cmd --permanent --add-service=xyz ; firewall-cmd --reload  
```
# Rich rule (source restricted):  
```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.1.1.0/24" port port="22" protocol="tcp" accept'
```

-   Runtime vs permanent: without --permanent the rule is lost on reload/reboot.

-   RHEL 8 firewalld uses nftables as backend (iptables commands are an nft wrapper). View actual rules: nft list ruleset.

-   Check a port: ss -tulnp \| grep 8080; from outside nc -zv host 8080.

### **Q35. Users cannot reach a server on a port. How do you troubleshoot network connectivity?**

-   **Layer 1/2:** ip link, ethtool (link detected, errors), switch port, VLAN.

-   **Layer 3:** ip a, ip r, ping gateway, traceroute / tracepath, mtr.

-   **DNS:** dig host +short, dig @10.10.10.10 host, /etc/resolv.conf, /etc/nsswitch.conf.

-   **Service:** ss -tlnp (is it listening on the right IP?), systemctl status.

-   **Firewall/SELinux:** firewall-cmd --list-all, ausearch -m avc -ts recent.

-   **Packets:** tcpdump -i ens192 -nn port 443 host 10.1.1.5, save with -w file.pcap and read in Wireshark.

-   **Drops between two servers:** ping -f / mtr -rwc 100, ethtool -S, ip -s link, netstat -s \| grep -i retrans, check MTU (ping -M do -s 1472 host).

### **Q36. What is the difference between dig, nslookup and host? How do you flush DNS cache?**

All query DNS; dig is the most detailed and scriptable (dig +trace, dig -x ip for reverse). RHEL does not cache DNS by default unless sssd or systemd-resolved is used; clear SSSD cache with sss_cache -E.

### **Q37. Slow SSH/login before password prompt – why?**

-   Reverse DNS lookup: set UseDNS no in /etc/ssh/sshd_config.

-   GSSAPI delays: GSSAPIAuthentication no if Kerberos is not used (keep yes for AD/Kerberos logins).

-   Slow DNS/LDAP/SSSD, large /var/log/lastlog, or PAM modules; test with ssh -vvv and journalctl -u sshd.

# Part 4: Users, Permissions and Security

## 4.1 Users, sudo and permissions

### **Q38. Explain user administration commands on RHEL 8.**

```bash
useradd -m -s /bin/bash -G wheel -c "John Doe" john  
passwd john ; chage -l john ; chage -M 90 -W 7 john  
usermod -aG developers john ; usermod -L john # lock  
userdel -r john  
id john ; getent passwd john ; lastlog ; last
```

-   Files: /etc/passwd (accounts), /etc/shadow (password hashes), /etc/group, /etc/gshadow, defaults in /etc/login.defs and /etc/default/useradd.

-   **No-shell user:** useradd -s /sbin/nologin svc_app.

-   **Default shell for new users:** useradd -D -s /bin/bash or SHELL= in /etc/default/useradd.

-   **Normal users change their own password** with passwd because it is a SUID-root binary that writes /etc/shadow.

-   **/etc/passwd and /etc/shadow deleted:** restore from backup; if none, boot rescue, pwconv rebuilds shadow from passwd, /etc/passwd- and /etc/shadow- backup copies may exist, and reinstalling the setup package gives a default passwd.

-   **What happens at login:** sshd → PAM stack (/etc/pam.d/sshd, system-auth) → authentication via SSSD/LDAP/local, /var/log/secure updated, /var/log/lastlog, wtmp and utmp updated, then /etc/profile, /etc/profile.d/\*, \~/.bash_profile, \~/.bashrc are read.

### **Q39. A user cannot log in. What do you check?**

-   /var/log/secure and journalctl -u sshd.

-   Account locked/expired: passwd -S user, chage -l user, faillock --user user (reset with --reset).

-   Shell is nologin, home directory missing or wrong permissions, AllowUsers/DenyUsers in sshd_config, /etc/security/access.conf, /etc/nologin.

-   Disk full on /home, SELinux context (restorecon -Rv \~user), SSSD/AD/LDAP down (systemctl status sssd, id user), time skew for Kerberos.

### **Q40. How do you configure sudo?**

```bash
visudo # always use visudo (syntax check)  
```
# /etc/sudoers.d/dba:  
%dba ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart oracle\*, /usr/bin/systemctl status oracle\*  
# Add to wheel group for full sudo:  
```bash
usermod -aG wheel john  
```
sudo -l -U john # list rights  
```bash
visudo -c # validate
```

Logging: /var/log/secure (and optional Defaults logfile). Prefer command-restricted rules over ALL.

### **Q41. What is umask?**

Umask is a mask of permission bits removed from newly created files/dirs. Default maximums are 666 for files and 777 for directories. **Umask 022 → files 644, dirs 755**; umask 027 → files 640, dirs 750; umask 077 → private. Root default is 022 (users 002 when UPG enabled). Set in /etc/profile, /etc/bashrc, or \~/.bashrc; check with umask.

### **Q42. How do you set ACLs? Copy ACLs between directories?**

```bash
setfacl -m u:john:rwx /data/project # user  
setfacl -m g:dev:rx /data/project  
setfacl -d -m g:dev:rwx /data/project # default ACL for new files  
setfacl -R -m u:john:r /data/project  
getfacl /data/project  
setfacl -x u:john /data/project ; setfacl -b /data/project # remove one / all  
```
# Copy ACL from one object to another:  
```bash
getfacl /data/src | setfacl --set-file=- /data/dst  
getfacl -R /data/src > acl.bak ; setfacl --restore=acl.bak # backup/restore
```

A "+" at the end of ls -l permissions shows an ACL exists. Filesystem must be mounted with ACL support (default on XFS/ext4 in RHEL 8).

### **Q43. Explain SUID, SGID and the sticky bit.**

| **Special bit** | **Numeric** | **Effect**                                                               | **Example**                     |
|-----------------|-------------|--------------------------------------------------------------------------|---------------------------------|
| SUID            | 4000        | File executes with the owner's privileges                                | /usr/bin/passwd; chmod u+s file |
| SGID            | 2000        | File runs as group; on a directory new files inherit the directory group | chmod g+s /shared               |
| Sticky bit      | 1000        | In a directory, only owner/root can delete files                         | /tmp; chmod +t /tmp             |

Audit SUID files periodically: find / -xdev -perm -4000 -type f.

### **Q44. What is chattr?**

```bash
chattr +i /etc/resolv.conf # immutable: even root cannot modify/delete  
chattr +a /var/log/app.log # append only  
lsattr /etc/resolv.conf  
chattr -i /etc/resolv.conf
```

Useful for protecting critical files; if a file cannot be deleted by root, check lsattr.

## 4.2 SELinux, limits and hardening

### **Q45. How do you manage SELinux on RHEL 8?**

```bash
getenforce ; sestatus  
setenforce 0 # permissive until reboot  
```
# Permanent: /etc/selinux/config SELINUX=enforcing\|permissive\|disabled (disabled needs reboot)  
ls -Z /var/www/html ; ps -eZ \| grep httpd  
```bash
semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?" ; restorecon -Rv /web  
semanage port -a -t http_port_t -p tcp 8888  
```
setsebool -P httpd_can_network_connect on ; getsebool -a \| grep httpd  
```bash
ausearch -m avc -ts recent ; sealert -a /var/log/audit/audit.log  
touch /.autorelabel && reboot # full relabel
```

**Say this:** "I never disable SELinux to fix a problem; I read the AVC denial, then fix the context, boolean or port label. Permissive mode is only for diagnosis."

### **Q46. Explain ulimit, limits.conf and sysctl.**

-   **ulimit** – per-process resource limits (open files -n, processes -u). Check ulimit -a.

-   **/etc/security/limits.conf** and /etc/security/limits.d/\*.conf – persistent PAM limits, e.g. oracle soft nofile 65536, oracle hard nofile 65536. Applies at login; systemd services use LimitNOFILE= in the unit file instead.

-   **/etc/sysctl.conf**, /etc/sysctl.d/\*.conf – kernel parameters, apply with sysctl --system; view sysctl -a. Examples: vm.swappiness, net.ipv4.ip_forward, kernel.shmmax.

-   **/etc/security/access.conf** – login access control through pam_access.

-   Raise per-user process limit: \* soft nproc 4096 in /etc/security/limits.d/20-nproc.conf.

### **Q47. How do you disable the root account / direct root login?**

-   SSH: PermitRootLogin no in sshd_config, then systemctl reload sshd.

-   Lock password: # ONLY WITH TESTED SUDO/BREAK-GLASS ACCESS: passwd -l root (or usermod -L root); shell /sbin/nologin; remove tty entries in /etc/securetty for console.

-   Keep break-glass access (console + sudo user) before disabling.

### **Q48. Basic server hardening checklist you would mention?**

-   Patch regularly, enable only required services/ports, firewalld enabled, SELinux enforcing.

-   SSH keys only, no root login, fail2ban/limited source IPs, idle timeout.

-   Password policy via pwquality and faillock, sudo least-privilege, audit with auditd.

-   Separate partitions with nodev,nosuid,noexec on /tmp, GRUB password, remove unused packages.

-   OpenSCAP/CIS benchmark scans (oscap), central logging, NTP sync.

# Part 5: SSH

### **Q49. What is SSH, its default port and configuration files?**

**Say this:** "SSH is an encrypted protocol for remote administration and file transfer, default TCP 22. Server config is /etc/ssh/sshd_config, client config is /etc/ssh/ssh_config and \~/.ssh/config."

-   Service: systemctl status sshd. Validate config before restart: sshd -t.

-   Telnet vs SSH: Telnet sends plain text on TCP 23 and is insecure; SSH encrypts traffic, supports key authentication, port forwarding and SFTP/SCP.

### **Q50. What encryption does SSH use? Which ciphers and key types are supported?**

-   **Asymmetric** (public/private keys) for host authentication, key exchange and user authentication; **symmetric** (session key, e.g. AES) for bulk data; **hashing/MAC** for integrity.

-   Modern ciphers: aes256-gcm@openssh.com, aes256-ctr, chacha20-poly1305@openssh.com. Old ones (3des, blowfish, des, arcfour) are weak and disabled by system crypto policy.

-   Key types: RSA, ECDSA, ED25519 (recommended); DSA is obsolete.

-   RHEL 8 uses system-wide crypto policies: update-crypto-policies --show, --set DEFAULT\|FUTURE\|FIPS.

-   List supported ciphers: ssh -Q cipher. Check version: ssh -V.

### **Q51. How do you change the SSH port?**

vi /etc/ssh/sshd_config # Port 2222  
```bash
semanage port -a -t ssh_port_t -p tcp 2222 # SELinux  
firewall-cmd --permanent --add-port=2222/tcp ; firewall-cmd --reload  
sshd -t ; systemctl restart sshd  
ssh -p 2222 user@server # keep the current session open while testing
```

**Correction:** ssh -p only connects to a custom port; it is **not** port forwarding. The client must use the port the server listens on.

### **Q52. What is SSH port forwarding?**

```bash
ssh -L 8080:dbserver:3306 jump@bastion # local forward: localhost:8080 -> dbserver:3306 through bastion  
ssh -R 9090:localhost:80 user@remote # remote forward  
ssh -D 1080 user@bastion # dynamic SOCKS proxy  
ssh -J jump@bastion user@internalserver # jump host
```

### **Q53. How do you configure key-based (passwordless) authentication?**

```bash
ssh-keygen -t ed25519 -C "murali@laptop"  
ssh-copy-id -i \~/.ssh/id_ed25519.pub user@server  
chmod 700 \~/.ssh ; chmod 600 \~/.ssh/authorized_keys # permissions matter  
restorecon -Rv \~/.ssh # SELinux context  
```
# Enforce keys only in /etc/ssh/sshd_config:  
PubkeyAuthentication yes  
PasswordAuthentication no  
PermitRootLogin no

-   \~/.ssh/authorized_keys holds the public keys allowed to log in as that user; \~/.ssh/known_hosts on the client stores **server host keys** (saved after you accept the fingerprint the first time).

-   Note: RSAAuthentication and Protocol 2 are obsolete options (removed from modern OpenSSH, protocol 1 is gone); do not use them.

-   Permission problems are the #1 cause of key failure; debug with ssh -vvv and journalctl -u sshd.

### **Q54. How do you restrict SSH to specific users or subnets?**

AllowUsers admin@10.10.10.0/24 deploy  
AllowGroups sshusers  
# or Match block:  
Match Address 192.168.4.0/24  
PasswordAuthentication no

**Correction:** AddressFamily only selects IPv4/IPv6 (inet, inet6, any); it does not accept a subnet. Subnet restriction is done with firewalld rich rules, TCP wrappers alternatives, AllowUsers user@host or Match Address.

### **Q55. How do you set an SSH idle timeout (auto logout)?**

# /etc/ssh/sshd_config  
ClientAliveInterval 300 # seconds; timeout is not always simply interval x count  
ClientAliveCountMax 3 # disconnect after 3 missed replies = 900 s (15 min)  
# Shell level: TMOUT=900 ; readonly TMOUT ; export TMOUT in /etc/profile.d/tmout.sh

**Caution:** ClientAlive settings detect unresponsive SSH clients; they are not a guaranteed interactive idle-session timeout. For shell inactivity use a separately tested TMOUT policy. Correct the common mistake of writing 15m – sshd expects seconds (time suffixes are accepted in newer versions but the product is still interval × count).

### **Q56. How do you troubleshoot an SSH connection problem?**

-   Client: ssh -vvv user@host; nc -zv host 22; ssh -6 forces IPv6; -E logfile sends debug output to a file.

-   Server: systemctl status sshd, ss -tlnp \| grep sshd, journalctl -u sshd -f, tail -f /var/log/secure, sshd -T to dump effective config.

-   Typical causes: firewall/security group, wrong port, AllowUsers, key permissions, SELinux context, DNS/GSSAPI delay, host key changed (ssh-keygen -R host), "Operation timed out" = network/firewall drop, "Connection refused" = nothing listening.

-   Enable X11 forwarding with ssh -X / -Y.

# Part 6: NFS, Autofs and Samba

### **Q57. What is NFS? Ports, versions and configuration files?**

**Say this:** "NFS (Network File System) shares directories between Unix/Linux hosts over the network. RHEL 8 supports NFSv3 and NFSv4.x (NFSv2 is removed); NFSv4 needs only TCP 2049, v3 also uses rpcbind (111) and mountd/statd/lockd."

-   Config: /etc/exports (note: not "exportfs file"), /etc/nfs.conf, /etc/nfsmount.conf.

-   Services: nfs-server, rpcbind. RHEL 7/8 use rpcbind, which replaced the old "portmap".

-   NFS vs Samba: NFS is mainly Linux/Unix-to-Linux/Unix; Samba (SMB/CIFS) serves Linux, Windows and macOS clients.

# Server  
```bash
dnf install nfs-utils  
mkdir /data ; vi /etc/exports  
```
/data 10.10.10.0/24(rw,sync,root_squash)  
```bash
systemctl enable --now nfs-server  
exportfs -rav ; exportfs -v  
firewall-cmd --permanent --add-service={nfs,mountd,rpc-bind} ; firewall-cmd --reload  
```
# Client  
```bash
showmount -e nfsserver  
mount -t nfs -o vers=4.2 nfsserver:/data /mnt  
```
# /etc/fstab  
nfsserver:/data /mnt nfs defaults,\_netdev,vers=4.2 0 0  
# Temporary export without editing /etc/exports:  
```bash
exportfs -o rw,sync,root_squash 192.168.1.51:/data
```

### **Q58. Explain exports options: ro/rw, root_squash, root_squash, all_squash, sync/async, etc.**

| **Option**             | **Meaning**                                                                                                      |
|------------------------|------------------------------------------------------------------------------------------------------------------|
| ro / rw                | Read-only (default) / read-write                                                                                 |
| root_squash (default)  | Client root is mapped to the anonymous user (nfsnobody/nobody) – prevents remote root access                     |
| root_squash         | Client root keeps root privileges on the export – security risk, use only with good reason                       |
| all_squash             | All client UIDs/GIDs mapped to the anonymous user; useful for public shares                                      |
| sync (default) / async | sync replies after data is committed to disk (safe); async replies earlier (faster, data loss if server crashes) |
| wdelay / no_wdelay     | Delay disk writes hoping for related writes (default wdelay)                                                     |
| no_subtree_check       | Disable subtree checking when the whole filesystem is exported; improves reliability                             |
| nohide / hide          | Show or hide nested mounted filesystems below an export; hide is default                                         |
| anonuid / anongid      | UID/GID used for the anonymous (squashed) user                                                                   |

**Warning:** a space between the host and the options, e.g. /data 10.0.0.1 (rw), exports to the host as read-only and to **everyone** with the options – a classic security mistake.

### **Q59. Hard mount vs soft mount?**

-   **Hard (default, recommended):** client retries indefinitely if the server is down; applications wait and resume when the server returns – protects data integrity but processes can hang in D state. intr is ignored by modern kernels (NFSv4 hung processes can be killed with SIGKILL).

-   **Soft:** I/O returns an error after retrans retries / timeo – no hang, but risk of data corruption on writes. Use only for non-critical read-only data.

-   Tune with timeo=600,retrans=2.

### **Q60. What is Autofs and its advantages?**

```bash
dnf install autofs  
```
# /etc/auto.master.d/data.autofs  
/mnt/nfs /etc/auto.nfs --timeout=120  
# /etc/auto.nfs  
shared -rw,vers=4.2 nfsserver:/data  
```bash
systemctl enable --now autofs  
```
ls /mnt/nfs/shared # triggers the mount

-   Mounts on demand and unmounts after the idle timeout; no mount is done at boot so boot is faster.

-   Fewer permanently active mounts, less impact if a server is down, alternate servers can be listed for failover. Common for home directories.

### **Q61. Unable to mount an NFS share – how do you troubleshoot?**

-   Server: systemctl status nfs-server rpcbind, exportfs -v, cat /etc/exports, firewall, SELinux (getsebool -a \| grep nfs).

-   Client: showmount -e server, rpcinfo -p server, ping, nc -zv server 2049, mount -vvv.

-   "access denied by server while mounting" → client IP not in exports, or wrong path; run exportfs -rav. "Program not registered" → rpcbind/nfs services not running. "Stale file handle" → export changed; remount.

-   NFSv4 files show as **nobody/nobody**: ID mapping mismatch – set the same Domain in /etc/idmapd.conf on client and server, or use matching UIDs/GIDs; nfsidmap -c to clear the cache.

### **Q62. Useful NFS commands: showmount, rpcinfo, nfsstat, finding the NFS version, listing clients.**

```bash
showmount -e <server> # exports of a remote server  
showmount -a # clients connected (v3 style)  
rpcinfo -p ; rpcinfo -p <server> # registered RPC services (rpcbind)  
nfsstat -s ; nfsstat -c # server / client statistics  
nfsstat -m ; mount | grep nfs # NFS version and options used by each mount  
nfsstat -c
```

**Can access be granted by username/password?** Not in NFS with default AUTH_SYS; access is controlled by client IP/host plus UID/GID. For authentication use NFSv4 with Kerberos (sec=krb5p).

### **Q63. Basic Samba setup?**

```bash
dnf install samba samba-client  
```
vi /etc/samba/smb.conf  
\[share\]  
path = /data/share  
valid users = @sambausers  
writable = yes  
```bash
testparm  
smbpasswd -a john  
```
setsebool -P samba_enable_home_dirs on ; chcon -t samba_share_t /data/share  
```bash
firewall-cmd --permanent --add-service=samba ; firewall-cmd --reload  
systemctl enable --now smb nmb  
smbclient -L //server -U john
```

# Part 7: Package Management, Patching and Upgrades

### Patching rollback caveat

`dnf history undo` is not a guaranteed full rollback, especially for kernels and complex dependencies. Keep tested VM snapshots or backups and validate the running kernel after reboot.

```bash
dnf history list
dnf history info last
uname -r
grubby --default-kernel
systemctl --failed
journalctl -b -p err --no-pager
```

## 7.1 RPM, YUM and DNF

### **Q64. YUM vs DNF vs RPM – what is the difference on RHEL 8?**

**Say this:** "RPM installs/queries individual packages with no dependency resolution. YUM/DNF resolve dependencies from repositories. On RHEL 8, yum is just an alias to dnf (DNF4) and adds AppStream modules."

```bash
rpm -qa | grep httpd ; rpm -qi pkg ; rpm -ql pkg ; rpm -qf /etc/inittab  
rpm -qR pkg # dependencies  
rpm -Uvh pkg.rpm ; rpm -ivh pkg.rpm ; rpm -e pkg  
rpm -V pkg ; rpm -Va # verify files  
rpm --rebuilddb # rebuild corrupted RPM DB  
dnf install pkg  # choose exactly one DNF action ; dnf history ; dnf history undo <id>  
dnf repolist -v ; dnf provides */sshd_config ; dnf info pkg  
dnf module list ; dnf module enable nodejs:18  
dnf clean all ; dnf makecache  
dnf config-manager --enable repo-id
```

-   Repo files: /etc/yum.repos.d/\*.repo; main config /etc/dnf/dnf.conf.

-   **Local repo from ISO:** mount ISO, create BaseOS and AppStream entries with baseurl=file:///mnt/BaseOS, gpgcheck=0 or the Red Hat GPG key.

-   **Exclude packages (kernel) from updates:** dnf update --exclude=kernel\* or exclude=kernel\* in dnf.conf; version lock: dnf install python3-dnf-plugin-versionlock, dnf versionlock add pkg.

-   **Relocate/install path:** RPMs are generally not relocatable unless built so (rpm -ivh --prefix).

-   **Dependency check for a package:** rpm -qpR file.rpm; **upgrade an installed package:** rpm -Uvh.

-   Segmentation fault in yum/rpm: check dmesg, rpm -V, memory/disk; rebuild RPM DB (rm -f /var/lib/rpm/\_\_db\*; rpm --rebuilddb), reinstall corrupted libraries, use gdb/core dumps.

## 7.2 Patching

### **Q65. Explain your Linux patching process (pre and post checks).**

**Say this:** "I follow change management: patch non-prod first, take a snapshot/backup, run pre-checks, patch in the maintenance window, reboot if the kernel/glibc changed, validate, and keep a rollback plan."

| **Phase**   | **Steps / commands**                                                                                                                                                                                                                                              |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pre-checks  | uname -r, cat /etc/redhat-release, df -h (/, /boot, /var free space), dnf check-update, dnf repolist, systemctl --failed, rpm -qa --last \| head, record mount, ip a, multipath -ll, running services, cluster status. Take VM snapshot / backup / rear mkrescue. |
| Patching    | dnf update -y (or security only: dnf updateinfo list security, dnf update --security); specific: dnf update --advisory=RHSA-2024:1234; exclude if needed; stop/failover applications first.                                                                       |
| Reboot      | needs-restarting -r (reboot needed?), needs-restarting -s (services), reboot. Confirm GRUB default kernel: grubby --default-kernel.                                                                                                                               |
| Post-checks | uname -r shows new kernel, systemctl --failed, mounts/df -h, network and bonding status, application and DB start-up, monitoring green, dnf history info last.                                                                                                    |
| Rollback    | dnf history undo \<id>, boot previous kernel from GRUB, or revert snapshot.                                                                                                                                                                                       |

-   Kernel version example from the author's environment: 4.18.0-553.el8_10.x86_64 (RHEL 8.10). Always quote the version you actually patched; check with uname -r.

-   Live kernel patching: kpatch. Automation: Ansible, Red Hat Satellite errata, dnf-automatic.

## 7.3 OS upgrades and installation

### **Q66. How do you upgrade RHEL 7 to RHEL 8 using Leapp?**

# Prereqs: RHEL 7.9 latest, subscribed, VM snapshot, backup, free space, remove unsupported packages  
```bash
subscription-manager repos --enable rhel-7-server-extras-rpms  
yum install leapp-upgrade  
leapp preupgrade # review /var/log/leapp/leapp-report.txt  
```
# fix inhibitors: e.g. remove pam_pkcs11, answer: leapp answer --section remove_pam_pkcs11_module_check.confirm=True  
```bash
leapp upgrade  
```
reboot # upgrade runs during boot  
cat /etc/redhat-release ; uname -r  
```bash
subscription-manager release --set=8.10 ; dnf update
```

-   Leapp supports in-place upgrades one major version at a time (6→7 with Preupgrade Assistant/Red Hat Upgrade Tool, 7→8 and 8→9 with Leapp).

-   Pre-requisite highlight: **full VM snapshot** at vCenter before starting; test in a non-production clone first; verify third-party agents/drivers and application support on RHEL 8.

-   Alternative to in-place: build a fresh RHEL 8 server and migrate the application (preferred for old, heavily customized servers).

### **Q67. How do you install RHEL 8 (manual steps)?**

-   Attach ISO or virtual media/USB; boot and choose **Install Red Hat Enterprise Linux 8**; keep language English and continue.

-   **Installation Destination:** choose disks, **Custom** to create layout – /boot 1 GB, /boot/efi (UEFI), LVM for /, /home, /var, /tmp, swap. Use **Add (+)** with mount point and size, then Done.

-   **Network & Hostname:** set hostname/IP or leave DHCP; **Software Selection:** Minimal Install for servers; **Root password** and a **user** (administrator) – warning symbols must disappear; then **Begin Installation** and reboot.

-   Post-install: subscription-manager register, dnf update, set hostname, NTP, SSH hardening, monitoring/backup agents.

-   Kickstart (automated): /root/anaconda-ks.cfg; PXE + Satellite provisioning for scale.

# Part 8: Services, Cron, Time Sync and Logs

### **Q68. chkconfig vs systemctl – what changed?**

| **Task**       | **RHEL 6 (SysV)**    | **RHEL 7/8 (systemd)**                   |
|----------------|----------------------|------------------------------------------|
| Start/stop     | service httpd start  | systemctl start httpd                    |
| Enable at boot | chkconfig httpd on   | systemctl enable --now httpd             |
| Status         | service httpd status | systemctl status httpd                   |
| List services  | chkconfig --list     | systemctl list-unit-files --type=service |
| Runlevel       | init 3, /etc/inittab | systemctl isolate multi-user.target      |
| Logs           | /var/log/messages    | journalctl -u httpd                      |

-   Unit files: vendor /usr/lib/systemd/system, custom /etc/systemd/system; after editing run systemctl daemon-reload; override with systemctl edit httpd.

-   Overview: systemd is PID 1, parallel start-up, units (service, mount, timer, target, socket), cgroups.

-   A critical service crashed and won't restart: systemctl status svc, journalctl -xeu svc, check config syntax (nginx -t, apachectl configtest), ports in use (ss -tlnp), SELinux, disk space, permissions, dependencies (systemctl list-dependencies svc).

### **Q69. Explain cron jobs. What if a cron job is not running?**

```bash
crontab -e ; crontab -l ; crontab -u user -l  
```
# min hour day month weekday command  
30 2 \* \* 1-5 /scripts/backup.sh \>\> /var/log/backup.log 2>&1  
# System: /etc/crontab, /etc/cron.d/, /etc/cron.daily\|weekly\|monthly  
# Access control: /etc/cron.allow, /etc/cron.deny  
```bash
systemctl status crond  
grep CRON /var/log/cron
```

-   Checks if not running: crond running, correct syntax and full paths, script executable, environment (cron has minimal PATH), user in cron.deny, SELinux, mail output, disk full, time zone.

-   Alternatives: at for one-off jobs, systemd timers.

### **Q70. Time is out of sync – chrony vs ntp?**

**Say this:** "RHEL 8 supports only chrony (chronyd); ntpd was removed. Chrony syncs faster, copes better with intermittent networks and VMs."

```bash
dnf install chrony ; vi /etc/chrony.conf # server ntp1.example.com iburst  
systemctl enable --now chronyd  
chronyc sources -v ; chronyc tracking ; chronyc makestep  
timedatectl ; timedatectl set-timezone Asia/Kolkata  
timedatectl set-ntp true  
```
# Firewall for a chrony server: firewall-cmd --permanent --add-service=ntp

If sync is delayed: check reachability on UDP 123, stratum, firewall, VM tools time sync conflicts (disable host sync with chrony in use), large offset (makestep), and chronyc sourcestats. ntpq -p is the RHEL 6/7 equivalent.

### **Q71. How do you configure and read logs? (rsyslog, journald, logrotate)**

-   Key logs: /var/log/messages, /var/log/secure, /var/log/audit/audit.log, /var/log/cron, /var/log/dmesg, /var/log/boot.log, /var/log/dnf.log.

-   journalctl -b, -u svc, --since "1 hour ago", -p err; make the journal persistent: mkdir /var/log/journal; systemctl restart systemd-journald.

-   dmesg -T \| tail for kernel messages; dmidecode -t memory for hardware inventory.

-   logrotate: config /etc/logrotate.conf and /etc/logrotate.d/; test with logrotate -d /etc/logrotate.d/app.

-   Check reboot history: last reboot, who -b, journalctl --list-boots.

### **Q72. How do you configure Postfix/sendmail and which ports are used?**

-   RHEL 8 default MTA is **Postfix** (/etc/postfix/main.cf); port 25 SMTP, 465 SMTPS, 587 submission, 110/995 POP3, 143/993 IMAP.

-   Relay via smart host: relayhost = \[smtp.example.com\]:25 then systemctl restart postfix; test: echo test \| mail -s test user@example.com; check queue postqueue -p and /var/log/maillog.

# Part 9: Performance Troubleshooting and Process Management

### **Q73. A server is running slowly. What are your steps?**

**Say this:** "I follow the USE method – Utilization, Saturation, Errors – for CPU, memory, disk and network, starting with a 60-second checklist and then drilling into the bottleneck."

```bash
uptime # load averages (compare to CPU count: nproc)  
```
dmesg -T \| tail # kernel errors, OOM kills, disk errors  
```bash
vmstat 1 # r, b, si, so, bi, bo, us, sy, id, wa  
mpstat -P ALL 1 # per-CPU balance  
pidstat 1 # per-process CPU  
iostat -xz 1 # disk: %util, await, queue  
free -m # memory (look at "available")  
```
sar -n DEV 1 ; sar -n TCP,ETCP 1 # network throughput / retransmits  
```bash
top / htop # overview, sort by CPU (P) or memory (M)  
iotop ; iftop ; ss -s  
journalctl -p err -b ; tail /var/log/messages
```

| **Metric**           | **What it tells you**                                                                                                                                                                        |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| vmstat r             | Run queue: processes waiting for CPU. If consistently greater than the number of CPUs, the CPU is saturated.                                                                                 |
| vmstat b             | Processes blocked on I/O (D state).                                                                                                                                                          |
| vmstat si / so       | Swap in/out. Non-zero sustained values mean memory pressure.                                                                                                                                 |
| vmstat bi / bo       | Blocks read from / written to disk.                                                                                                                                                          |
| vmstat us / sy / wa  | User, system and I/O-wait CPU. High us/sy → run mpstat/pidstat; high wa → disk bottleneck.                                                                                                   |
| iostat %util / await | %util near 100% means saturated device (rule of thumb: sustained over 60–70% on single disks gets slow); await above \~20 ms on SSD/SAN is suspicious. svctm is deprecated in newer sysstat. |
| sar -n DEV           | rxkB/s, txkB/s, %ifutil – above \~80% utilization is a potential bottleneck.                                                                                                                 |
| strace -tp PID       | A loop of read(3, "", 0) = 0 shows a process spinning in a never-ending read loop.                                                                                                           |

### **Q74. How do you find the process using most CPU or memory?**

```bash
ps aux --sort=-%cpu | head -10  
ps aux --sort=-%mem | head -10  
top -o %MEM ; pidstat -u 1 ; pidstat -r 1  
```
ps -eo pid,ppid,stat,pcpu,pmem,cmd --sort=-pcpu \| head  
# CPU frequency: lscpu ; cat /proc/cpuinfo \| grep MHz ; cpupower frequency-info

### **Q75. Server is running out of memory and swapping heavily. What do you do?**

-   Identify top consumers (ps aux --sort=-%mem, smem), check dmesg \| grep -i oom for OOM-killer events and free -m "available".

-   Restart/tune leaking processes (JVM heap, DB buffers), reduce vm.swappiness if appropriate, add swap temporarily (see Q23), then add RAM or right-size the VM.

-   Clear page cache only for testing: sync; # DIAGNOSTIC ONLY: echo 3 > /proc/sys/vm/drop_caches – cache is normally harmless and is reclaimed automatically.

### **Q76. What are Linux process states? What is "D" state? How do you kill a zombie?**

| **State** | **Meaning**                                                                                                                                       |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| R         | Running or runnable (on the run queue)                                                                                                            |
| S         | Interruptible sleep (waiting for an event)                                                                                                        |
| D         | Uninterruptible sleep – usually waiting for disk/NFS I/O; cannot be killed; many D processes raise load average and point to storage/NFS problems |
| T         | Stopped (Ctrl+Z or tracing)                                                                                                                       |
| Z         | Zombie – process finished but the parent has not read its exit status                                                                             |

-   A zombie cannot be killed because it is already dead; it only occupies a process-table entry. Find the parent: ps -eo pid,ppid,stat,cmd \| awk '$3 \~ /Z/'.

-   Ask the parent to reap it: kill -s SIGCHLD \<PPID>. If that fails, restart/kill the parent (the zombie is then adopted by systemd and removed) – use sparingly.

-   High load average with low CPU usually means many processes in D state (I/O wait).

### **Q77. Real scenarios: disk filling, 502 Bad Gateway, new user restrictions, backups.**

-   **/home filling the root partition:** du -sh /home/\*, find /home -xdev -size +500M; confirm with the user before zipping/moving; long-term move home to a separate LV or use quotas.

-   **Web server hardening:** patch, firewalld, remove unused services, HTTPS/TLS, SELinux, fail2ban, WAF, least privilege.

-   **SSH brute force:** key-only auth, fail2ban, restrict source IPs, disable root login, change port as minor defence.

-   **Backup to remote server:** rsync -avz --delete /data/ backup@remote:/backup/ with SSH keys, in a cron job, with logging and alerts; test restores.

-   **User with no shell access:** useradd -s /sbin/nologin user.

-   **Disk quota:** add usrquota to fstab, remount, xfs_quota -x -c "limit bsoft=5g bhard=6g john" /data (XFS) or edquota/quotaon (ext4).

-   **502 Bad Gateway:** check upstream (PHP-FPM/app server) status and logs, socket/port reachability, timeouts, resource exhaustion, SELinux (httpd_can_network_connect).

-   **Shutdown after login:** not recommended; possible via a forced command in \~/.bash_profile for demo only.

# Part 10: Linux Concepts, RHEL Version Differences and Misc Topics

### **Q78. Linux vs Unix – key differences?**

**Say this:** "Unix is the original family of proprietary, vendor-specific operating systems (AIX, HP-UX, Solaris). Linux is a Unix-like, open-source kernel (GPL) combined with GNU tools into distributions such as RHEL."

-   **Licence/cost:** Linux is free/open source (RHEL is paid for support); Unix is mostly commercial and proprietary.

-   **Origin:** Linux is a Unix-like re-implementation (not a copy of Unix source) started by Linus Torvalds in 1991.

-   **Hardware:** Linux runs on many architectures (x86, ARM, IBM Z, POWER); commercial Unix is tied to vendor hardware.

-   **Default shell:** Linux uses Bash; classic Unix used Bourne/Korn/C shells.

-   **Updates:** Linux has fast community and vendor patching; Unix patching follows vendor schedules.

-   **Filesystems/tools:** XFS/ext4/Btrfs vs JFS/UFS/ZFS/VxFS; package managers rpm/dnf vs installp/pkgadd.

-   Note: it is incorrect to say Linux is "non-portable" or that Unix is "portable" – the reverse is generally true.

### **Q79. What is the difference between RHEL 6, RHEL 7 and RHEL 8?**

| **Area**            | **RHEL 6**                 | **RHEL 7**                                  | **RHEL 8**                                                |
|---------------------|----------------------------|---------------------------------------------|-----------------------------------------------------------|
| Kernel              | 2.6.32                     | 3.10                                        | 4.18                                                      |
| Init system         | SysV/Upstart, /etc/inittab | systemd                                     | systemd                                                   |
| Default FS          | ext4                       | XFS                                         | XFS                                                       |
| Package tool        | yum                        | yum (DNF-compatible later)                  | dnf (yum alias), AppStream modules                        |
| Bootloader          | GRUB legacy (grub.conf)    | GRUB2 (grub.cfg)                            | GRUB2, BLS (boot loader spec entries)                     |
| Network             | network service, ifcfg     | NetworkManager + ifcfg, ip                  | NetworkManager, nmcli; ifcfg deprecated                   |
| Firewall            | iptables                   | firewalld (iptables backend)                | firewalld with nftables backend                           |
| Time sync           | ntpd                       | chronyd or ntpd                             | chronyd only                                              |
| Hostname            | /etc/sysconfig/network     | hostnamectl                                 | hostnamectl                                               |
| Python              | 2.6                        | 2.7                                         | 3.6 (platform-python), no default python                  |
| Cockpit web console | No                         | Optional                                    | Yes (port 9090)                                           |
| Containers          | No                         | Docker                                      | Podman/Buildah/Skopeo (Docker removed)                    |
| Support status      | End of life (ELS only)     | Maintenance ended June 2024 (ELS available) | Full/maintenance support; 8.10 is the final minor release |

Be ready to say you worked with all three and what you changed when migrating: init scripts → unit files, ntp → chrony, iptables rules → firewalld, ifcfg → nmcli, python scripts updated for Python 3.

### **Q80. What is the nameless (empty) directory at the top of the file system?**

The root directory / is the nameless base of the Linux directory tree – every file, directory, device and mounted filesystem attaches below it. Know FHS: /etc config, /var variable data/logs, /usr programs, /home, /boot, /proc and /sys (virtual), /dev, /tmp, /opt.

### **Q81. How do you clear the cache on Linux?**

sync ; echo 1 \> /proc/sys/vm/drop_caches # page cache  
```bash
echo 2 > /proc/sys/vm/drop_caches # dentries and inodes  
# DIAGNOSTIC ONLY: echo 3 > /proc/sys/vm/drop_caches # both  
free -m
```

Say that this is rarely needed in production: Linux uses free memory for cache and releases it when needed; look at the "available" column rather than "free".

### **Q82. Which tools do you use for hardware information?**

-   dmidecode (BIOS, serial number, memory slots – dmidecode -t system, -t memory), lscpu, lsblk, lspci, lsusb, lshw, dmesg, fdisk -l / parted -l, smartctl -a /dev/sda (disk health).

-   Check disk partition and size with lsblk; manage partitions with fdisk (MBR) and gdisk/parted (GPT).

### **Q83. Important archiving, copy and transfer commands?**

tar -czvf backup.tar.gz /data # create  
tar -xzvf backup.tar.gz -C /restore # extract to different directory  
tar -tvf backup.tar.gz # list  
```bash
rsync -avz --progress /src/ user@host:/dest/  
rsync -avz --delete --exclude='*.log' /src/ /dest/  
scp -P 22 file user@host:/tmp/  
dd if=/dev/zero of=/tmp/test bs=1M count=100 # test I/O (careful!)
```

### **Q84. What are kernel crash dumps (kdump) and how do you configure them?**

```bash
dnf install kexec-tools  
```
# /etc/kdump.conf: path /var/crash  
```bash
grubby --update-kernel=ALL --args="crashkernel=auto" # or crashkernel=256M  
systemctl enable --now kdump ; kdumpctl status  
# DESTRUCTIVE CRASH TEST - do not run on production:
# echo c > /proc/sysrq-trigger  
```
crash /usr/lib/debug/lib/modules/$(uname -r)/vmlinux /var/crash/\<dir>/vmcore

Reasons for panic and analysis: collect vmcore, vmcore-dmesg.txt and open a Red Hat support case with an sosreport.

### **Q85. What is sosreport and why is it used?**

```bash
sos report (package sos) collects configuration, logs and diagnostics into a tarball for Red Hat support: sos report --batch, output in /var/tmp. In rescue mode it can be generated from the chroot.
```

### **Q86. Have you migrated VMs from vCenter? What if a new disk option is greyed out?**

-   Migration: vMotion/Storage vMotion for live moves, OVF export/import, Cross-vCenter migration, VMware HCX; check VMware Tools/open-vm-tools, NIC naming and MAC changes, fstab/UUIDs.

-   "Add disk" greyed out: VM has snapshots (consolidate/delete), VM is powered on and hot-add not supported, maximum SCSI/disk limit reached, insufficient datastore space or permissions, linked to a template, VM in a locked/vMotion state, or the user lacks the privilege.

-   After adding: rescan SCSI, then partition/PV/VG/LV as in Part 2.

# Part 11 (Added): RAID – Concepts, Software RAID and Real-Time Scenarios

## 11.1 RAID basics

### **Q87. What are the RAID levels and when do you use each?**

| **RAID**                   | **Min disks** | **Usable capacity** | **Fault tolerance**                                     | **Notes / use case**                                                                           |
|----------------------------|---------------|---------------------|---------------------------------------------------------|------------------------------------------------------------------------------------------------|
| 0 (stripe)                 | 2             | 100%                | None                                                    | Performance, temp/scratch data only. One disk lost = all data lost.                            |
| 1 (mirror)                 | 2             | 50%                 | 1 disk per mirror                                       | OS/boot disks, small critical data. Good read performance.                                     |
| 5 (stripe + single parity) | 3             | (N-1)/N             | 1 disk                                                  | Read-heavy workloads; slow rebuilds on large disks; risk of second failure/URE during rebuild. |
| 6 (double parity)          | 4             | (N-2)/N             | 2 disks                                                 | Large capacity arrays, archives; write penalty higher.                                         |
| 10 (1+0)                   | 4             | 50%                 | 1 per mirror pair (up to N/2 if each in different pair) | Databases and high-I/O workloads; best performance + redundancy.                               |
| 50 / 60                    | 6 / 8         | Varies              | 1 or 2 per span                                         | Large arrays on hardware controllers.                                                          |

-   **Hardware RAID** – controller card (Dell PERC, HPE Smart Array): own CPU/cache with battery/flash backup (BBU/FBWC); OS sees a logical disk. Preferred on physical production servers for OS and database volumes.

-   **Software RAID** – Linux mdadm / md driver; no controller needed; good for simple mirroring (/boot, OS), SAN-less setups. Uses CPU but modern servers cope easily.

-   **Fake/BIOS RAID** – avoid; handled by drivers, no real benefit.

-   **Hot spare** – standby disk that automatically replaces a failed member. **Global** vs **dedicated** hot spare.

-   **Write policy:** write-back (needs BBU) vs write-through; **read-ahead**; **stripe size**; **patrol read** and **consistency check** to find bad sectors early.

### **Q88. How do you check RAID status on Linux?**

# Software RAID  
cat /proc/mdstat  
```bash
mdadm --detail /dev/md0  
mdadm --examine /dev/sdb1  
```
# Hardware RAID  
```bash
lspci | grep -i raid  
storcli64 /c0 show ; storcli64 /c0/vall show # Dell PERC / Broadcom  
perccli64 /c0 show # Dell PERC  
omreport storage vdisk ; omreport storage pdisk controller=0 # Dell OpenManage  
ssacli ctrl all show config ; ssacli ctrl slot=0 pd all show status # HPE Smart Array  
```
# Disk health  
```bash
smartctl -a /dev/sda  
```
dmesg -T \| grep -iE "error\|fail\|ata\|sd\[a-z\]"  
```bash
journalctl -k | grep -i md
```

### **Q89. How do you configure software RAID (mdadm) on RHEL 8?**

```bash
dnf install mdadm  
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc # RAID 1  
mdadm --create /dev/md1 --level=5 --raid-devices=3 --spare-devices=1 /dev/sd[d-g]  
```
cat /proc/mdstat ; mdadm --detail /dev/md0  
```bash
mkfs.xfs /dev/md0 ; mkdir /raid ; mount /dev/md0 /raid  
mdadm --detail --scan >> /etc/mdadm.conf # persist the array  
dracut -f # update initramfs if used for boot  
echo "UUID=<uuid> /raid xfs defaults 0 0" >> /etc/fstab
```

### **Q90. Scenario: a disk failed in a software RAID 1/5 array. How do you replace it?**

**Say this:** "I confirm which member failed, mark it failed and remove it, replace the disk, copy the partition table, add the new disk and monitor the rebuild."

cat /proc/mdstat # \[U\_\] indicates a missing member  
```bash
mdadm --detail /dev/md0  
mdadm /dev/md0 --fail /dev/sdb1 --remove /dev/sdb1 # if not already failed  
```
# Physically replace the disk (hot-swap) ; identify: smartctl -i /dev/sdb ; ledctl locate=/dev/sdb  
sfdisk -d /dev/sda \| sfdisk /dev/sdb # MBR; GPT: sgdisk -R=/dev/sdb /dev/sda ; sgdisk -G /dev/sdb  
```bash
mdadm /dev/md0 --add /dev/sdb1  
```
watch cat /proc/mdstat # rebuild progress  
```bash
mdadm --detail /dev/md0 # State: clean, all devices active  
grub2-install /dev/sdb # if the disk contains the bootloader (BIOS), or copy the EFI partition
```

-   Set speed limits when needed: /proc/sys/dev/raid/speed_limit_min/max.

-   Email alerts: MAILADDR root in /etc/mdadm.conf and systemctl enable --now mdmonitor.

-   If the array will not assemble: mdadm --assemble --scan or # DATA-LOSS RISK: specialist recovery only: mdadm --assemble --force /dev/md0 /dev/sd\[bc\]1.

-   Expand: replace disks with larger ones one by one, mdadm --grow /dev/md0 --size=max, then pvresize/xfs_growfs.

### **Q91. RAID 5 with a failed disk – what risks do you mention?**

-   The array is degraded; a second failure (or unrecoverable read error) during rebuild means data loss, and rebuild time on multi-TB disks is long and I/O-intensive.

-   Action: confirm a good backup exists, replace the disk immediately, avoid heavy jobs during rebuild, check other disks' SMART data, and consider RAID 6 / RAID 10 for large disks.

-   RAID is **not** a backup.

## 11.2 Replacing a failed hard drive on physical Dell / HPE servers

### **Q92. Walk me through how you replace a failed disk in a physical Dell PowerEdge or HPE ProLiant server.**

**Say this:** "I never pull a disk until I have confirmed the array state and the exact slot. For hot-swap drives in a redundant RAID I identify the drive with the blink LED, replace it with an identical-spec drive, and monitor the automatic rebuild until the virtual disk is Optimal. I raise a hardware case for the replacement part and return the faulty one."

| **Step**          | **Action**                                                                                                                                                                                                                              |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1\. Detect        | Alert from monitoring, iDRAC / iLO event log, OMSA/SNMP trap, amber LED on the drive, or dmesg//var/log/messages I/O errors. Open or link an incident/change record.                                                                    |
| 2\. Assess        | Check array state is Degraded (not Failed), whether a hot spare already started rebuilding, and that a **current backup** exists. Confirm no second drive is in "Predictive Failure".                                                   |
| 3\. Identify slot | Use CLI/iDRAC/iLO to get Enclosure:Slot of the failed drive and turn on the locate LED so the data-centre engineer pulls the right drive.                                                                                               |
| 4\. Get the part  | Raise a support case with Dell/HPE (service tag / serial number, drive part number). Replacement must match type (SAS/SATA/NVMe), capacity (equal or larger), speed (RPM) and sector size (512e/4Kn). Check firmware level.             |
| 5\. Replace       | Release the carrier latch, pull the failed drive, wait about 30 seconds, insert the new drive in the **same slot** and latch it. Avoid touching two drives at once. For non-hot-swap or non-redundant configurations schedule downtime. |
| 6\. Rebuild       | The controller starts rebuild/copyback automatically (hot spare → copyback). If the new drive shows as "Foreign" or "Unconfigured Good", clear or import foreign config and add it as the replacement or a hot spare.                   |
| 7\. Verify        | Virtual disk status Optimal, physical disks Online, LEDs normal, no new errors in logs; set patrol read/consistency check as required. If the disk holds the OS and you use software RAID, follow Q90.                                  |
| 8\. Close         | Update the CMDB/ticket, return the faulty disk (RMA/DMR) as per vendor instructions, and wipe/destroy according to data-security policy if the failed disk is not returned.                                                             |

**Dell (PERC) commands:**

```bash
perccli64 /c0 show # controller, VD and PD summary  
perccli64 /c0/vall show ; perccli64 /c0/eall/sall show # virtual and physical drives  
perccli64 /c0/e32/s2 start locate # blink the LED (stop locate to turn off)  
perccli64 /c0/fall show # foreign configuration  
# Never bulk-import/clear foreign RAID configuration without controller/array verification:
# perccli64 /c0/fall import  
perccli64 /c0/e32/s2 show rebuild # rebuild progress  
perccli64 /c0/e32/s2 insert dg=0 array=0 row=0 # manual replace-missing if not auto  
perccli64 /c0/e32/s3 add hotsparedrive dgs=0 # create a dedicated hot spare  
omreport storage pdisk controller=0 # OpenManage view
```

**HPE (Smart Array) commands:**

```bash
ssacli ctrl all show config # controllers, arrays, logical and physical drives  
ssacli ctrl slot=0 pd all show status # find "Failed" / "Predictive Failure"  
ssacli ctrl slot=0 pd 1I:1:3 modify led=on # locate (led=off to stop)  
ssacli ctrl slot=0 ld all show status # logical drive status: Recovering/OK  
ssacli ctrl slot=0 ld 1 show # rebuild percentage  
ssacli ctrl slot=0 array A add spares=1I:1:5 # assign a spare  
ssacli ctrl slot=0 array A add drives=1I:1:6 # (for expansion; not for replacement)
```

-   **iDRAC / iLO web UI:** Storage → Physical disks / Logical disks show state, rebuild progress and LED blink. Use the remote console and virtual media for OS work.

-   **Dell tip:** PERC can show "Foreign" when a used disk is inserted – clear it only if it is a new/unneeded disk; never clear foreign config on a disk that belongs to a different array you need.

-   **HPE tip:** Smart Array rebuilds automatically after replacement; Smart Storage Administrator (SSA/ssacli) is the tool; collect an Active Health System (AHS) log for HPE support.

-   Do not remove a healthy drive while an array is degraded – on RAID 5/6 this can destroy the volume.

-   Replace a **Predictive Failure** disk proactively (during a window) even if the array is still Optimal.

-   Use ESD precautions and keep spare disks of the same model onsite for critical servers.

## 11.3 Real-time RAID and disk interview scenarios

### **Q93. Scenario: Monitoring shows "Virtual Disk Degraded" on a production database server (RAID 5). What do you do?**

-   Confirm via perccli64/ssacli which physical disk failed and that the rest are healthy; check if a hot spare is rebuilding.

-   Inform the application/DB team of the performance risk, ensure a recent backup, and **do not** reboot or run heavy jobs.

-   Raise the hardware case, replace the disk (Q92), watch rebuild, then run a consistency check.

-   Post-incident: add hot spare, review SMART/predictive alerts, consider RAID 10 for DB volumes.

### **Q94. Scenario: Two disks fail in RAID 5. What now?**

-   The virtual disk is Offline/Failed; data is not accessible. Stop the application to avoid further damage; **do not** initialise or clear configuration.

-   Check if one disk only "failed" transiently (cable/backplane/slot issue): reseat, check foreign configuration and try to import or mark the disk "Online" per vendor guidance – last resort and risky.

-   Otherwise recreate the array and **restore from backup** or snapshot; for software RAID try # DATA-LOSS RISK: specialist recovery only: mdadm --assemble --force followed by an immediate backup.

-   Lesson to mention: RAID is not a backup; use RAID 6/10, hot spares and tested restores.

### **Q95. Scenario: You pulled the wrong disk from a degraded array. What do you do?**

-   Re-insert it immediately (same slot). Controllers often mark it Foreign/Out of sync – import foreign config rather than clearing it; the array should come back to its previous degraded state.

-   Do not remove another disk; verify the failed disk by LED and serial number, then proceed. Prevention: always blink the LED and confirm the slot ID/serial from CLI before pulling.

### **Q96. Scenario: The new disk is inserted but the rebuild does not start.**

-   Check that the disk is detected, not "Foreign" and not marked failed; ensure capacity is not smaller than the old one; check for a different sector size; disk may be a previously used drive with old RAID metadata.

-   Clear foreign/old metadata (fall delete on PERC) or format; set it as a global/dedicated hot spare or perform "replace member" so the rebuild starts; check firmware and controller logs.

-   Software RAID: add with mdadm --add after copying the partition table (Q90).

### **Q97. Scenario: Performance is slow after the controller battery failed.**

-   When the BBU/FBWC (cache battery) fails, controllers switch write-back to write-through, causing high write latency.

-   Replace the battery/capacitor and verify the cache policy: perccli64 /c0/vall show all \| grep -i cache; ssacli ctrl slot=0 show detail \| grep -i cache.

-   Temporary "force write-back" without battery is risky – only with business approval and UPS in place.

### **Q98. Scenario: Server has software RAID 1 for the OS and one disk failed. Will it still boot?**

-   Yes, if the bootloader is installed on both disks (BIOS) or the EFI partition is mirrored/duplicated. After replacing, copy partition table, mdadm --add, then reinstall GRUB on the new disk (grub2-install /dev/sdb) and sync the ESP.

-   Verify with lsblk, cat /proc/mdstat and a test reboot in a maintenance window.

### **Q99. How do you expand storage when using hardware RAID?**

-   Add disks and use the controller utility to **Online Capacity Expansion** (reconfigure the virtual disk) or create a new virtual disk; rescan the SCSI bus on Linux (echo 1 > /sys/class/block/sdX/device/rescan), then pvresize → lvextend -r (Part 2).

-   Prefer a new virtual disk + vgextend for lower risk on production arrays.

### **Q100. How do you monitor disk and RAID health proactively?**

-   SMART (smartd, smartctl -H), vendor agents/iDRAC/iLO alerts, SNMP/Nagios/Zabbix/Prometheus node exporter and mdmonitor email alerts.

-   Regular patrol read and consistency check, firmware updates, spare-disk inventory, documented replacement runbook.

# Part 12 (Added): Red Hat Satellite – Interview Questions and Answers

### **Q101. What is Red Hat Satellite and why do enterprises use it?**

**Say this:** "Satellite is Red Hat's lifecycle management platform for RHEL. It syncs content from the Red Hat CDN, lets me control exactly which packages and errata reach each environment, and gives me patching, provisioning, subscription and compliance management from one place."

-   Capabilities: content management (RPM, container, ISO, files), patch/errata management, provisioning (PXE/kickstart, VMware, cloud), subscription management, configuration management (Ansible roles, Puppet), remote execution, compliance (OpenSCAP), reporting.

-   Benefits: air-gapped/low-bandwidth servers use a local mirror instead of the internet, consistent and tested patch levels across Dev/Test/Prod, audit trail.

### **Q102. What are the main components/architecture of Satellite 6?**

| **Component**             | **Role**                                                                            |
|---------------------------|-------------------------------------------------------------------------------------|
| Foreman                   | Lifecycle/host management, provisioning, web UI and API                             |
| Katello                   | Content and subscription management plug-in for Foreman                             |
| Pulp                      | Stores and syncs repository content (RPMs, containers, etc.)                        |
| Candlepin                 | Subscription and entitlement service; handles the manifest and certificates         |
| Smart Proxy / Capsule     | Remote services (content, DNS, DHCP, TFTP, remote execution) for locations/networks |
| Dynflow / Foreman Tasks   | Task orchestration (sync, publish, promote)                                         |
| Ansible / Puppet          | Configuration management integration                                                |
| PostgreSQL + Qpid/Artemis | Databases and messaging (Satellite internal)                                        |

### **Q103. Explain the key Satellite objects: Organization, Location, Product, Repository, Content View, Lifecycle Environment, Activation Key, Host Collection.**

-   **Organization / Location:** logical separation of content and subscriptions (org) and of physical/network placement (location).

-   **Subscription manifest:** file exported from the Red Hat Customer Portal/Hybrid Cloud Console and imported into the Satellite org to give entitlement to Red Hat content.

-   **Product / Repository:** a Product groups repositories (e.g. "Red Hat Enterprise Linux for x86_64" with BaseOS and AppStream RPMs). Custom products hold your own RPMs.

-   **Library:** the starting lifecycle environment where synced content lands.

-   **Lifecycle Environment (LCE):** stage in a promotion path, e.g. Library → Dev → QA → Prod.

-   **Content View (CV):** a curated, versioned snapshot of selected repositories (with filters). Publish creates a new version; promote moves a version into an LCE. **Composite CV** combines several CVs (for example OS + application).

-   **Activation Key:** pre-defines subscription, lifecycle environment, content view, repositories and host collection for registering hosts consistently.

-   **Host Collection:** a static group of hosts for bulk operations (apply errata, run commands).

-   **Sync Plan:** schedule for repository sync (e.g. nightly).

### **Q104. Describe the patching workflow with Satellite for RHEL 8 servers.**

**Say this:** "Satellite syncs on a schedule; I publish a new content view version, promote to Dev, test, then to QA and finally Prod on the change window. Hosts only see the content in their lifecycle environment, so Prod does not get untested patches."

# On Satellite (hammer CLI)  
```bash
hammer repository synchronize --product "Red Hat Enterprise Linux for x86_64" --name "Red Hat Enterprise Linux 8 for x86_64 - BaseOS RPMs 8" --organization "MyOrg"  
hammer content-view publish --name "CV-RHEL8" --organization "MyOrg"  
hammer content-view version promote --content-view "CV-RHEL8" --to-lifecycle-environment "Dev" --organization "MyOrg"  
hammer content-view version list --content-view "CV-RHEL8"  
hammer host list ; hammer host errata list --host server01  
hammer job-invocation create --job-template "Run Command - Script Default" --inputs command="dnf -y update" --search-query "host_collection = Prod-Web"
```

-   Apply errata from the UI: Content → Errata → select errata → apply to hosts / host collection, or Hosts → Content Hosts → Errata. Remote execution (REX) installs them via SSH.

-   **Incremental update** of a content view lets you push a single urgent errata (e.g. a critical RHSA) without publishing the full new version.

-   Errata types: **RHSA** (security), **RHBA** (bug fix), **RHEA** (enhancement). Filter by severity/date in content view filters.

-   On the client: dnf updateinfo list, dnf update --security, dnf needs-restarting -r.

### **Q105. How do you register a RHEL 8 host to Satellite?**

# 1) Install the Satellite CA (consumer) package from the Satellite/Capsule  
```bash
dnf install -y http://satellite.example.com/pub/katello-ca-consumer-latest.noarch.rpm  
```
# or use the Global Registration template (Hosts \> Register Host in Satellite 6.9+), which generates a curl command with an activation key  
```bash
curl -fsS 'https://satellite.example.com/register?activation_keys=AK-RHEL8-Prod&location_id=2&organization_id=1&update_packages=false' -H 'Authorization: Bearer <token>' | bash  
```
# 2) Manual registration  
```bash
subscription-manager register --org="MyOrg" --activationkey="AK-RHEL8-Prod"  
subscription-manager status ; subscription-manager repos --list-enabled  
dnf clean all ; dnf repolist  
```
# Install client tooling (katello-host-tools) and check remote execution SSH key

-   Registering through an activation key gives the correct LCE, content view and subscription automatically; the host then gets /etc/yum.repos.d/redhat.repo pointing to Satellite.

-   Move a host to another environment/CV: subscription-manager environments --set=Prod/CV-RHEL8 or via the UI/hammer.

-   Unregister / re-register: subscription-manager unregister, subscription-manager clean, then register again (use --force if needed).

-   Old bootstrap and katello-agent (goferd) are deprecated/removed in newer Satellite versions; use remote execution and katello-host-tools for errata/package reporting.

### **Q106. Client cannot register or gets "yum update shows no updates" even though Satellite has new patches. How do you troubleshoot?**

-   **Content path:** was the CV version **published and promoted** to the host's LCE? Newly synced content stays in Library until the CV is published. Check which CV/LCE the host uses: subscription-manager identity, subscription-manager environments.

-   **Client side:** subscription-manager status, subscription-manager refresh, subscription-manager repos --list (repo enabled?), dnf clean all && dnf repolist, dnf --refresh check-update, /var/log/rhsm/rhsm.log, exclusions in dnf.conf, version locks.

-   **Connectivity:** curl -I https://satellite.example.com/pulp/content, DNS, firewall (443/80, 8000, 8140 for Puppet, 5647 for goferd on older versions), proxy, time sync (certificates are time-sensitive).

-   **Certificates:** expired Satellite/CA or consumer certificate – re-install the CA RPM, subscription-manager clean and re-register; check content host certificate in /etc/pki/consumer.

-   **Subscriptions:** insufficient entitlements, host not attached to a subscription, repository not enabled in the activation key (content override).

-   **Server side:** hammer ping, satellite-maintain service status, foreman-maintain health check, disk space under /var/lib/pulp and /var/lib/pgsql, /var/log/foreman/production.log, /var/log/messages, tasks in Monitor → Tasks.

### **Q107. What is a Capsule Server and why use it?**

-   Capsule extends Satellite services to remote sites/networks: it caches content (lifecycle environments are assigned to it), proxies registration and provisioning (DHCP, DNS, TFTP) and remote execution.

-   Benefits: reduces WAN bandwidth, improves scalability and latency, isolates network zones/DMZ.

-   Sync a Capsule after promotion: hammer capsule content synchronize --name capsule01 (or from the UI); check hammer capsule list.

### **Q108. What are the common Satellite maintenance commands and best practices?**

```bash
satellite-maintain health check # RHEL 7/8 Satellite 6.8+; older: foreman-maintain  
satellite-maintain service status ; satellite-maintain service restart  
satellite-maintain backup offline /backup/sat # also online backups  
satellite-maintain upgrade check --target-version 6.x  
satellite-installer --scenario satellite --help  
hammer ping ; hammer --version  
df -h /var/lib/pulp /var/lib/pgsql # plan for hundreds of GB of content
```

-   Back up before upgrades; upgrade Satellite one minor at a time (z-streams are quick) and keep Capsules at the same version or within supported range.

-   Clean up old content view versions regularly, use sync plans off-peak, set download policy (on_demand saves disk space, immediate downloads all RPMs).

-   Keep time synchronized, valid manifest and certificates, monitor disk space, and document promotion paths and naming (CV-RHEL8-Base, AK-RHEL8-Prod).

### **Q109. Difference between Satellite 5 and Satellite 6? And Satellite vs Red Hat Insights?**

-   **Satellite 5** (Spacewalk-based, Perl/Java, channels, "rhn" tooling, end of life) used channels and clients registered with rhnreg_ks. **Satellite 6** (Foreman + Katello + Pulp + Candlepin) uses products, repositories, content views and lifecycle environments; clients use subscription-manager.

-   **Insights** is a Red Hat SaaS service that analyses systems for vulnerabilities, configuration drift and advisories and integrates with Satellite (cloud connector); it does not host content. Satellite hosts content and controls what gets installed.

### **Q110. Can Satellite provision a new RHEL 8 server?**

-   Yes: define Operating System, Installation Media (kickstart repo synced as BaseOS/AppStream), Partition Table, Provisioning Templates (Kickstart default), Subnet/Domain, Host Group, and Compute Resource (VMware vCenter). Then create a host (UI/hammer) – PXE or image-based – and it registers automatically with the activation key and Ansible roles/Puppet classes.

-   Hammer example: hammer host create --name web01 --hostgroup HG-RHEL8 --compute-resource vCenter --provision-method build.

# Part 13: Rapid-Fire Questions (one-line answers)

Use these as a last-minute revision list; detailed answers are in the earlier parts.

| **Question**                                            | **Short answer (RHEL 8)**                                                                                                                                                                                                            |
|---------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| What does quiet do on the kernel line? What if removed? | Suppresses most kernel boot messages; removing it shows full boot messages – useful for troubleshooting (with rhgb removed too).                                                                                                     |
| Where does kdump get the vmcore from?                   | The crash (capture) kernel in reserved memory (crashkernel=) copies the crashed kernel's memory to /var/crash (or NFS/SSH target) defined in /etc/kdump.conf.                                                                        |
| How to check network drops between two servers?         | mtr -rwc 100 host, ping -c 100, ip -s link, ethtool -S, netstat -s \| grep retrans, tcpdump on both ends.                                                                                                                            |
| How to check RAID status?                               | cat /proc/mdstat, mdadm --detail; hardware: perccli64, ssacli, omreport.                                                                                                                                                             |
| What is the "D" state?                                  | Uninterruptible sleep, normally waiting for disk/NFS I/O; cannot be killed.                                                                                                                                                          |
| What are si/so and bi/bo in vmstat?                     | si/so = swap-in/swap-out per second; bi/bo = blocks read from/written to block devices.                                                                                                                                              |
| What is the Watchdog daemon?                            | Monitors the system; if it stops responding, a hardware/software watchdog resets the server. Config in /etc/watchdog.conf; softdog or iTCO_wdt module.                                                                               |
| Storage team gave a new LUN – how do you use it?        | Rescan SCSI hosts, check multipath -ll, pvcreate → vgcreate/vgextend → lvcreate → mkfs.xfs → mount and add to fstab.                                                                                                                 |
| Check RPM dependencies / upgrade a package?             | rpm -qpR file.rpm or rpm -qR pkg; upgrade with rpm -Uvh (or dnf upgrade pkg).                                                                                                                                                        |
| What is LDAP and how does it work?                      | Lightweight Directory Access Protocol (389/636) – central directory for users/groups/hosts. Linux clients use SSSD (sssd.conf, authselect, realm join for AD/IdM); flow: client → NSS/PAM → SSSD → LDAP bind/search → cached result. |
| Explain permission levels                               | User/Group/Other with r(4) w(2) x(1); chmod 750 file, chown user:group file; plus ACLs and special bits.                                                                                                                             |
| Give a normal user access to /sbin commands             | Use sudo with specific commands in /etc/sudoers.d/, not by changing the PATH or permissions.                                                                                                                                         |
| Force a shutdown right after a user logs in?            | Possible only with a forced command (not recommended); the proper answer is to restrict the account with nologin/chage -E 0 or PAM.                                                                                                  |
| Check Ethernet hardware details?                        | ethtool eth0, ethtool -i, lspci \| grep -i eth, lshw -class network.                                                                                                                                                                 |
| Check CPU frequency for a process?                      | CPU frequency is per core: lscpu, cpupower frequency-info, turbostat; find the core a process uses with ps -o psr -p PID or taskset -cp PID.                                                                                         |
| Change RX ring value for a NIC?                         | ethtool -g ens192 to view, ethtool -G ens192 rx 4096 to set (make persistent via NetworkManager dispatcher or udev).                                                                                                                 |
| MAC address of a bond?                                  | ip link show bond0 or cat /proc/net/bonding/bond0 (the bond uses the MAC of the first slave unless fail_over_mac is set).                                                                                                            |
| Backup / rebuild MBR?                                   | dd if=/dev/sda of=mbr.bak bs=512 count=1; rebuild with grub2-install /dev/sda from rescue mode.                                                                                                                                      |
| Use of lvscan?                                          | Scans all disks for logical volumes and lists them with status ACTIVE/inactive; related: pvscan, vgscan.                                                                                                                             |
| Which files are appended when a user logs in?           | /var/log/secure, /var/log/lastlog, /var/log/wtmp, /var/run/utmp (and /var/log/audit/audit.log).                                                                                                                                      |
| What is root squash?                                    | NFS maps client root to the anonymous user so remote root has no root privileges on the export (default root_squash).                                                                                                                |
| Upgrade RHEL 6 to RHEL 7?                               | Use Preupgrade Assistant (preupg) and Red Hat Upgrade Tool (redhat-upgrade-tool) for supported in-place upgrade, or rebuild/migrate; then 7 to 8 with Leapp.                                                                         |
| Default login shell for all new users?                  | useradd -D -s /bin/bash (stored in /etc/default/useradd).                                                                                                                                                                            |
| Difference between ntp and chronyd?                     | Chrony is the RHEL 8 default (ntpd removed); faster sync, better for VMs/intermittent links.                                                                                                                                         |

# Part 14 (Added): Senior-Level Real-Time Scenarios for 10+ Years Experience

Senior interviews test **method, judgement and risk handling**, not command recall. Each scenario below follows the same pattern: **Symptom → Investigate → Likely causes → Fix → Prevent**. Terminal outputs are **illustrative samples** of what you should expect to see; host names, IPs and numbers are examples.

**Say this:** "I do not guess. I isolate the failing component with read-only commands first, apply the least invasive fix, verify, and then close the gap with monitoring or automation so it does not recur."

## 14.1 Storage and NFS scenarios

### **S1. df -h hangs on a server that has hundreds of NFS shares mounted. How do you find the faulty NFS mount, what could be the reason and how do you fix it?**

**Say this:** "df calls statfs() on every mount, so one unresponsive NFS server blocks the whole command. I never keep retrying plain df -h; I avoid touching NFS, list the mounts from the kernel, and test each mount with a timeout to find the one that hangs."

**Step 1 – Confirm it is NFS and not local disk (safe commands that do not hit the NFS servers):**

```bash
df -hl # local filesystems only  
df -h -x nfs -x nfs4 # exclude NFS types  
```
findmnt -t nfs,nfs4 \| wc -l # how many NFS mounts?  
ps -eo pid,stat,wchan:30,cmd \| grep -E " D" # processes stuck in D state  
# Typical result (the hung df shows up in D state, waiting in an NFS call):  
PID STAT WCHAN CMD  
23144 D nfs_wait_bit_killable df -h  
23410 D rpc_wait_bit_killable ls /apps/app042

**Step 2 – Find which mount hangs, with a timeout so your own shell does not hang:**

```bash
for m in $(findmnt -rn -t nfs,nfs4 -o TARGET); do  
if timeout 5 stat -t "$m" >/dev/null 2>&1; then echo "OK $m";  
else echo "HUNG $m ($(findmnt -rn -o SOURCE "$m"))"; fi  
done 2>&1 | grep HUNG  
```
  
# Sample output  
HUNG /apps/app042 (nfs07.example.com:/export/app042)  
HUNG /apps/app043 (nfs07.example.com:/export/app043)

-   Several hung mounts pointing to the **same NFS server** means a server-side or network problem, not an individual export.

-   Alternative without touching mounts: cat /proc/mounts \| grep nfs and mountstats /apps/app042; kernel messages: dmesg -T \| grep -i nfs.

-   Sample kernel message: nfs: server nfs07.example.com not responding, still trying (hard mount) or timed out (soft mount).

-   Trace who is blocked: strace -f -tt df -h 2>&1 \| tail – the last statfs("/apps/app042"... call is the culprit; or echo w > /proc/sysrq-trigger; dmesg \| tail -50 to dump blocked tasks.

**Step 3 – Check the NFS server and network path from the client:**

```bash
ping -c3 nfs07.example.com  
showmount -e nfs07.example.com # RPC reachable?  
rpcinfo -p nfs07.example.com | head # portmapper/nfs/mountd registered?  
```
nc -zv nfs07.example.com 2049 # NFS TCP port  
traceroute -T -p 2049 nfs07.example.com # firewall/routing  
mtr -rwc 50 nfs07.example.com  
```bash
nfsstat -rc # retrans growing = network/server trouble  
```
  
# Sample output  
Client rpc stats:  
calls retrans authrefrsh  
4829211 18733 4829211

**Likely reasons:**

-   NFS server down, hung, overloaded, or rebooting; the NFS service (nfs-server) or a backend filesystem on the server is hung (check dmesg and iostat -x on the **server**).

-   Network problem: switch/firewall change, MTU mismatch, bonding flap, asymmetric routing, DNS change for the server name.

-   Export removed or renamed, server IP changed, stale file handle after the export filesystem was recreated.

-   Client side: too few nfsd threads on the server, exhausted privileged ports or conntrack table, mount using hard without timeo/retrans tuning.

-   Locking issue (lockd/statd down) with NFSv3, or a Kerberos ticket/keytab expiry for sec=krb5 mounts.

**Fix – restore service first, then clean up:**

# 1) Fix the server/network cause (restart nfs-server, repair the backend FS, correct firewall/route).  
# 2) If the server is gone for a long time, release the blocked client:  
```bash
fuser -vm /apps/app042 # who uses it (may itself hang; use lsof -b)  
umount -f /apps/app042 # force unmount  
umount -l /apps/app042 # lazy unmount (detaches immediately, cleans up later)  
```
# Kill D-state processes only if they respond; otherwise they clear after umount/server recovery  
```bash
mount -a -t nfs4 ; findmnt /apps/app042 # remount after the server is back  
```
  
# If the client RPC layer is wedged  
```bash
# Avoid restarting NFS client targets with active mounts; resolve server/network first
```

**Warning:** Do not run umount -f or -l blindly on a share with applications writing to it: pending writes can be lost. Coordinate with the application team, and prefer fixing the server.

**Prevent (this is what separates 10+ years answers):**

-   Use **autofs** for hundreds of shares so only active mounts exist; set --timeout=300.

-   Mount options: hard,timeo=600,retrans=2,\_netdev,nofail for data and soft,timeo=100,retrans=3 only for non-critical read-only data; use bg for boot-time mounts.

-   Monitor each mount with a timed stat check (Nagios/Zabbix/Prometheus) so you see **which** mount breaks before users run df.

-   Teach users and scripts to use df -hl, df -h -x nfs or df -hT /path for a single path.

-   Server side: enough nfsd threads (/etc/nfs.conf threads=32+), redundant network paths, HA NFS (pacemaker/NAS cluster).

### **S2. A filesystem suddenly became read-only on a production server. What do you do?**

#### Variant A: XFS filesystem becomes unavailable or shuts down after I/O errors
1. Preserve logs, check SAN/multipath or local disk errors, and stop writers.
2. Repair storage first. Unmount XFS and run `xfs_repair -n` before considering an actual repair.

```bash
journalctl -k -p err --no-pager
findmnt -no SOURCE,FSTYPE,OPTIONS /data
multipath -ll  # SAN-backed host only
umount /data
xfs_repair -n /dev/mapper/datavg-datalv  # example
```

#### Variant B: ext4 remounts read-only after errors
1. Check `EXT4-fs` errors, the disk path and `errors=remount-ro` behavior.
2. Unmount, run `e2fsck -fn`, and perform repairs only after backup/approval.

```bash
journalctl -k --no-pager | grep -i ext4
findmnt -no SOURCE,FSTYPE,OPTIONS /data
umount /data
e2fsck -fn /dev/sdb1  # example
```

#### Variant C: Root filesystem affected
Do not attempt an offline repair while running from that root. Boot matching rescue media, identify XFS versus ext4 and LVM versus non-LVM, then follow the corresponding **offline** procedure above.

# Sample multipath output with a failed path  
mpatha (360060e80...) dm-3 HITACHI,OPEN-V  
size=500G features='1 queue_if_no_path' hwhandler='0' wp=rw  
\`-+- policy='service-time 0' prio=1 status=active  
\|- 1:0:0:1 sdb 8:16 active ready running  
\`- 2:0:0:1 sdc 8:32 failed faulty running

### **S3. After a SAN or VMware change, the server no longer shows its volume group and the application mount is missing. How do you recover?**

#### Variant A: Physical SAN host with missing multipath LUN and LVM VG
1. Verify zoning, masking, HBA WWPN and multipath WWID with storage team.
2. Rescan and verify paths; then rescan LVM and activate the VG. Do not recreate a PV unless a confirmed metadata recovery requires it.

```bash
lsscsi
multipath -ll
pvs -a
vgs
pvscan --cache
vgchange -ay
lvs -a -o+devices
```

#### Variant B: VMware VM with a missing VMDK-backed VG
1. Check the VM configuration, VMDK attachment, SCSI controller, datastore and snapshot chain in vCenter.
2. Rescan guest SCSI; confirm disk identity and VG visibility. Do not `pvcreate` on an existing data disk.

```bash
for h in /sys/class/scsi_host/host*/scan; do echo '- - -' > "$h"; done
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE
pvs -a
vgscan
vgchange -ay
```

#### Variant C: Non-LVM filesystem missing after disk presentation change
1. Confirm the actual partition/UUID and mount source.
2. Repair the presentation or `/etc/fstab` entry, then mount. No LVM commands are needed.

```bash
lsblk -f
blkid
cat /etc/fstab
mount -a
findmnt -a
```

# Sample output  
# vgs  
WARNING: Couldn't find device with uuid 9aXk7f-...  
VG #PV #LV #SN Attr VSize VFree  
datavg 2 3 0 wz-pn- 999.99g 100.00g  
# The "p" in Attr = partial: a PV is missing

### **S4. /var is 100% full but du shows far less usage. How do you find and fix it without downtime?**

```bash
df -h /var ; df -i /var  
lsof +L1 | grep /var # deleted files still held open  
```
# Sample output  
COMMAND PID USER FD TYPE DEVICE SIZE/OFF NLINK NODE NAME  
java 4411 app 5w REG 253,3 48318382080 0 1234 /var/log/app/app.log (deleted)  
  
# Free the space without restarting the process:  
: \> /proc/4411/fd/5 # truncate the open deleted file  
# Then fix log rotation: use copytruncate or a postrotate reload in /etc/logrotate.d/app

-   Other causes: inode exhaustion (df -i), a mount hiding data underneath (umount /var/x; du -sh /var/x), container/journal growth (journalctl --vacuum-size=500M), core dumps in /var/crash.

### **S5. A critical LV must be extended but the VG has no free space and the storage team needs two days. What are your options?**

-   Free space inside the VG: remove unused snapshots (lvs -a), shrink an ext4 LV that has spare capacity, or move a non-critical LV to another VG with pvmove.

-   Use a different VG with free space and move the data (rsync) during a window, or mount a new LV as a sub-directory (bind mount) for the growing path.

-   Temporary relief: clean logs/core files, compress archives, move old data to NFS/object storage.

-   Document the risk, raise a priority change, and add capacity alerting at 80% so this is never a surprise (capacity planning is the senior-level takeaway).

## 14.2 Boot and GRUB scenarios (what you will see on the console)

Real screenshots are specific to your hardware and VM platform; take them from your own lab (VM console or iDRAC/iLO virtual console) and paste them under each scenario. The text blocks below reproduce what the console shows so you can recognise it.

### **B1. After patching, the server boots into the OLD kernel, or the new kernel entry is missing from the GRUB menu.**

#### Variant A: BIOS/GRUB2 server boots the old kernel
1. Check installed kernel RPMs, `/boot` space and default kernel.
2. Select the tested new kernel only after confirming its files exist.

```bash
uname -r
df -h /boot
rpm -q kernel-core
grubby --info=ALL
grubby --default-kernel
# After confirming exact path:
# grubby --set-default /boot/vmlinuz-VERSION
```

#### Variant B: UEFI/GRUB2 server boots the old kernel
1. Verify firmware entry and ESP separately from `/boot` and BLS entries.
2. Check signed boot components when Secure Boot is enabled. Avoid overwriting the ESP's forwarding config.

```bash
efibootmgr -v
mokutil --sb-state
findmnt /boot/efi
ls /boot/loader/entries/
grubby --info=ALL
```

### **B2. Server hangs at boot with "A start job is running for /dev/disk/by-uuid/... (1min 30s / 1min 30s)" and then drops into emergency mode.**

\[ TIME \] Timed out waiting for device /dev/disk/by-uuid/5a1c9e2b-6b0e-4f2a-9c77-0d3f1f1a9d11.  
\[DEPEND\] Dependency failed for /data.  
\[DEPEND\] Dependency failed for Local File Systems.  
You are in emergency mode. After logging in, type "journalctl -xb" to view  
system logs, "systemctl reboot" to reboot, "systemctl default" to try again  
to boot into default mode.  
Give root password for maintenance  
(or press Control-D to continue):

-   **Meaning:** an fstab entry references a UUID that no longer exists (disk removed, LUN not presented, UUID changed after mkfs/clone).

-   **Investigate:** blkid, lsblk -f, cat /etc/fstab, journalctl -xb \| grep -i "timed out".

-   **Fix:** correct or comment the entry (or add nofail,x-systemd.device-timeout=10), mount -a to test, systemctl daemon-reload, systemctl default. Enter the root password at the prompt first.

-   **Prevent:** nofail on non-OS filesystems, validate with mount -a before any reboot, track UUID changes in change records.

### **B3. After a SAN migration the server stops at "dracut-initqueue timeout" and drops to the dracut emergency shell.**

\[ OK \] Reached target Initrd Root Device.  
\[ 191.402\] dracut-initqueue\[512\]: Warning: dracut-initqueue timeout - starting timeout scripts  
\[ 191.989\] dracut-initqueue\[512\]: Warning: Could not boot.  
Starting Dracut Emergency Shell...  
Warning: /dev/mapper/rhel-root does not exist  
Generating "/run/initramfs/rdsosreport.txt"  
Entering emergency mode. Exit the shell to continue.  
Type "journalctl" to view system logs.  
```bash
dracut:/#
```

-   **Meaning:** initramfs cannot find the root device – missing storage/multipath driver, wrong rd.lvm.lv= or root= on the kernel line, LUN not visible, or device names changed.

-   **Investigate in the dracut shell:** cat /run/initramfs/rdsosreport.txt, lsblk, lvm vgscan; lvm vgchange -ay, ls /dev/mapper, multipath -ll.

-   **Fix:** if lvm vgchange -ay finds root, exit to continue booting, then rebuild initramfs: dracut -f --add multipath and grub2-mkconfig. If the LUN is not visible, fix zoning/masking first. Verify kernel line (grubby --info=DEFAULT).

-   **Prevent:** boot-from-SAN checklist (WWPN zoning, multipath in initramfs, test reboot before decommissioning the old path).

### **B4. The server will not boot after a failed kernel update; all kernels panic. How do you recover with minimal risk?**

#### Variant A: BIOS server, all kernels panic
1. Boot BIOS-mode rescue media and confirm the boot disk and `/boot`.
2. Check root device, kernel packages and initramfs. Reinstall BIOS GRUB only if its boot code/config is actually damaged.

```bash
lsblk -f
pvs
vgs
grubby --info=ALL
# In installed-system chroot, with exact kernel version:
# dracut -f --kver VERSION
```

#### Variant B: UEFI server, all kernels panic
1. Boot UEFI-mode rescue media; verify ESP, NVRAM boot entry, Secure Boot status and kernel files.
2. Rebuild the required initramfs in the installed-system chroot; do not use BIOS `grub2-install`.

```bash
findmnt /boot/efi
efibootmgr -v
mokutil --sb-state
lsblk -f
# In installed-system chroot:
# dracut -f --kver VERSION
```

#### Variant C: VM rollback option
If a tested application-consistent prepatch snapshot exists, coordinate a revert within the recovery objective. Confirm that external data disks and databases are included or separately recoverable.

#### Variant D: Physical hardware recovery
Use iDRAC/iLO console and matching rescue media; collect hardware logs, verify RAID/storage state and restore from a tested image/backup if software recovery is unsafe.

## 14.3 Networking scenarios

### **N1. Intermittent packet loss on a bonded interface. How do you find which slave is bad?**

cat /proc/net/bonding/bond0  
# Sample output  
Bonding Mode: fault-tolerance (active-backup)  
Currently Active Slave: ens224  
MII Status: up  
Slave Interface: ens192  
MII Status: up  
Link Failure Count: 14 \<-- flapping slave  
Slave Interface: ens224  
MII Status: up  
Link Failure Count: 0  
  
```bash
journalctl -k | grep -E "ens192|bond0"  
```
ens192: link is Down ... ens192: link is Up 1000Mbps Full  
```bash
ethtool ens192 | grep -E "Speed|Duplex|Link"  
ethtool -S ens192 | grep -iE "err|drop|crc"
```

-   A rising **Link Failure Count** points at cable/SFP/switch port or NIC; CRC errors point at cable/SFP; speed negotiated lower than expected points at autoneg/cable.

-   **Fix:** replace cable/SFP, move to another switch port, update NIC firmware/driver, then watch the counters. Verify the bond mode matches the switch (LACP vs active-backup).

-   **Prevent:** monitor link-failure counts and error counters, not just "interface up".

### **N2. A server with two NICs in different subnets cannot be reached on the second IP (asymmetric routing). How do you fix it?**

-   **Symptom:** ping to the second IP times out although the interface is up; tcpdump -i any host \<client> shows requests arriving on ens224 but replies leaving via ens192; reverse-path filtering drops packets.

-   **Fix with policy routing:**

```bash
nmcli con mod ens224 +ipv4.routes "10.20.0.0/24 10.20.0.1 table=200"  
nmcli con mod ens224 +ipv4.routing-rules "priority 100 from 10.20.0.50 table 200"  
nmcli con up ens224  
ip rule ; ip route show table 200  
sysctl net.ipv4.conf.all.rp_filter # 1=strict drops asymmetric traffic; 2=loose
```

### **N3. Application reports random DNS timeouts. How do you prove whether it is DNS, the network or the resolver config?**

cat /etc/resolv.conf  
```bash
for i in 1 2 3 4 5; do dig +tries=1 +time=2 app.example.com | grep -E "Query time|timed out"; done  
dig @10.10.10.10 app.example.com | grep "Query time"  
dig @10.10.10.11 app.example.com | grep "Query time"  
tcpdump -ni ens192 port 53  
```
# Sample  
Query time: 2 msec  
Query time: 2003 msec \<-- first server slow, resolver waits before trying the next  
# Fix: remove or repair the slow server, set options timeout:1 attempts:2 rotate in /etc/resolv.conf, check search domains (ndots)

## 14.4 Security scenarios

### **X1. You suspect a Linux server has been compromised. What is your response?**

**Say this:** "I contain first, preserve evidence second, and only then investigate and rebuild. I involve the security team immediately and do not clean the host in place."

-   **Contain:** isolate the host at the network/firewall level (do not power off if memory evidence is needed), disable compromised accounts, rotate credentials/keys that touched the host.

-   **Evidence (read-only, copy output off-host):**

```bash
last -Faiw | head -30 ; lastb | head # logins and failed logins  
```
who -a ; w ; ss -tupna # sessions and connections  
```bash
ps auxf --sort=-%cpu | head # unusual processes (miners)  
find / -xdev -mtime -2 -type f -perm -4000 # new SUID files  
rpm -Va | grep -E "^..5" # modified package files  
```
cat /etc/passwd \| awk -F: '$3==0' # extra UID 0 accounts  
ls -la /root/.ssh \~/.ssh /etc/cron\* /var/spool/cron  
```bash
ausearch -m USER_LOGIN,USER_CMD -ts today  
journalctl -u sshd --since "3 days ago" | grep -i accepted
```

-   **Recover:** rebuild from a known-good image/Kickstart/Satellite and restore data from clean backups; patch the entry vector; do not trust the old system.

-   **Prevent:** key-only SSH, MFA/bastion, fail2ban, auditd + central logging (SIEM), file integrity monitoring (AIDE), least-privilege sudo, timely patching via Satellite.

### **X2. An application fails after migration to RHEL 8 but works when SELinux is permissive. What is your approach?**

```bash
ausearch -m avc -ts recent | audit2why  
sealert -a /var/log/audit/audit.log  
```
# Sample denial  
type=AVC msg=audit(1735455500.123:421): avc: denied { name_connect } for pid=2210 comm="httpd" dest=5432 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:postgresql_port_t:s0 tclass=tcp_socket permissive=0  
# Fix with a boolean (preferred) instead of disabling SELinux  
setsebool -P httpd_can_network_connect_db on  
# Only if no boolean fits: build a minimal custom module  
```bash
ausearch -m avc -ts recent | audit2allow -M myapp ; semodule -i myapp.pp
```

### **X3. Auditors ask you to prove who ran a command as root last Tuesday. What exists on the server?**

-   /var/log/secure (sudo entries), ausearch -m EXECVE -ts 12/23/2026 -te 12/24/2026 -ui 0, journalctl \_COMM=sudo --since ..., session logging with pam_tty_audit/sudo I/O logging (Defaults log_output), and the central SIEM copy – local logs can be tampered with by root.

-   Prevention: forward logs with rsyslog/auditd remote, immutable log storage, sudo instead of shared root logins.

## 14.5 Performance scenarios

### **P1. Load average is 80 on a 16-core server but CPU is mostly idle. What is happening?**

**Say this:** "Load average counts runnable **and** uninterruptible (D state) tasks. High load with low CPU means tasks are blocked, usually on storage or NFS, so I look at D-state processes and I/O wait."

```bash
uptime  
```
# 14:02:11 up 41 days, load average: 79.82, 75.10, 60.44  
```bash
vmstat 1 5  
```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----  
r b swpd free buff cache si so bi bo in cs us sy id wa st  
2 71 0 812340 104220 9812200 0 0 0 12 900 1100 2 1 3 94 0  
ps -eo state,pid,wchan:25,cmd \| awk '$1=="D"' \| head  
D 8812 nfs_wait_bit_killable /usr/bin/rsync ...  
```bash
iostat -xz 1 3 # await / %util per device  
```
mountstats /apps/app042 \| head # NFS op latency

-   Many b (blocked) and high wa confirm I/O wait; wchan nfs\_\* points to an NFS problem (see S1), io_schedule points to local disk/SAN.

-   Fix the slow storage/NFS server; do not "kill" D-state tasks – they clear when the I/O completes or the mount is released.

### **P2. The OOM killer terminated the database. How do you investigate and prevent it?**

```bash
journalctl -k | grep -iE "out of memory|oom"  
```
# Sample  
Out of memory: Killed process 3120 (oracle) total-vm:48211232kB, anon-rss:31205004kB, file-rss:0kB  
```bash
free -m ; ps aux --sort=-%mem | head  
```
sar -r -f /var/log/sa/sa28 # memory history for that day  
cat /proc/meminfo \| grep -E "MemAvailable\|Slab\|Shmem\|HugePages"  
systemd-cgtop # memory by cgroup/service

-   **Causes:** memory leak, sizing (SGA/heap too big for RAM), many simultaneous connections, tmpfs/Shmem growth, containers without limits, THP/hugepages misconfiguration, overcommit settings.

-   **Fix:** right-size the application memory, set cgroup limits (MemoryMax=), add RAM/swap appropriately, tune vm.overcommit_memory, protect critical processes with OOMScoreAdjust=-900 in the unit file.

-   **Prevent:** memory alerts on MemAvailable, capacity review after each release.

### **P3. Users complain the server is "slow" only between 02:00 and 03:00 every night. How do you find the cause?**

-   Use historical data: sar -u -f /var/log/sa/saDD -s 01:50:00 -e 03:10:00, sar -d, sar -n DEV, sar -q; check /var/log/cron for jobs at that time (backup agents, logrotate, antivirus scans, updatedb, DB maintenance, snapshots on the hypervisor).

-   Correlate with storage/backup windows and reschedule or throttle (ionice -c3, nice, backup bandwidth limits).

-   Enable sysstat collection (1-minute interval) and keep 30 days of history so you can answer such questions without reproducing the problem.

## 14.6 Patching and operations scenarios

### **O1. After monthly patching an application fails. How do you decide between fixing forward and rolling back?**

-   **Find what changed:** dnf history list, dnf history info \<id>, compare package lists, review the kernel/glibc/openssl/java updates, check journalctl -u app --since "1 hour ago" and application logs.

-   **Rollback options:** dnf history undo \<id> for package-level changes, boot the previous kernel, or revert the VM snapshot taken before patching. Snapshot/revert wins for a time-critical outage.

-   **Fix forward** if the cause is clear and small (config incompatible with new library, missing dependency, SELinux context, deprecated config option).

-   Ensure non-prod was patched and tested first, record the learning in the change ticket, and add the failing check to the pre/post patch checklist.

```bash
dnf history list | head  
```
# ID \| Command line \| Date and time \| Action(s) \| Altered  
# 47 \| update -y \| 2026-12-20 02:11 \| Upgrade \| 312  
```bash
dnf history info 47 | grep -E "Upgrade|Install" | head  
# REVIEW TRANSACTION AND RESTORE PLAN FIRST; no automatic yes:
# dnf history undo 47
```

### **O2. A Leapp 7→8 in-place upgrade fails at the preupgrade stage with "inhibitors". What do you do?**

```bash
leapp preupgrade  
```
cat /var/log/leapp/leapp-report.txt \| grep -B2 -A8 "inhibitor"  
# Sample  
Risk Factor: high (inhibitor)  
Title: Possible problems with remote login using root account  
Title: Missing required answers in the answer file

-   Resolve each inhibitor: answer file (leapp answer --section ...), remove unsupported packages/drivers, disable unsupported kernel modules, enable required repos, free space in /var/lib/leapp and /boot.

-   Take a VM snapshot **and** a backup; run on a cloned VM first; confirm third-party agents (backup, monitoring, EDR) support RHEL 8.

-   Plan rollback: snapshot revert if the post-upgrade validation fails.

### **O3. You must patch 400 production servers with a four-hour window. How do you plan it?**

-   **Wave approach:** Dev → QA → canary (5%) → production waves by application tier/availability zone; never patch both nodes of a cluster together.

-   **Automate:** Satellite content views/lifecycle promotion, remote execution or Ansible with serial:, pre-checks (disk space, repos, snapshot), post-checks (service health), automatic stop-on-failure thresholds.

-   **Reduce risk:** freeze content at a tested CV version, pre-stage downloads (dnf update --downloadonly) before the window, reboot in a controlled order, keep a rollback path.

-   **Communicate:** change record, stakeholders, monitoring suppression, status updates, post-implementation report.

## 14.7 Hardware scenarios (Dell iDRAC / HPE iLO)

Take real screenshots from your own server management interfaces and paste them under these scenarios: **iDRAC → Storage → Physical Disks**, **iDRAC → Maintenance → System Event Log**, **iLO → Information → Integrated Management Log**, **iLO → Information → Array Status**. Below is the text you would see so you can describe the screens confidently.

### **H1. iDRAC shows a physical disk with a red/amber status and a degraded virtual disk. What does the evidence look like and what do you do?**

# iDRAC System Event Log (illustrative)  
Severity Date/Time Message  
Critical Wed Dec 24 2026 02:14 Physical Disk 0:1:3 failed.  
Warning Wed Dec 24 2026 02:14 Virtual Disk 0 on Integrated RAID Controller 1 is degraded.  
Info Wed Dec 24 2026 02:15 Hot spare Physical Disk 0:1:7 is rebuilding Virtual Disk 0.  
  
# racadm (from a management host or the server itself)  
```bash
racadm storage get pdisks -o -p State,Status,PredictiveFailureState  
```
Disk.Bay.3:Enclosure.Internal.0-1:RAID.Integrated.1-1 State=Failed Status=Critical  
```bash
racadm storage get vdisks -o -p Name,RAIDLevel,Status,State  
```
Disk.Virtual.0:RAID.Integrated.1-1 RAID 5 Status=Warning State=Degraded  
```bash
racadm storage blink:Disk.Bay.3:Enclosure.Internal.0-1:RAID.Integrated.1-1 # blink the LED  
racadm storage unblink:Disk.Bay.3:Enclosure.Internal.0-1:RAID.Integrated.1-1
```

-   Follow Q92 for the replacement procedure; in iDRAC verify that the **rebuild percentage** progresses and the Virtual Disk returns to **Ready/Optimal**.

-   For a Linux-side view use perccli64 /c0/vall show: look for State = Dgrd changing to Optl.

```bash
perccli64 /c0/vall show  
```
DG/VD TYPE State Access Consist Cache Cac sCC Size Name  
0/0 RAID5 Dgrd RW No RWBD - ON 1.818 TB DATA \<-- Dgrd = degraded  
0/0 RAID5 Optl RW Yes RWBD - ON 1.818 TB DATA \<-- Optl after rebuild

### **H2. HPE iLO reports "Memory Uncorrectable ECC error" or DIMM degraded and the server rebooted unexpectedly. What is your process?**

# iLO Integrated Management Log (illustrative)  
Critical 12/24/2026 03:41 Uncorrectable Machine Check Exception (Memory), Processor 1, DIMM 6  
Caution 12/24/2026 01:12 Correctable Memory Error threshold exceeded, DIMM 6  
  
# On Linux  
```bash
journalctl -k | grep -iE "mce|edac|hardware error"  
```
edac-util -v ; ras-mc-ctl --errors  
mcelog --client # older RHEL  
dmidecode -t memory \| grep -E "Locator\|Size\|Part Number\|Serial"

-   Rising **correctable** errors on the same DIMM are an early warning: schedule replacement before an uncorrectable error crashes the server.

-   Raise an HPE/Dell case with the DIMM slot, serial/part number and logs; migrate or drain workloads first; replace during a window; clear the log and monitor.

-   **Prevent:** alert on correctable-error rates, keep firmware/BIOS current, enable memory RAS features where licensed.

### **H3. A remote server is unresponsive (no ping, no SSH). How do you troubleshoot without visiting the data centre?**

-   Use the out-of-band controller: iDRAC/iLO **virtual console** to see whether it is a kernel panic, hung boot, or a login prompt with network down; check **power state and sensors** (PSU, fans, temperature) and the **event log**.

-   If hung: capture evidence if possible (NMI/crash dump trigger via iDRAC/iLO then kdump), then **power cycle** from iDRAC/iLO (racadm serveraction powercycle / iLO Power → Cold Boot).

-   After boot: review last -x, journalctl -b -1 -p err, /var/crash, hardware logs and root-cause it; configure kdump and a watchdog so the next occurrence leaves evidence.

```bash
racadm -r 10.0.0.21 -u root -p ***** serveraction powerstatus  
```
Server power status: ON  
```bash
racadm -r 10.0.0.21 -u root -p ***** getsel | tail -5  
ipmitool -I lanplus -H 10.0.0.21 -U root sdr type Temperature
```

## 14.8 Red Hat Satellite scenarios

### **R1. Satellite shows 120 hosts as "not reporting" / errata not updating. How do you troubleshoot?**

-   **Server health first:** satellite-maintain health check, hammer ping, satellite-maintain service status, disk space in /var/lib/pulp//var/lib/pgsql, Monitor → Tasks for paused/failed tasks, /var/log/foreman/production.log.

-   **Client side:** subscription-manager refresh, systemctl status rhsmcertd, katello-package-upload / katello-host-tools (reports installed packages and errata), connectivity to Satellite or Capsule on 443/8443, time sync.

-   **Common causes:** expired certificate, hosts registered to the wrong org/LCE/CV, host moved behind a firewall/Capsule, stuck Dynflow tasks, Candlepin/Pulp services restarted incompletely.

-   **Fix:** resume/cancel stuck tasks (foreman-rake foreman_tasks:cleanup ... with Red Hat guidance), restart services, re-register the affected hosts in bulk via remote execution, then regenerate applicability.

### **R2. A repository sync keeps failing on Satellite. What do you check?**

```bash
hammer repository info --id 42 | grep -E "Sync|Status"  
tail -f /var/log/messages | grep -i pulp  
df -h /var/lib/pulp  
# Provide actual valid certificate/key paths; do not copy the ellipsis:
# curl -I https://cdn.redhat.com/ --cert /path/to/client.crt --key /path/to/client.key # CDN reachability / certificate  
hammer subscription list --organization MyOrg | head # is the manifest valid/expired?  
```
# Sample cause  
Sync failed: SSL peer rejected your certificate as expired -> refresh the manifest

-   Typical causes: expired or deleted manifest, no free disk space, proxy/firewall to cdn.redhat.com, time skew, a bad checksum in a custom repo, too many parallel syncs.

-   Fix per cause; for a corrupted repo use "Verify Content Checksum" or hammer repository synchronize --skip-metadata-check true as guided by Red Hat docs.

### **R3. How do you design Satellite lifecycle environments and content views for 500+ RHEL 6/7/8 servers across Dev, QA and Prod?**

-   One organization per business unit or one org with locations per site; path **Library → Dev → QA → Prod** (add a **Canary/Pilot** environment for early Prod validation).

-   Use **composite content views** (OS base CV + application CV), a **monthly** published CV version with a date-based name for audit, and **filters** by date to exclude errata after the cut-off.

-   Use **activation keys per OS/environment/role**, **host collections** per application for patch waves, **Capsules** per site/DMZ, and scheduled sync plans.

-   Promotion policy: test in Dev/QA, evidence and approval, promote to Prod in the change window; keep the previous CV version for rollback (point hosts back to it).

## 14.9 Services, scheduling and access scenarios

### **A1. A systemd service keeps restarting (crash loop) after a change. How do you diagnose it?**

```bash
systemctl status app.service  
```
# Active: activating (auto-restart) (Result: exit-code) ... Main PID: 9120 (code=exited, status=1/FAILURE)  
```bash
journalctl -u app.service -n 100 --no-pager  
systemctl show app.service -p NRestarts,ExecMainStatus,Result  
```
systemd-analyze verify /etc/systemd/system/app.service  
```bash
systemctl cat app.service # effective unit incl. drop-ins  
```
# Common causes: bad config path, port already used (ss -tlnp), SELinux denial, missing env file, LimitNOFILE too low, wrong User=

-   Stop the loop while debugging: systemctl stop app; run the ExecStart command manually as the service user to see errors; systemctl edit app to adjust RestartSec/StartLimitBurst.

### **A2. A cron job runs on one server but not on another identical server. Why?**

-   Compare: crontab -l -u user, /etc/cron.d, crond status, cron.allow/deny, timezone (timedatectl), environment/PATH, script permissions, SELinux (ausearch -m avc -c crond), mail relay errors (/var/log/maillog), and whether the job ran and failed (grep CRON /var/log/cron).

-   Use sdiff \<(ssh a "crontab -l") \<(ssh b "crontab -l") and a configuration-management tool (Ansible) so servers cannot drift.

### **A3. Everyone suddenly gets "Permission denied (publickey)" after an AD/SSSD change. How do you triage at scale?**

```bash
journalctl -u sshd --since "30 min ago" | grep -i "failed\\|invalid"  
systemctl status sssd ; sssctl domain-status example.com ; sssctl cache-expire -E  
id user1@example.com # does identity resolution work?  
getent passwd user1@example.com  
chronyc tracking # Kerberos needs time within 5 min  
klist -k /etc/krb5.keytab # host keytab valid?  
```
# Sample  
sssd\[be\[example.com\]\]: Offline: cannot contact any KDC / LDAP server

-   Typical causes: SSSD offline (DNS/firewall to domain controllers), expired host keytab/computer account password, time skew, changed sudo/GPO access filters (ad_access_filter), cache corruption.

-   Keep a **break-glass local account** with key-only access and console access via iDRAC/iLO.

## 14.10 Incident management, architecture and leadership

### **L1. You are the on-call lead for a P1 outage: an application tier is down and management is asking for updates every 10 minutes. How do you run it?**

**Say this:** "I separate roles: one person drives communication, others investigate. I stabilise first, restore service by the fastest safe route, and run a blameless post-incident review."

-   **Declare and organise:** open a bridge, name an incident commander, a scribe (timeline) and a communications owner; fix the update cadence.

-   **Scope quickly:** what changed (change calendar, patching, deployments), what is impacted, monitoring graphs, recent alerts.

-   **Restore service first:** failover, rollback, restart, scale out – root cause comes after service is back.

-   **Evidence:** keep logs/metrics/dumps for RCA; avoid destructive "clean-ups".

-   **After:** RCA within 48–72 hours with timeline, root cause, contributing factors, corrective and preventive actions with owners and dates.

### **L2. How would you design a highly available NFS or shared-storage service for many Linux clients?**

-   Active/passive cluster (Pacemaker/Corosync) with a floating IP, shared storage (SAN/DRBD), nfs-server and filesystem as cluster resources and fencing (STONITH) to avoid split-brain; or a managed NAS with HA controllers.

-   Clients: autofs, hard mounts with sensible timeo/retrans, NFSv4 with a single endpoint (floating IP/DNS), monitoring of each mount.

-   Test failover regularly, document runbooks, backup/snapshot independent of the cluster.

### **L3. How do you migrate 150 RHEL 6/7 servers to RHEL 8 with minimal downtime?**

-   **Assess:** inventory (rpm -qa, services, ports, Java/DB versions, custom kernel modules, cron jobs, third-party agents); RHEL 8 compatibility, Red Hat Insights/Satellite reports, leapp preupgrade on clones.

-   **Choose strategy per app:** in-place Leapp (7→8) for standard servers; **rebuild and migrate data** for legacy 6.x or heavily customised hosts; blue/green for critical apps.

-   **Pilot → waves** by criticality with rollback (snapshot/DNS cut-back), automate builds (Kickstart/Satellite/Ansible), validate with test suites, update monitoring/backup agents, security baselines (CIS) and documentation.

-   **Close:** decommission old servers, update CMDB, lessons learned.

### **L4. How do you reduce toil and make your team's Linux operations reliable (what a 10+ year engineer is expected to drive)?**

-   Standard builds (golden image/Kickstart), configuration as code (Ansible), baseline hardening (OpenSCAP/CIS), automated patching with waves, central logging and monitoring with actionable alerts, capacity trending, runbooks and game-days, and mentoring juniors with documented procedures.

-   Measure it: patch compliance %, mean time to restore, change failure rate, number of manual interventions per month.

### **L5. Questions to be ready for at the end of a senior interview**

-   "Describe the worst production outage you handled – what did you do and what changed afterwards?"

-   "How do you decide when to automate versus fix manually?"

-   "How do you handle conflicting priorities between security patching and application uptime?"

-   "How would you onboard a new junior admin in the first 30 days?"

-   Prepare one **STAR** story (Situation, Task, Action, Result) for each: major outage, a migration, a security incident, a process improvement, and a conflict with another team.

## 14.11 Architect-level scenarios (12+ years)

At architect level the interviewer listens for **trade-offs, standards, failure domains, cost and risk**. Always state assumptions, give a recommendation, name the alternative you rejected and why, and describe how you would validate it.

### **AR1. Design a standard RHEL 8 build for 500 servers across VMware and a public cloud. What does your pipeline look like?**

**Say this:** "One source of truth: a versioned Kickstart/Image Builder blueprint, built into a golden image, registered to Satellite through an activation key, and configured by Ansible – so every server is reproducible and nothing is hand-built."

-   **Build:** RHEL Image Builder (or Packer) produces OVA/QCOW2/AMI from a blueprint; minimal package set, CIS/STIG profile applied at build time, partition layout with separate /var, /var/log, /tmp, /home.

-   **Provision:** Satellite provisioning templates or cloud-init; host groups define OS, partition table, content view and activation key.

-   **Configure:** Ansible roles (baseline, hardening, monitoring, backup agent) run after first boot; no manual changes allowed – drift is fixed by re-running the role.

-   **Validate:** OpenSCAP scan and smoke tests in the pipeline; promote the image through Dev → QA → Prod like code.

# Image Builder blueprint (sample)  
name = "rhel8-base"  
version = "1.0.3"  
\[\[packages\]\]  
name = "chrony"  
\[\[packages\]\]  
name = "audit"  
\[customizations.kernel\]  
append = "audit=1 crashkernel=auto"  
\[customizations.services\]  
enabled = \["chronyd","auditd","firewalld"\]  
  
```bash
composer-cli blueprints push rhel8-base.toml  
composer-cli compose start rhel8-base qcow2  
composer-cli compose status  
```
ab1c2d3e RUNNING 2026-12-29 rhel8-base 1.0.3 qcow2

### **AR2. Management asks why 40% of your VMs show low CPU but applications are slow. How do you investigate virtualization contention?**

```bash
vmstat 1 5  
```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----  
r b swpd free buff cache si so bi bo in cs us sy id wa st  
6 0 0 912340 104220 4812200 0 0 0 10 1900 2100 18 4 58 0 20 \<-- st = steal 20%  
```bash
mpstat -P ALL 1 3 | grep -E "all|CPU"
```

-   A high **%steal** means the hypervisor did not schedule the vCPU: CPU overcommit, noisy neighbours, or too many vCPUs per VM (co-stop/CPU ready in vCenter).

-   **Fix:** right-size vCPU count (fewer vCPUs often run faster), move VMs to less loaded hosts (DRS), set reservations for critical workloads, review host CPU ready metrics and power/BIOS settings.

-   **Architect view:** standardise VM sizing tiers and review utilisation quarterly instead of giving everyone 8 vCPUs.

### **AR3. Define the DR design for a critical RHEL application with RPO 15 minutes and RTO 1 hour.**

-   **RPO 15 min** needs continuous or frequent replication: storage-level replication (SRDF, SnapMirror, vSphere Replication) or database log shipping every few minutes; nightly backups alone cannot meet it.

-   **RTO 1 hour** needs a pre-built standby: a warm DR site with servers already built by the same pipeline (AR1), DNS/load balancer failover, and a runbook that has been **tested twice a year**.

-   **Servers:** rear mkrescue / image backups for bare-metal recovery, configuration from Ansible, data from replication.

-   **Prove it:** DR test evidence (timings, issues, fixes) is more valuable than the design document.

# Relax-and-Recover (ReaR) sample  
```bash
dnf install rear genisoimage syslinux  
```
# /etc/rear/local.conf  
OUTPUT=ISO  
BACKUP=NETFS  
BACKUP_URL=nfs://backup01/rear  
rear -v mkbackup  
Relax-and-Recover 2.6 / Git  
Running mkbackup workflow  
Archived 18432 MiB \[avg 61240 KiB/sec\] OK  
Finished running mkbackup workflow

### **AR4. Two-node Pacemaker cluster shows both nodes "active" for the database (split brain). What happened and how do you prevent it?**

```bash
pcs status  
```
Cluster name: dbcluster  
Node List:  
\* Online: \[ node1 \]  
\* OFFLINE: \[ node2 \] \<-- node2 thinks node1 is offline and also started the resources  
Full List of Resources:  
\* dbvip (ocf::heartbeat:IPaddr2): Started node1  
\* dbfs (ocf::heartbeat:Filesystem): Started node1  
\* dbsrv (ocf::heartbeat:pgsql): Started node1  
```bash
pcs stonith status  
```
\* No STONITH resources configured \<-- root cause

-   **Cause:** cluster network partition with **no fencing (STONITH)**, so both nodes assumed the other was dead and mounted the shared filesystem.

-   **Fix:** configure fencing (fence_ipmilan via iDRAC/iLO, fence_vmware, SBD), enable stonith-enabled=true, use redundant corosync rings, and a quorum device (pcs quorum device add) for 2-node clusters.

-   **Recovery after split brain:** stop one node, check filesystem consistency and DB recovery, decide which copy is authoritative, then rejoin.

### **AR5. A production database must be tuned on a 4-socket server. How do you handle NUMA and huge pages?**

```bash
numactl --hardware  
```
available: 4 nodes (0-3)  
node 0 size: 128000 MB node 0 free: 41000 MB  
node 1 size: 128000 MB node 1 free: 90000 MB  
```bash
numastat -m | head  
```
cat /sys/kernel/mm/transparent_hugepage/enabled  
\[always\] madvise never  
```bash
tuned-adm active ; tuned-adm profile throughput-performance  
```
# Static HugePages for the DB (example: 64 GB SGA, 2 MB pages)  
```bash
sysctl -w vm.nr_hugepages=33000  
grep Huge /proc/meminfo  
```
HugePages_Total: 33000  
HugePages_Free: 33000

-   Disable **transparent huge pages** for most databases (they cause latency spikes) and use **static hugepages** sized to the SGA; pin to a NUMA node or interleave (numactl --interleave=all) based on workload.

-   Use tuned profiles (throughput-performance, latency-performance) as a baseline and measure before/after with the application's own benchmark.

### **AR6. SAN latency spikes at month-end. How do you prove whether the host, fabric or array is the bottleneck?**

```bash
iostat -xz 1 3  
```
Device r/s w/s rkB/s wkB/s await aqu-sz %util  
dm-3 820 610 52480 38912 38.4 52.1 99.0 \<-- queue depth large, await 38 ms  
```bash
multipathd show paths format "%d %t %o %c %C"  
```
sdb active running ...  
cat /sys/block/sdb/device/queue_depth  
32

-   **Host side:** high aqu-sz/%util with high await and low CPU; check queue depth, multipath policy (path_selector "service-time 0"), HBA errors (/sys/class/fc_host/host\*/statistics/).

-   **Fabric:** CRC/encoding errors, slow-drain devices, ISL congestion – ask the SAN team for port counters at the same time window.

-   **Array:** back-end disk/cache saturation, replication or snapshot jobs at month-end.

-   Correlate all three on one timeline; propose scheduling, queue-depth tuning or a tier change rather than blaming one team.

### **AR7. How do you patch 200 database/application servers with zero planned downtime?**

-   Design for it: **clustered or load-balanced pairs**, rolling patching (drain node A, patch, validate, return, then node B), health checks in the load balancer.

-   **Kernel patching without reboot:** live patching (kpatch) closes critical CVEs between maintenance reboots; it does not replace regular reboots.

-   **Automation:** Ansible serial: 1 per cluster with post-check gates; abort the run if a check fails.

```bash
kpatch list  
```
Loaded patch modules:  
kpatch_4\_18_0\_553_16_1\_1_1 \[enabled\]  
Installed patch modules:  
kpatch_4\_18_0\_553_16_1\_1_1 (4.18.0-553.16.1.el8_10.x86_64)  
# Ansible rolling play (excerpt)  
- hosts: dbcluster  
serial: 1  
tasks:  
- name: drain from load balancer  
- name: update packages  
```bash
ansible.builtin.dnf: { name: "*", state: latest }  
```
- name: reboot if required  
```bash
ansible.builtin.reboot:
```

### **AR8. Certificates keep expiring and causing outages (LDAPS, HTTPS, Satellite). What is your long-term fix?**

```bash
openssl x509 -in /etc/pki/tls/certs/app.crt -noout -dates -subject  
```
notBefore=Jan 2 00:00:00 2026 GMT  
notAfter=Jan 2 00:00:00 2027 GMT  
```bash
echo | openssl s_client -connect ldap01:636 2>/dev/null | openssl x509 -noout -enddate  
```
notAfter=Dec 30 08:00:00 2026 GMT \<-- expires tomorrow  
```bash
getcert list # certmonger tracked certificates
```

-   Immediate: renew and reload the service; verify the full chain (openssl s_client -showcerts).

-   Long term: **inventory** all certificates, **monitor** expiry (Prometheus ssl_exporter, Nagios check_ssl_cert, Satellite/IdM reports) with 60/30/14/7-day alerts, **automate** renewal with certmonger/IdM CA or ACME, and assign an owner to each certificate.

### **AR9. Centralise logging for 1,000 servers. What architecture and RHEL configuration do you recommend?**

# Client: /etc/rsyslog.d/forward.conf  
\*.\* action(type="omfwd" target="logsrv.example.com" port="6514" protocol="tcp"  
StreamDriver="gtls" StreamDriverMode="1" StreamDriverAuthMode="x509/name"  
queue.type="LinkedList" queue.filename="fwd" queue.maxdiskspace="2g" queue.saveonshutdown="on")  
```bash
systemctl restart rsyslog  
journalctl -u rsyslog -n 3  
```
rsyslogd\[812\]: imjournal: journal files changed, reloading...  
# auditd remote: audisp-remote plugin or forward /var/log/audit/audit.log via rsyslog imfile

-   Use **TLS**, disk-assisted queues (no log loss when the collector is down), a central collector layer (rsyslog/Logstash/Fluentd) and storage with retention by compliance need (e.g. 1 year, 90 days hot).

-   Alert on **absence of logs** from a host – that is often the first sign of compromise or an outage.

### **AR10. Configuration drift: identical servers behave differently. How do you detect and eliminate drift at scale?**

```bash
ansible all -m ansible.builtin.setup -a "filter=ansible_kernel" | grep -E "SUCCESS|ansible_kernel"  
ansible-playbook baseline.yml --check --diff -l prod  
```
TASK \[sshd : set PermitRootLogin\]  
--- before: /etc/ssh/sshd_config  
+++ after: /etc/ssh/sshd_config  
-PermitRootLogin yes  
+PermitRootLogin no  
changed: \[web017\]  
PLAY RECAP web001 ok=42 changed=0 web017 ok=42 changed=1 \<-- web017 drifted

-   Detect with --check --diff, AIDE/auditd for unmanaged file changes, and Satellite/OpenSCAP compliance reports.

-   Eliminate by making Ansible (or Satellite + Puppet) the only way to change configuration, restricting direct root logins, and reviewing exceptions in pull requests.

### **AR11. Migrate a 20 TB NFS dataset to a new storage system with less than 15 minutes of downtime.**

# Pass 1 (days before, live):  
```bash
rsync -aHAXv --numeric-ids --delete /old/data/ newnas:/new/data/ --info=progress2  
```
# Pass 2..n (shrink the delta each time):  
```bash
rsync -aHAX --numeric-ids --delete /old/data/ newnas:/new/data/  
```
sent 41,220,134 bytes received 12,540 bytes 1,884,712 bytes/sec \<-- small final delta  
# Cutover window: stop writers, final rsync, switch mounts/DNS, start apps  
```bash
umount /old ; mount newnas:/new/data /data
```

-   Verify with checksums on a sample (rsync -c or xxhsum), ACLs/xattrs (-AX), and file counts; keep the old copy read-only for a rollback period.

-   Plan rollback: DNS/mount switch back is only possible if the old data is untouched after cutover.

### **AR12. How do you decide between in-place upgrade and rebuild for 150 legacy servers? Present the decision criteria.**

```bash
leapp preupgrade --target 8.10  
```
Upgrade report: 0 inhibitors, 12 high, 37 medium findings  
Kernel modules not supported: vendor_hba.ko \<-- blocks in-place

-   **In-place (Leapp)** when: standard RHEL 7.9 install, supported packages only, third-party agents certified, a rollback snapshot is possible.

-   **Rebuild** when: RHEL 6 or heavily customised, unsupported drivers/kernel modules, config is undocumented (rebuild forces documentation), or the app is changing anyway.

-   Present as a matrix: risk, effort, downtime, rollback, cost, and security posture after migration.

### **AR13. The CFO asks you to reduce Red Hat subscription spend by 20%. What do you do?**

```bash
subscription-manager list --consumed  
```
Subscription Name: Red Hat Enterprise Linux Server, Standard (Physical or Virtual Nodes)  
Quantity Used: 148  
```bash
subscription-manager status  
```
Overall Status: Current  
# Satellite: hammer host list --search "subscription_status = disabled or subscription_status = invalid"

-   Audit: find **unused/duplicate/decommissioned** hosts still registered (hammer host list, last check-in), over-provisioned physical/virtual entitlements, test/dev systems on production-tier subscriptions.

-   Use **virt-who** with virtual datacenter subscriptions where hypervisor-based licensing is cheaper, right-size support level per environment (Standard vs Premium), and automate unregister on decommission.

-   Show savings with data and keep compliance: cutting below actual usage creates audit risk.

### **AR14. Design a secure remote-access model for administrators across 3 data centres and cloud.**

-   Single **bastion/jump** layer with MFA, per-user accounts (no shared root), session recording (e.g. tlog / sudo log_output / PAM audit), and just-in-time privileged access.

-   **SSH certificates** signed by an internal CA with short lifetimes instead of long-lived keys scattered in authorized_keys.

-   Out-of-band: iDRAC/iLO on an isolated management VLAN, firewalled and logged.

# Sign a user key for 8 hours  
```bash
ssh-keygen -s /etc/ssh/ca/user_ca -I murali -n murali,ops -V +8h \~/.ssh/id_ed25519.pub  
```
Signed user key id_ed25519-cert.pub: id "murali" serial 0 for murali,ops valid from 2026-12-29T08:00:00 to 2026-12-29T16:00:00  
# sshd_config on servers  
TrustedUserCAKeys /etc/ssh/user_ca.pub  
AuthorizedPrincipalsFile /etc/ssh/principals/%u

### **AR15. A critical application owner demands root access on production. How do you respond as the architect?**

**Say this:** "I separate the need from the request. I find what they must do, then provide that safely – scoped sudo, a break-glass process, and observability – so they do not need unrestricted root."

-   Discover the real need: restart services, read logs, deploy, edit configs.

-   Offer: **sudo rules** for named commands, read-only log access via central logging, deployment via pipeline, time-limited elevated access with approval and session recording.

-   Document the risk acceptance if an exception is granted (owner, duration, compensating controls) and review it regularly. This is the balance between enabling the business and meeting audit requirements.

# Part 15 (Added): System Hardening, Kernel Parameters and Security Standards

This part teaches hardening from **first principles to advanced controls**, then tests it with real-time scenarios. Commands target **RHEL 8**; values are common baseline recommendations – always validate against your own benchmark version and application needs.

### Hardening rollout exceptions

- `net.ipv4.ip_forward=0` can break routers, hypervisors and container hosts.
- Strict `rp_filter=1` can break asymmetric or multi-homed routing.
- Test SSH/PAM changes with a second session and console access before deployment.
- OpenSCAP scan results are point-in-time evidence; monitor configuration drift.

## 15.1 Basics: what hardening means

### **Q111. What is system hardening and why do we do it?**

**Say this:** "Hardening reduces the attack surface and limits the damage of a compromise by removing what is not needed, locking down what remains, and making every change detectable. It is applied in layers – defence in depth – because no single control is enough."

-   **Attack surface:** every installed package, running service, open port, user account and kernel feature is a potential entry point. Remove or disable what you do not need.

-   **Least privilege:** users, services and applications get only the permissions they need (sudo rules, SELinux confinement, file permissions).

-   **Defence in depth:** firewall + authentication + SELinux + auditing + patching + monitoring – if one fails, another stops or detects the attacker.

-   **Secure by default and fail closed:** deny first, allow explicitly.

-   **Detect and respond:** hardening without logging/monitoring only prevents, it does not tell you when someone is trying.

-   **CIA triad:** Confidentiality (encryption, access control), Integrity (AIDE, signed packages, read-only mounts), Availability (patching, resource limits, redundancy).

### **Q112. What are the layers of Linux hardening? Give me a map.**

| **Layer**                 | **Typical controls (RHEL 8)**                                                                                    |
|---------------------------|------------------------------------------------------------------------------------------------------------------|
| Physical / firmware       | BIOS/UEFI password, Secure Boot, disable unused boot devices, iDRAC/iLO on isolated VLAN with strong credentials |
| Bootloader                | GRUB password (grub2-setpassword), restrict console access, FIPS/audit kernel arguments                          |
| Disk / filesystem         | Separate partitions, mount options nodev,nosuid,noexec, LUKS encryption, file permissions, AIDE                  |
| Kernel                    | sysctl hardening, module blacklisting, ASLR, lockdown, mitigations for CPU vulnerabilities                       |
| Accounts / authentication | Password policy (pwquality), lockout (faillock), PAM, sudo least privilege, MFA, no shared accounts              |
| Network                   | firewalld default-deny zones, disable IPv6/unused protocols, sysctl network settings, TLS, SSH hardening         |
| Services / software       | Minimal install, remove unused packages/services, signed repos only, application allowlisting (fapolicyd)        |
| Mandatory access control  | SELinux enforcing, confined services, correct booleans/labels                                                    |
| Audit / logging           | auditd rules, rsyslog forwarding, time sync, log retention                                                       |
| Patching / compliance     | Satellite errata, OpenSCAP scans against CIS/STIG, vulnerability scans, drift control with Ansible               |

## 15.2 Industry standards and frameworks

### **Q113. Which security standards should a Linux architect know and how do they relate?**

| **Standard**                    | **What it is**                                                                                                                                            | **How you use it on Linux**                                                         |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| CIS Benchmarks                  | Consensus configuration guidelines with Level 1 (practical, low impact) and Level 2 (stricter, may affect functionality); Server and Workstation profiles | Baseline for most enterprises; scan with OpenSCAP/CIS-CAT; apply with Ansible roles |
| DISA STIG                       | US DoD Security Technical Implementation Guides; very prescriptive with severity categories CAT I/II/III                                                  | Required for government/defence contracts; OpenSCAP profile stig                    |
| PCI-DSS                         | Payment card industry standard (requirements for systems that store/process card data)                                                                    | Hardening, logging, access control, patching evidence; OpenSCAP profile pci-dss     |
| NIST SP 800-53 / 800-171        | US control catalogues for federal systems and for contractors handling CUI                                                                                | Maps to technical controls: audit, access control, system integrity                 |
| ISO/IEC 27001 / 27002           | Information security management system and controls                                                                                                       | Policy and process level; auditors ask for evidence of technical baselines          |
| HIPAA, GDPR, SOX                | Regulatory (healthcare, privacy, financial reporting)                                                                                                     | Access control, encryption, audit logs, retention                                   |
| Common Criteria / OSPP          | Evaluated protection profile for operating systems                                                                                                        | OpenSCAP profile ospp; FIPS 140 validated crypto modules                            |
| Australian ACSC Essential Eight | Mitigation strategies (patching, application control, restrict admin privileges, etc.)                                                                    | OpenSCAP profile e8                                                                 |

-   **SCAP** (Security Content Automation Protocol) is the machine-readable way these benchmarks are distributed; **OpenSCAP** is the Red Hat scanner and **scap-security-guide (SSG)** provides the profiles.

-   Standards tell you **what** to enforce; your architecture decides **how** (automation, exceptions process, evidence). Document every exception with owner, justification and compensating control.

## 15.3 Hardening step by step (basic to intermediate)

### **Q114. Walk me through hardening a new RHEL 8 server (a practical checklist with commands).**

**1. Minimal footprint and updates**

```bash
dnf group list --installed  
dnf remove -y telnet-server rsh-server ypserv tftp-server xinetd # if present  
systemctl list-unit-files --state=enabled  
```
ss -tulnp # what is listening?  
```bash
dnf update --security -y  
```
# Only trusted, signed repositories: gpgcheck=1 and repo_gpgcheck=1 in /etc/yum.repos.d/\*.repo  
```bash
rpm -qa gpg-pubkey*
```

**2. Filesystem and mount options (separate partitions: /tmp, /var, /var/log, /var/log/audit, /home)**

# /etc/fstab (sample)  
/dev/mapper/vg-tmp /tmp xfs defaults,nodev,nosuid,noexec 0 0  
/dev/mapper/vg-home /home xfs defaults,nodev,nosuid 0 0  
tmpfs /dev/shm tmpfs defaults,nodev,nosuid,noexec 0 0  
```bash
mount -o remount /tmp ; findmnt -no OPTIONS /tmp  
```
rw,nosuid,nodev,noexec,relatime,seclabel  
```bash
find / -xdev -type f -perm -0002 -ls # world-writable files  
find / -xdev -type d -perm -0002 ! -perm -1000 -ls # world-writable dirs without sticky bit  
find / -xdev \\( -nouser -o -nogroup \\) -ls # orphaned files
```

**3. Accounts, passwords and PAM**

# /etc/login.defs  
PASS_MAX_DAYS 90  
PASS_MIN_DAYS 1  
PASS_WARN_AGE 7  
UMASK 027  
# /etc/security/pwquality.conf  
minlen = 14  
dcredit = -1  
ucredit = -1  
lcredit = -1  
ocredit = -1  
retry = 3  
# Account lockout (RHEL 8.2+): /etc/security/faillock.conf  
deny = 5  
unlock_time = 900  
fail_interval = 900  
```bash
# BACK UP PAM CONFIG AND TEST BREAK-GLASS FIRST:
# authselect select sssd with-faillock --force # enable in the PAM stack  
```
awk -F: '($2==""){print $1}' /etc/shadow # accounts with empty password  
awk -F: '($3==0){print $1}' /etc/passwd # UID 0 accounts (should be only root)  
```bash
passwd -l <unused_account> ; chage -E 0 <expired_account>  
```
# Idle timeout for shells: /etc/profile.d/tmout.sh  
readonly TMOUT=900 ; export TMOUT

**4. SSH hardening (/etc/ssh/sshd_config; test with sshd -t and keep a second session open)**

PermitRootLogin no  
PasswordAuthentication no  
PermitEmptyPasswords no  
MaxAuthTries 4  
LoginGraceTime 60  
X11Forwarding no  
AllowAgentForwarding no  
ClientAliveInterval 300  
ClientAliveCountMax 3  
AllowGroups sshusers  
Banner /etc/issue.net  
LogLevel VERBOSE  
# Ciphers/MACs come from the system-wide crypto policy; do not hand-pick unless required  
```bash
update-crypto-policies --show  
```
DEFAULT  
```bash
sshd -T | grep -E "permitrootlogin|passwordauthentication|maxauthtries"  
```
permitrootlogin no  
passwordauthentication no  
maxauthtries 4

**5. Firewall default-deny, SELinux enforcing, time sync and banners**

```bash
# CONFIRM SSH ACCESS AND ROLLBACK FIRST:
# firewall-cmd --set-default-zone=drop ; firewall-cmd --zone=drop --add-service=ssh --permanent ; firewall-cmd --reload  
getenforce ; sestatus | head -3  
```
SELinux status: enabled  
Current mode: enforcing  
```bash
systemctl enable --now chronyd  
echo "Authorized use only. Activity is monitored." > /etc/issue.net ; cp /etc/issue.net /etc/issue
```

**Warning:** Change one control at a time on a test host first. Hardening is the most common cause of "it worked yesterday" incidents – always keep console (iDRAC/iLO/hypervisor) access and a rollback path.

## 15.4 Kernel parameters (sysctl) – concepts and hardening values

### **Q115. What are kernel parameters, how are they set and what are the main hardening values?**

**Say this:** "Kernel parameters are tunables exposed under /proc/sys. I set them persistently in /etc/sysctl.d/\*.conf and apply with sysctl --system. For hardening I focus on network stack behaviour, memory protections and information leaks."

```bash
sysctl -a | wc -l # number of tunables  
sysctl net.ipv4.ip_forward # read one value  
sysctl -w net.ipv4.ip_forward=0 # runtime only (lost at reboot)  
```
vi /etc/sysctl.d/99-hardening.conf # persistent  
```bash
sysctl --system # load all files in order  
sysctl -p /etc/sysctl.d/99-hardening.conf # load one file  
```
# Precedence: /etc/sysctl.d/\* and /usr/lib/sysctl.d/\* loaded in lexical order; later wins

| **Parameter**                                | **Recommended**                                 | **Why it matters / trade-off**                                                                       |
|----------------------------------------------|-------------------------------------------------|------------------------------------------------------------------------------------------------------|
| net.ipv4.ip_forward                          | 0 (1 only on routers, NAT, KVM/container hosts) | Stops the host acting as a router                                                                    |
| net.ipv4.conf.all.send_redirects / default   | 0                                               | Prevents sending ICMP redirects (used for MITM)                                                      |
| net.ipv4.conf.all.accept_redirects / default | 0                                               | Ignore ICMP redirects that could change routes                                                       |
| net.ipv4.conf.all.accept_source_route        | 0                                               | Blocks source-routed packets used to bypass controls                                                 |
| net.ipv4.conf.all.rp_filter                  | 1 (strict) or 2 (loose)                         | Anti-spoofing; strict breaks asymmetric routing/multi-homing – use 2 there                           |
| net.ipv4.conf.all.log_martians               | 1                                               | Logs packets with impossible source addresses                                                        |
| net.ipv4.icmp_echo_ignore_broadcasts         | 1                                               | Mitigates smurf amplification                                                                        |
| net.ipv4.icmp_ignore_bogus_error_responses   | 1                                               | Ignores bogus ICMP errors                                                                            |
| net.ipv4.tcp_syncookies                      | 1                                               | SYN flood protection                                                                                 |
| net.ipv6.conf.all.accept_ra                  | 0 if static IPv6/not used                       | Prevents rogue router advertisements                                                                 |
| kernel.randomize_va_space                    | 2                                               | Full ASLR – makes memory-corruption exploits harder                                                  |
| kernel.kptr_restrict                         | 1 or 2                                          | Hides kernel pointers from unprivileged users                                                        |
| kernel.dmesg_restrict                        | 1                                               | Only root can read the kernel ring buffer                                                            |
| kernel.yama.ptrace_scope                     | 1 (or higher)                                   | Restricts which processes can ptrace others (credential theft)                                       |
| fs.suid_dumpable                             | 0                                               | No core dumps for set-UID programs                                                                   |
| fs.protected_hardlinks / protected_symlinks  | 1                                               | Mitigates link-based attacks in world-writable dirs                                                  |
| kernel.unprivileged_bpf_disabled             | 1                                               | Reduces eBPF attack surface for non-root                                                             |
| net.core.bpf_jit_harden                      | 2                                               | Hardens BPF JIT against spraying                                                                     |
| kernel.sysrq                                 | 0 or a restricted bitmask (e.g. 16)             | Disables magic SysRq; trade-off: it is useful for hung-server diagnosis (see S1) – decide per policy |

# /etc/sysctl.d/99-hardening.conf (example baseline)  
net.ipv4.ip_forward = 0  
net.ipv4.conf.all.send_redirects = 0  
net.ipv4.conf.default.send_redirects = 0  
net.ipv4.conf.all.accept_redirects = 0  
net.ipv4.conf.default.accept_redirects = 0  
net.ipv4.conf.all.accept_source_route = 0  
net.ipv4.conf.all.rp_filter = 1  
net.ipv4.conf.all.log_martians = 1  
net.ipv4.icmp_echo_ignore_broadcasts = 1  
net.ipv4.tcp_syncookies = 1  
kernel.randomize_va_space = 2  
kernel.kptr_restrict = 1  
kernel.dmesg_restrict = 1  
kernel.yama.ptrace_scope = 1  
fs.suid_dumpable = 0  
fs.protected_hardlinks = 1  
fs.protected_symlinks = 1  
  
```bash
sysctl --system | tail -4  
```
\* Applying /etc/sysctl.d/99-hardening.conf ...  
net.ipv4.ip_forward = 0  
kernel.randomize_va_space = 2

### **Q116. How do kernel parameters for performance differ from those for security? Give examples of both.**

| **Goal**                  | **Examples**                                                                                                                                          |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Security                  | See table above: redirects, source routing, ASLR, ptrace, suid_dumpable                                                                               |
| Network performance       | net.core.somaxconn (listen backlog), net.ipv4.tcp_max_syn_backlog, net.core.rmem_max/wmem_max, net.ipv4.tcp_fin_timeout, net.ipv4.ip_local_port_range |
| Memory                    | vm.swappiness, vm.dirty_ratio/vm.dirty_background_ratio, vm.nr_hugepages, vm.overcommit_memory, vm.max_map_count (Elasticsearch)                      |
| File system               | fs.file-max, fs.nr_open, fs.inotify.max_user_watches                                                                                                  |
| Shared memory (databases) | kernel.shmmax, kernel.shmall, kernel.sem                                                                                                              |

-   Rule: **tune with evidence**. Change one parameter, measure, document why, and manage the file in configuration management (tuned profiles are the RHEL-supported way to apply performance sets).

-   Compare the running value with the configured value for drift: sysctl -a \| grep ... vs /etc/sysctl.d.

### **Q117. What are kernel boot parameters and kernel modules, and how do they relate to hardening?**

cat /proc/cmdline  
BOOT_IMAGE=(hd0,msdos1)/vmlinuz-4.18.0-553.el8_10.x86_64 root=/dev/mapper/rhel-root ro crashkernel=auto audit=1 rd.lvm.lv=rhel/root  
```bash
grubby --update-kernel=ALL --args="audit=1 audit_backlog_limit=8192"  
grubby --info=DEFAULT  
```
# Disable unneeded kernel modules (USB storage, uncommon filesystems/protocols)  
cat \> /etc/modprobe.d/hardening.conf \<\<EOF  
install usb-storage /bin/false  
install cramfs /bin/false  
install dccp /bin/false  
install sctp /bin/false  
EOF  
lsmod \| grep usb_storage # empty = not loaded  
# Check CPU vulnerability mitigations  
```bash
grep . /sys/devices/system/cpu/vulnerabilities/*  
```
/sys/devices/system/cpu/vulnerabilities/meltdown:Mitigation: PTI  
/sys/devices/system/cpu/vulnerabilities/spectre_v2:Mitigation: Enhanced IBRS, IBPB: conditional

-   **Boot parameters** are set on the kernel line (audit=1, fips=1, selinux=1, mitigations=); change with grubby (persistent) – never by editing grub.cfg.

-   **Modules:** blacklisting stops autoloading; install \<mod> /bin/false prevents manual loading too. Signed modules/Secure Boot (advanced section) ensure only trusted kernel code runs.

-   **Mitigations trade-off:** turning mitigations off (mitigations=off) gains performance but exposes CPU side-channel risk – generally not acceptable on shared or internet-facing systems.

## 15.5 Compliance scanning and remediation with OpenSCAP

### **Q118. How do you scan a RHEL 8 server against CIS or STIG and remediate findings?**

```bash
dnf install -y openscap-scanner scap-security-guide  
```
ls /usr/share/xml/scap/ssg/content/ \| grep rhel8  
ssg-rhel8-ds.xml  
```bash
oscap info /usr/share/xml/scap/ssg/content/ssg-rhel8-ds.xml | grep -i "Id: xccdf_org.ssgproject.content_profile"  
```
Id: xccdf_org.ssgproject.content_profile_cis  
Id: xccdf_org.ssgproject.content_profile_cis_server_l1  
Id: xccdf_org.ssgproject.content_profile_pci-dss  
Id: xccdf_org.ssgproject.content_profile_stig  
Id: xccdf_org.ssgproject.content_profile_ospp  
  
# Scan (read-only) and create an HTML report  
```bash
oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \\  
```
--results /root/scan.xml --report /root/scan.html /usr/share/xml/scap/ssg/content/ssg-rhel8-ds.xml  
Title Ensure SELinux State is Enforcing  
Rule xccdf_org.ssgproject.content_rule_selinux_state  
Result pass  
Title Set SSH Client Alive Count Max to 3  
Result fail  
Title Ensure /tmp is configured with noexec  
Result fail  
  
# Generate remediation as Ansible/Bash instead of auto-fixing blindly  
```bash
oscap xccdf generate fix --fix-type ansible --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \\  
```
--output /root/cis-remediate.yml /root/scan.xml

-   **Best practice:** scan → review failures → remediate through reviewed Ansible/Satellite policies → rescan. Using oscap --remediate directly on production is risky because it can change settings that break applications.

-   **Satellite** can schedule OpenSCAP policies (Hosts → Compliance) and report compliance per host group – this gives auditors continuous evidence.

-   Keep **exception records** for rules you consciously do not apply (e.g. noexec on /tmp for an installer-heavy host) with compensating controls.

## 15.6 Auditing, integrity, encryption and crypto

### **Q119. How do you configure auditd for security-relevant events?**

# /etc/audit/rules.d/hardening.rules  
```bash
-w /etc/passwd -p wa -k identity  
-w /etc/shadow -p wa -k identity  
-w /etc/group -p wa -k identity  
-w /etc/sudoers -p wa -k scope  
-w /etc/sudoers.d/ -p wa -k scope  
```
-w /var/log/lastlog -p wa -k logins  
```bash
-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -F auid!=unset -k rootcmd  
-a always,exit -F arch=b64 -S init_module,delete_module -k modules  
-a always,exit -F arch=b64 -S adjtimex,settimeofday -k time-change  
```
-e 2 # make rules immutable until reboot  
```bash
augenrules --load ; auditctl -l  
ausearch -k identity -ts today -i  
```
type=PATH msg=audit(12/29/2026 10:14:02) : name=/etc/passwd ...  
type=SYSCALL ... comm=usermod exe=/usr/sbin/usermod auid=murali uid=root key=identity  
# /etc/audit/auditd.conf: protect against loss  
max_log_file = 50  
num_logs = 10  
max_log_file_action = ROTATE  
space_left_action = email  
admin_space_left_action = halt # fail-closed policy (STIG); choose carefully for availability

### **Q120. How do you detect unauthorised file changes (AIDE) and control which programs may run (fapolicyd)?**

```bash
dnf install -y aide  
aide --init  
```
mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz  
# daily check from cron/systemd timer  
```bash
aide --check  
```
AIDE found differences between database and filesystem!!  
Changed entries: f \> ... : /etc/ssh/sshd_config  
Total number of entries: 158220 Changed entries: 1  
```bash
aide --update # accept legitimate changes after review  
```
  
```bash
dnf install -y fapolicyd ; systemctl enable --now fapolicyd  
fapolicyd-cli --list | head -3  
```
1. allow perm=any all : all trust=1  
# Allow only trusted (RPM-installed) binaries; unknown binaries in /tmp are denied

-   Store the AIDE database and reports **off-host or read-only** – an attacker with root can otherwise update it.

-   Use AIDE for configuration/binary integrity and auditd for who-did-what; they complement each other.

### **Q121. What are FIPS mode and system-wide crypto policies?**

```bash
update-crypto-policies --show  
```
DEFAULT  
```bash
# TEST CLIENT COMPATIBILITY FIRST: update-crypto-policies --set FUTURE # stricter (e.g. no SHA-1, RSA >= 3072 bits)  
# REBUILD/TEST AND VERIFY FIPS SUPPORT FIRST: fips-mode-setup --enable ; reboot  
fips-mode-setup --check  
```
FIPS mode is enabled.  
cat /proc/sys/crypto/fips_enabled  
1

-   **Crypto policies** (LEGACY, DEFAULT, FUTURE, FIPS) set allowed protocols/ciphers for OpenSSL, GnuTLS, NSS, OpenSSH, Kerberos in one place instead of per-application settings.

-   **FIPS mode** enforces FIPS 140 validated cryptographic modules; required by some regulations. It disables non-approved algorithms (MD5 for auth, old ciphers), so test old applications, Java versions and SSH keys before enabling; enable at **install time** if possible (re-enabling later needs key regeneration).

## 15.7 Advanced hardening topics

### **Q122. What advanced controls would you recommend for a high-security environment?**

| **Control**                       | **What it does**                                                                     | **Key commands / notes**                                                                                       |
|-----------------------------------|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| SELinux confined users / MLS      | Restricts what users can do even as non-root; MLS for classified data                | semanage login -a -s user_u appuser; semanage user -l                                                          |
| Secure Boot + signed modules      | Boot chain and kernel modules must be signed; blocks unsigned rootkits               | mokutil --sb-state → SecureBoot enabled; modinfo -F sig_id \<module>                                           |
| Kernel lockdown                   | Prevents root from modifying the running kernel (e.g. via /dev/mem)                  | cat /sys/kernel/security/lockdown → none \[integrity\] confidentiality                                         |
| Disk encryption (LUKS) + NBDE     | Protects data at rest; Clevis/Tang unlocks automatically when on the trusted network | cryptsetup luksFormat, clevis luks bind -d /dev/sdb1 tang '{"url":"http://tang.example.com"}'                  |
| TPM / IMA / measured boot         | Integrity measurement and remote attestation of what ran                             | Keylime for attestation; IMA policy in kernel args                                                             |
| USBGuard                          | Allow-list of USB devices (data exfiltration / BadUSB)                               | usbguard list-devices, usbguard generate-policy                                                                |
| nftables / micro-segmentation     | Host firewall rules per application tier; default deny egress for sensitive servers  | nft list ruleset; firewalld rich rules / policies                                                              |
| Namespaces and cgroups limits     | Isolate and cap resources of services and containers                                 | systemd-run --scope -p MemoryMax=1G; unit hardening: NoNewPrivileges=yes, ProtectSystem=strict, PrivateTmp=yes |
| Certificate-based SSH and bastion | Short-lived credentials, central revocation, session recording                       | See AR14                                                                                                       |
| Compliance as code                | Hardening expressed as Ansible roles + OpenSCAP in CI/CD                             | Continuous scanning, auditable pull requests                                                                   |
| Immutable infrastructure          | Rebuild instead of patching in place; no interactive changes                         | Image Builder + Satellite + Ansible (AR1)                                                                      |

# systemd service sandboxing check  
systemd-analyze security httpd.service \| tail -5  
→ Overall exposure level for httpd.service: 8.2 EXPOSED :-(  
# Add to the unit drop-in (systemctl edit httpd):  
\[Service\]  
NoNewPrivileges=yes  
ProtectSystem=strict  
ProtectHome=yes  
PrivateTmp=yes  
CapabilityBoundingSet=CAP_NET_BIND_SERVICE  
systemd-analyze security httpd.service \| tail -1  
→ Overall exposure level for httpd.service: 3.4 OK :-)

### **Q123. How do you roll out hardening safely to 800 servers without causing outages?**

-   **Baseline first:** scan everything, group findings by risk and by application impact; do not start with "apply all".

-   **Pilot:** apply to Dev, then a canary subset of Prod; monitor for 1–2 weeks; document application-specific exceptions.

-   **Automate:** Ansible roles per control group with --check --diff first; tag high-risk controls (noexec, FIPS, SSH, PAM lockout) to roll separately.

-   **Safety nets:** console access, snapshot/rollback, a break-glass account, staged change windows, automatic rollback if the health check fails.

-   **Govern:** exception process with expiry dates, monthly compliance report, and drift detection so the baseline stays true.

## 15.8 Real-time hardening scenarios

### **HS1. After applying the CIS baseline, the application team reports that a Docker/KVM host lost network connectivity for containers/VMs. Why?**

```bash
sysctl net.ipv4.ip_forward  
```
net.ipv4.ip_forward = 0 \<-- hardening set it to 0  
```bash
nmcli connection show | head -3  
```
virbr0 bridge virbr0  
```bash
journalctl -u libvirtd | grep -i forward  
```
# Fix: hosts that must route/NAT are an exception to the baseline  
```bash
echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-virt-forward.conf  
sysctl --system | grep ip_forward  
```
net.ipv4.ip_forward = 1

-   Baselines assume a general server; **hypervisor, container, router and VPN hosts need forwarding**. Create a role-specific override with a lower-numbered/higher-priority file and document it as an approved exception.

### **HS2. After enabling strict reverse-path filtering (rp_filter=1), a multi-homed server is unreachable on its second network. What do you do?**

```bash
sysctl -a | grep rp_filter | head -4  
```
net.ipv4.conf.all.rp_filter = 1  
net.ipv4.conf.ens224.rp_filter = 1  
```bash
nstat -az | grep -i RPFilter  
```
IpExtInMartians 0 / TcpExtIPReversePathFilter 142 \<-- packets dropped by rp_filter  
# Fix: loose mode for asymmetric/multi-homed hosts, plus policy routing (N2)  
```bash
sysctl -w net.ipv4.conf.all.rp_filter=2 ; sysctl -w net.ipv4.conf.ens224.rp_filter=2
```

### **HS3. Mounting /tmp with noexec broke a vendor installer and a Java application that extracts native libraries into /tmp. How do you handle it?**

-   **Short term:** run the installer with a different temp directory (TMPDIR=/var/tmp/install on a filesystem allowed to execute, or -Djava.io.tmpdir=/opt/app/tmp).

-   **Long term:** keep noexec on /tmp and /dev/shm; give the application its own dedicated directory with correct SELinux context; if an exception is unavoidable, document it with compensating controls (fapolicyd, AIDE, monitoring).

-   Never remove the control globally because one installer needs it.

```bash
mount | grep " /tmp "  
```
/dev/mapper/vg-tmp on /tmp type xfs (rw,nosuid,nodev,noexec,relatime,seclabel)  
./installer.bin  
bash: ./installer.bin: Permission denied  
```bash
mount -o remount,exec /tmp # temporary, during the install window only  
```
# ... install ...  
```bash
mount -o remount,noexec /tmp
```

### **HS4. An account lockout storm: after enabling faillock, many service accounts and users are locked every morning. Why and how do you fix it?**

```bash
faillock  
```
svc_backup:  
When Type Source Valid  
2026-12-29 02:00:11 RHOST 10.1.4.20 V  
2026-12-29 02:00:13 RHOST 10.1.4.20 V  
2026-12-29 02:00:15 RHOST 10.1.4.20 V  
```bash
journalctl -u sshd | grep -i "authentication failure" | tail -3  
faillock --user svc_backup --reset  
```
# Tune: /etc/security/faillock.conf  
deny = 5  
fail_interval = 900  
unlock_time = 900  
even_deny_root  
root_unlock_time = 900

-   Cause: a scheduled job with an expired password/old key retries and trips the lockout; also password-guessing or monitoring tools.

-   **Fix:** correct the failing job (key-based auth, service account excluded from interactive PAM via a dedicated Match or by using non-interactive accounts), keep lockout for humans, and alert on repeated lockouts as a security signal.

### **HS5. Enabling FIPS mode breaks SSH logins from old clients and an old Java application. How do you plan and fix it?**

```bash
fips-mode-setup --check  
```
FIPS mode is enabled.  
```bash
ssh -v oldclient-host  
```
debug1: kex_exchange_identification: ... no matching key exchange method found  
Their offer: diffie-hellman-group1-sha1  
keytool -list -keystore /opt/app/jks 2>&1 \| head -2  
java.security.NoSuchAlgorithmException: MD5 not available (FIPS)

-   **Plan before enabling:** inventory clients, Java versions, key types (use ECDSA/RSA ≥ 2048, ED25519 is **not** FIPS-approved on many versions – verify), certificates and apps using MD5/SHA-1.

-   **Fix:** upgrade/replace clients and libraries, regenerate keys and keystores with approved algorithms; **do not** relax FIPS just to keep legacy alive – use a gateway or isolated legacy network if business requires.

-   Test in a clone first; roll back by fips-mode-setup --disable and reboot only as a last resort.

### **HS6. A STIG scan reports a CAT I finding: "empty passwords are accepted". How do you investigate and prove it is fixed?**

```bash
grep -rn nullok /etc/pam.d/ /etc/authselect/ 2>/dev/null  
```
/etc/pam.d/system-auth:auth sufficient pam_unix.so nullok try_first_pass  
awk -F: '($2==""){print $1}' /etc/shadow  
testacct  
# Fix  
```bash
passwd -l testacct  
authselect select sssd --force # regenerate; ensure nullok is not enabled (without-nullok feature)  
authselect enable-feature without-nullok  
grep -c nullok /etc/pam.d/system-auth  
```
0  
```bash
oscap xccdf eval --rule xccdf_org.ssgproject.content_rule_no_empty_passwords --profile stig ... | grep Result  
```
Result pass

-   Evidence for auditors: before/after commands, rescan result, change ticket, and a note on how it is enforced going forward (configuration management).

### **HS7. AIDE reports changes in /usr/bin overnight but no patching was scheduled. What is your response?**

```bash
aide --check | grep -E "Changed|/usr/bin"  
```
changed: /usr/bin/sudo  
```bash
rpm -V sudo  
```
S.5....T. /usr/bin/sudo \<-- size, md5 and mtime differ from the RPM database  
```bash
rpm -qf /usr/bin/sudo ; dnf reinstall sudo # only after evidence is preserved  
ausearch -f /usr/bin/sudo -ts yesterday -i | tail -3
```

-   Treat as **potential compromise** (X1): preserve evidence, isolate, check who/what modified the file (auditd), compare against a trusted RPM, rebuild if confirmed. If a legitimate process changed it (for example an unmanaged patch), fix the process and update the AIDE database after review.

### **HS8. Auditors flag that core dumps may contain passwords and customer data. How do you control core dumps?**

```bash
sysctl fs.suid_dumpable  
```
fs.suid_dumpable = 0  
ulimit -c  
0  
# Limit core size for everyone: /etc/security/limits.d/50-core.conf  
\* hard core 0  
# systemd-coredump: /etc/systemd/coredump.conf.d/disable.conf  
\[Coredump\]  
Storage=none  
ProcessSizeMax=0  
coredumpctl list  
No coredumps found.

-   Trade-off: disabling dumps hurts debugging – enable them **selectively** for specific services into an encrypted, access-controlled location with short retention when support needs them (kdump vmcore handling follows the same rule).

### **HS9. A security hardening change to sshd_config locked all admins out. What is your recovery and what process prevents it?**

-   **Recovery:** out-of-band console (iDRAC/iLO/hypervisor) → login as break-glass account → restore the backed-up sshd_config → sshd -t → systemctl restart sshd. Check journalctl -u sshd for the exact error.

-   **Prevention:** edit via configuration management with validate: sshd -t -f %s, keep an existing session open while testing a new one, apply in small batches, use Match blocks for exceptions, and keep a documented break-glass path.

```bash
sshd -t  
```
/etc/ssh/sshd_config line 58: Bad configuration option: PermitRootlogin  
/etc/ssh/sshd_config: terminating, 1 bad configuration options  
# Ansible safe edit  
- ansible.builtin.lineinfile:  
path: /etc/ssh/sshd_config  
regexp: "^#?PermitRootLogin"  
line: "PermitRootLogin no"  
validate: "/usr/sbin/sshd -t -f %s"

### **HS10. Auditd is filling /var/log/audit and the server halts (admin_space_left_action = halt). How do you balance security and availability?**

```bash
df -h /var/log/audit  
```
/dev/mapper/vg-audit 4.0G 3.9G 100M 98% /var/log/audit  
```bash
auditctl -s | grep -E "lost|backlog"  
```
lost 0 backlog 12  
```bash
ausearch --start today -m EXECVE | wc -l  
```
2410388 \<-- very chatty execve rule  
# Fix: dedicated larger LV (10-20 GB), tuned rules, forward logs centrally  
max_log_file = 100 ; num_logs = 15 ; max_log_file_action = ROTATE  
space_left_action = email ; admin_space_left_action = single

-   Use halt only where policy demands fail-closed (e.g. STIG on high-classification systems) and engineer the capacity (separate partition, forwarding, alerts at 75%). Otherwise single/suspend plus alerts.

-   Reduce noise: audit what matters (privileged commands, identity files, module loading, time changes) and exclude known-benign high-volume events with -F filters.

### **HS11. After mitigations for CPU vulnerabilities were enabled, a database server lost 12% throughput. Can you turn them off?**

```bash
grep . /sys/devices/system/cpu/vulnerabilities/*  
```
spectre_v2: Mitigation: Retpolines; IBPB: conditional; IBRS_FW; STIBP: conditional  
mds: Mitigation: Clear CPU buffers; SMT vulnerable  
cat /proc/cmdline \| grep -o "mitigations=\[a-z,\]\*"  
# (not set = default mitigations)  
lscpu \| grep -i "model name"

-   **Answer:** do not disable globally. Options: update microcode/BIOS and kernel (newer CPUs have hardware mitigations with less overhead), isolate the DB on dedicated hardware, tune the workload, or accept the risk only on **single-tenant, isolated, non-internet-facing** hosts with a signed risk acceptance. Measure before/after with the real workload.

### **HS12. A vendor requires a third-party kernel module (storage HBA driver) but Secure Boot is enforced. How do you proceed?**

```bash
mokutil --sb-state  
```
SecureBoot enabled  
modprobe vendor_hba  
modprobe: ERROR: could not insert 'vendor_hba': Required key not available  
dmesg \| grep -i "module verification"  
Loading of unsigned module is rejected  
# Fix: sign the module with an enrolled key (MOK)  
```bash
openssl req -new -x509 -newkey rsa:2048 -keyout mok.priv -outform DER -out mok.der -nodes -days 3650 -subj "/CN=Corp module signing/"  
mokutil --import mok.der # reboot and enrol in the MOK manager  
```
/usr/src/kernels/$(uname -r)/scripts/sign-file sha256 mok.priv mok.der /lib/modules/$(uname -r)/extra/vendor_hba.ko

-   Prefer vendor-signed or **kmod/DKMS packages with signing** and certified drivers for your RHEL minor; disabling Secure Boot is the weakest answer. Keep the private signing key in a protected build system, not on servers.

### **HS13. Design the security baseline and its governance for a mixed RHEL 7/8/9 estate under PCI-DSS. What would you present to the architecture board?**

-   **Scope:** identify cardholder-data systems; segment them (network + dedicated host groups/content views) so the strict baseline applies where needed and a lighter baseline elsewhere.

-   **Baseline:** CIS Level 1 server for all, CIS Level 2/PCI profile for in-scope hosts; kernel/sysctl, SSH, PAM, auditd, FIPS where required; RHEL 7 treated as exception with compensating controls and a migration date.

-   **Evidence:** OpenSCAP policies in Satellite, centralised logs with retention (≥ 1 year, 3 months immediately available), patch SLAs (critical within 30 days or per policy), quarterly access reviews.

-   **Process:** exception register, change control, drift detection, yearly penetration test, incident response runbooks.

-   **Metrics:** compliance % per profile, mean time to patch criticals, number of open exceptions, audit findings closed on time.

# Final Revision Checklist

Key points to revisit just before the interview:

-   **Boot/recovery:** GRUB2 files, rescue vs emergency, rd.break root reset, dracut, kernel panic steps.

-   **Storage:** LVM create/extend/restore, XFS cannot shrink, pvmove, multipath, RAID levels, mdadm and Dell/HPE disk replacement.

-   **Network:** nmcli, bonding modes (1 and 4), firewalld, tcpdump/mtr.

-   **Security:** SELinux (never disable), sudo, ACLs, SSH hardening, limits/sysctl.

-   **Operations:** patching procedure with pre/post checks, Leapp upgrade, systemd, chrony, cron, logs.

-   **Performance:** USE method, vmstat/iostat/sar, D and Z states.

-   **Satellite:** Library → LCE, content view publish/promote, activation key, errata, Capsule, REX.

-   **Always:** snapshot/backup first, change record, validate, document, and mention prevention.

-   **Senior scenarios (Part 14):** hung df -h with many NFS mounts, read-only FS, dracut/GRUB failures, bond flapping, compromise response, OOM, patch rollback, iDRAC/iLO hardware faults, Satellite troubleshooting, P1 incident leadership.

-   **Architect scenarios (14.11) and Hardening (Part 15):** golden image pipeline, DR (RPO/RTO), fencing/split-brain, NUMA/hugepages, rolling patching, certificate lifecycle, CIS/STIG/PCI, sysctl baseline, OpenSCAP, auditd/AIDE, FIPS and crypto policies, Secure Boot, safe rollout of hardening.


## Part 16: Independent Platform and Recovery Runbooks (Choose One Path Only)

The following runbooks deliberately keep **filesystem**, **storage layout**, **firmware**, **OS release**, and **hardware platform** separate. Determine the actual environment before selecting a procedure. Commands are examples, not a script to run end-to-end.

### 16.1 XFS data filesystem on LVM: offline recovery

1. Confirm backup and stop application writes. Identify the LV and filesystem.
2. Resolve underlying storage errors before filesystem repair. Unmount, run the no-modify check, then repair only if necessary.

```bash
findmnt -no SOURCE,FSTYPE /data
lvs -a -o+devices
journalctl -k -p err --no-pager
umount /data
xfs_repair -n /dev/datavg/datalv
# Approved repair only after backup:
# xfs_repair /dev/datavg/datalv
mount /data
```

### 16.2 ext4 data filesystem on LVM: offline recovery

```bash
findmnt -no SOURCE,FSTYPE /data
lvs -a -o+devices
umount /data
e2fsck -fn /dev/datavg/datalv
# Approved repair only after backup:
# e2fsck -f /dev/datavg/datalv
mount /data
```

### 16.3 XFS on a non-LVM partition: offline recovery

```bash
lsblk -f
findmnt -no SOURCE,FSTYPE /data
umount /data
xfs_repair -n /dev/sdb1
# Approved repair only after backup:
# xfs_repair /dev/sdb1
mount /data
```

### 16.4 ext4 on a non-LVM partition: offline recovery

```bash
lsblk -f
findmnt -no SOURCE,FSTYPE /data
umount /data
e2fsck -fn /dev/sdb1
# Approved repair only after backup:
# e2fsck -f /dev/sdb1
mount /data
```

### 16.5 RHEL 6 legacy administration

Use SysV init, legacy GRUB, `yum`, and `ntpd` according to the installed release and vendor support status. Do not substitute RHEL 8 systemd/GRUB2 repair commands.

```bash
cat /etc/redhat-release
service sshd status
chkconfig --list
cat /boot/grub/grub.conf
```

### 16.6 RHEL 7 administration

RHEL 7 uses systemd and GRUB2 but its package/network/upgrade behavior differs from RHEL 8. Validate the installed minor version before using Leapp.

```bash
cat /etc/redhat-release
systemctl --failed
yum repolist
nmcli connection show
```

### 16.7 RHEL 8 administration

RHEL 8 uses systemd, GRUB2 with BLS entries in common configurations, DNF and NetworkManager.

```bash
cat /etc/redhat-release
systemctl --failed
dnf repolist
nmcli connection show
ls /boot/loader/entries/
```

### 16.8 Physical Dell PowerEdge: RAID failure

1. Identify PERC controller, virtual disk and exact enclosure/slot. Confirm array redundancy and backup before touching hardware.
2. Locate the failed disk LED, coordinate a correct replacement, and monitor rebuild until optimal. Never remove a second disk from a degraded RAID 5.

```bash
perccli64 /c0 show
perccli64 /c0/vall show
perccli64 /c0/eall/sall show
# Example only: verify enclosure 32 and slot 2 before locating
# perccli64 /c0/e32/s2 start locate
```

### 16.9 Physical HPE ProLiant: Smart Array failure

1. Identify controller, array, failed drive bay and predictive errors through iLO/SSA.
2. Confirm hot-swap eligibility and backup; replace only the confirmed failed drive and monitor recovery.

```bash
ssacli ctrl all show config
ssacli ctrl slot=0 pd all show status
ssacli ctrl slot=0 ld all show status
```

### 16.10 VMware VM: missing disk or boot failure

1. Inspect vCenter disk attachment, SCSI controller, datastore capacity, snapshot chain and VM firmware setting.
2. Use the VM console and matching rescue media. Never assume physical PERC/Smart Array tools are relevant to a virtual disk.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
journalctl -k -p err --no-pager
findmnt -a
```

### 16.11 Public-cloud VM: expanded disk or boot failure

1. Confirm the provider's managed disk identity and snapshot/backup. Cloud disk naming may use NVMe or virtio rather than `/dev/sdX`.
2. Follow the provider rescue-console process, then choose the actual partition, LVM and filesystem path.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,PTTYPE,FSTYPE,MOUNTPOINTS
blkid
findmnt -a
```

**Always validate:** firmware mode, OS version, physical versus virtual platform, disk identity, filesystem type and LVM use **before** choosing a repair command.


## Part 17: Command Safety Audit and Release-Specific Caveats

### Severity: critical, do not run blindly

| Area | Unsafe pattern | Correct operational rule |
|---|---|---|
| Disk/RAID | `pvcreate`, `mkfs`, `dd of=/dev/...`, `mdadm --create`, foreign-config clear/import | Confirm WWID/serial and backup; these can overwrite partition, RAID or filesystem metadata. |
| Filesystem repair | `xfs_repair`, `e2fsck -y` | Unmount first; diagnose storage I/O failures; use no-modify checks and backups. `xfs_repair -L` may discard log transactions and is last resort only. |
| LVM shrink/remove | `lvreduce`, `lvremove`, `lvconvert --merge`, `vgcfgrestore` | Verify filesystem, data usage, snapshot and VG metadata archive. XFS cannot shrink. |
| Boot | `grub2-install`, `grub2-mkconfig`, `dd` MBR restore | BIOS and UEFI are separate. Never install unsigned BIOS-style GRUB on Secure Boot UEFI. Confirm the installed RHEL minor version's GRUB config path. |
| NFS | `no_root_squash`, `async`, force/lazy unmount | Prefer `root_squash,sync`. Forced unmount with active writers risks I/O loss; fix server/network first. |
| Security | `--insecure`, FIPS toggle, `authselect --force`, lock root, firewall default drop | Do not bypass TLS; test authentication, crypto compatibility, break-glass and out-of-band access before applying. |
| Patching | `dnf history undo`, `leapp upgrade` | Transaction undo is not guaranteed rollback. Leapp requires a supported source/target and resolved inhibitors; use tested backup/restore. |
| Hardware | Dell PERC vs HPE SSA, physical drive replacement | Confirm exact enclosure/slot, controller and RAID state; do not transfer commands between vendors. |
| Virtual/cloud | VMDK expansion vs SAN LUN vs NVMe cloud disk | Verify device identity and snapshot scope; guest disk names may change. |

### RHEL 6

Legacy GRUB, SysV init and `yum` workflows require their own procedures. RHEL 8 `dnf`, BLS, `grubby` and GRUB2 repair commands must not be assumed compatible. RHEL 6 is an unsupported legacy environment for most standard support arrangements; plan migration and confirm vendor support.

### RHEL 7

Uses GRUB2 and systemd, but repository naming, network configuration, rescue mount paths and supported upgrade tooling differ from RHEL 8. Verify the exact minor release before Leapp.

### RHEL 8

Use `dnf`, NetworkManager and RHEL 8-specific GRUB/BLS procedures. Rescue media commonly mounts installed root at `/mnt/sysroot`, but always confirm the path shown by the rescue environment. UEFI ESP configuration may be a forwarding stub; do not overwrite it.

### Safe preflight checklist (read-only)

```bash
cat /etc/redhat-release
uname -r
if [ -d /sys/firmware/efi ]; then echo UEFI; else echo BIOS; fi
lsblk -o NAME,SIZE,MODEL,SERIAL,PTTYPE,FSTYPE,MOUNTPOINTS
blkid
findmnt -a
pvs
vgs
lvs -a -o+devices
systemctl --failed
journalctl -b -p err --no-pager
```

### Vendor references for the review

- Red Hat RHEL 8, *Managing file systems*: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/epub/managing_file_systems/repairing-an-ext2-ext3-or-ext4-file-system-with-e2fsck_checking-and-repairing-a-file-system
- Red Hat RHEL 8, *Managing, monitoring, and updating the kernel*: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/pdf/managing_monitoring_and_updating_the_kernel/installing-the-kernel_assembly_the-linux-kernel
- Red Hat RHEL 8, *Upgrading from RHEL 7 to RHEL 8*: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/upgrading_from_rhel_7_to_rhel_8/planning-an-upgrade_upgrading-from-rhel-7-to-rhel-8
- Red Hat RHEL 8, *Deploying an NFS server*: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/deploying_different_types_of_servers/deploying-an-nfs-server_deploying-different-types-of-servers
