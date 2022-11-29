# Mounting/Unmounting Filesystems
* In PowerShell (Admin)
```Powershell
PS C:\Users\user> # list all disks attached in Windows
PS C:\Users\user> wmic diskdrive list brief
Caption                             DeviceID            Model                               Partitions  Size
INTEL SSDSCKKF256H6 SATA 256GB      \\.\PHYSICALDRIVE0  INTEL SSDSCKKF256H6 SATA 256GB      3           256052966400
Seagate Expansion SCSI Disk Device  \\.\PHYSICALDRIVE1  Seagate Expansion SCSI Disk Device  2           1000202273280

PS C:\Users\user> # mount the desired disk partition
PS C:\Users\user> wsl --mount \\.\PHYSICALDRIVE1 --partition 2
The disk \\.\PHYSICALDRIVE1 was successfully mounted under the name 'PHYSICALDRIVE1p2'. The mountpoint can be found under the path pointed to by the automount setting (default: /mnt/wsl).
To unmount and detach the disk, run 'wsl --unmount \\.\PHYSICALDRIVE1'.
```
* Open the WSL Linux shell (files can be accessed from the Windows Explorer too).
* Close the WSL and unmount the filesystem.
```Powershell
PS C:\Users\user> # unmount the partition after closing the Linux shell
PS C:\Users\user> wsl --unmount \\.\PHYSICALDRIVE1
```
