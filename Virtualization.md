# Scripts
## Apply all commits from a list
* Given a list of sha1 in `/tmp/commits.txt`
* [apply_cherry.sh](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/apply_cherry.sh)

## Detach all devices from a IOMMU group
* `./auto_detach.sh <device>`
* [auto_detach.sh](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/auto_detach.sh)
* [vfio.sh - better option I think](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/vfio.sh)

## Attach/Detach devices from any virtual machine
* Script lists devices allowed to be attached/detached
* `./auto.sh <vm name> attach_devices`
* `./auto.sh <vm name> detach_devices`
* [auto.sh](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/auto.sh)

## Perf
* Attaches perf to an existing virtual machine
* `./run_perf.sh <vm name>`
* [run_perf.sh](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/run_perf.sh)

## Check if commit is downstream =
* Given a list of commits (hardcoded), check if any is missing downstream.
* [search_get_titles.sh](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/search_git_titles.sh)

## Blacklist nouveau
```Shell
#!/bin/sh

ETCCFG=/etc/modprobe.d/blacklist-nouveau.conf

set -x
echo "blacklist nouveau" > $ETCCFG
echo "options nouveau modeset=0" >> $ETCCFG

update-initramfs -u
```

## VFIO notes
```Shell
$ make clean && make -j80 && make -j80 modules && make -j80 modules_install && make -j80 install && cd /boot && kexec -l vmlinuz-4.12.0+ --initrd initramfs-4.12.0+.img && kexec -e
$ make -j80 && make -j80 modules &&  cd ../; tar cf - linux/ | ssh root@9.40.193.134 tar xf - -C /home/; cd linux
$ make -j80 modules_install && make -j80 install && cd /boot && kexec -l vmlinuz-4.13.0-rc1+ --initrd initramfs-4.13.0-rc1+.img && kexec -e
$ make -j80 modules_install && make -j80 install && cd /boot && kexec -l vmlinuz-4.12.0-zivi+ --initrd initramfs-4.12.0-zivi+.img && kexec -e
$ make -j80 modules_install && make -j80 install && cd /boot && kexec -l vmlinuz-4.12.0+ --initrd initramfs-4.12.0+.img && kexec -e
$ # strace with -ff (trace threads)
$ strace -ff -o strace.out /root/qemu/build/ppc64-softmmu/qemu-system-ppc64 -vga none -nographic -enable-kvm -M pseries -cpu host -cdrom ubuntu-17.04-server-ppc64el.iso
$ ./qemu-system-ppc64 -vga none -nographic -enable-kvm -M pseries -cpu host -cdrom ubuntu-17.04-server-ppc64el.iso -trace events=trace-events 2> trace.out

$ qemu-system-ppc64 -machine accel=kvm \
  -name guest=centosalt73,debug-threads=on -S \
  -machine pseries-2.7,accel=kvm,usb=off -cpu host \
  -m 32768 -realtime mlock=off -smp 32,sockets=1,cores=4,threads=8 \
  -uuid 8a55c789-35ec-4988-b22d-7cb13306a235 -rtc base=utc -no-shutdown \
  -boot menu=off,strict=on -device pci-ohci,id=usb,bus=pci.0,addr=0x3 \
  -device spapr-vscsi,id=scsi0,reg=0x2000 -drive file=/root/centosalt73.qcow2.snap0,format=qcow2,if=none,id=drive-scsi0-0-0-0 \
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
  -device virtio-net-pci,id=net0,mac=52:54:00:77:44:05,bus=pci.0,addr=0x5 \
  -nographic -vga none -device usb-kbd,id=input0,bus=usb.0,port=1 \
  -device usb-mouse,id=input1,bus=usb.0,port=3 \
  -device vfio-pci,host=0001:03:00.0,id=hostdev0,bus=pci.0,addr=0x1,rombar=0 \
  -device virtio-balloon-pci,id=balloon0,bus=pci.0,addr=0x6 \
  -msg timestamp=on -trace events=trace-events 2>trace.out
(gdb) bt
#0  vfio_region_write (opaque=0x11a6cc20, addr=192, data=201064456, size=4) at /root/systap/q2/qemu-devel/hw/vfio/common.c:102
#1  0x00000000100b816c in memory_region_write_accessor (mr=0x11acbd00, addr=192, value=0x3fffae5bde88, size=4, shift=0, mask=4294967295, attrs=...) at /root/systap/q2/qemu-devel/memory.c:526
#2  0x00000000100b8508 in access_with_adjusted_size (addr=192, value=0x3fffae5bde88, size=4, access_size_min=1, access_size_max=4, access=0x100b8014 <memory_region_write_accessor>, mr=0x11acbd00, attrs=...)
    at /root/systap/q2/qemu-devel/memory.c:592
#3  0x00000000100bb8dc in memory_region_dispatch_write (mr=0x11acbd00, addr=192, data=201064456, size=4, attrs=...) at /root/systap/q2/qemu-devel/memory.c:1319
#4  0x000000001001cb20 in address_space_write_continue (as=0x10be18d0 <address_space_memory>, addr=1104343466176, attrs=..., buf=0x3fffb4000028 "\b", len=8, addr1=192, l=4, mr=0x11acbd00)
    at /root/systap/q2/qemu-devel/exec.c:2748
#5  0x000000001001cda0 in address_space_write (as=0x10be18d0 <address_space_memory>, addr=1104343466176, attrs=..., buf=0x3fffb4000028 "\b", len=8) at /root/systap/q2/qemu-devel/exec.c:2805
#6  0x000000001001d2e8 in address_space_rw (as=0x10be18d0 <address_space_memory>, addr=1104343466176, attrs=..., buf=0x3fffb4000028 "\b", len=8, is_write=true) at /root/systap/q2/qemu-devel/exec.c:2907
#7  0x00000000100b3144 in kvm_cpu_exec (cpu=0x3fffae5c0010) at /root/systap/q2/qemu-devel/kvm-all.c:2042
#8  0x000000001008e2b0 in qemu_kvm_cpu_thread_fn (arg=0x3fffae5c0010) at /root/systap/q2/qemu-devel/cpus.c:1120
#9  0x00003fffb7a78728 in start_thread () from /lib64/libpthread.so.0
#10 0x00003fffb70cd210 in clone () from /lib64/libc.so.6

$ dd if=/dev/sdb8 of=/admntest/sdc8/test.img bs=1M count=1500
$ qemu-system-ppc64 -cpu host -enable-kvm -nodefaults -m 2048 \
  -nographic -vga none -drive file=/root/systap/sms2p2-rhel7_3le.raw,format=raw,if=none,id=hd0 \
  -device virtio-blk,drive=hd0,bootindex=0 -device virtio-scsi-pci,id=scsi \
  -chardev stdio,id=conmon,mux=on,signal=off -mon conmon -device spapr-vty,chardev=conmon \
  -netdev user,id=hostnet0 -device virtio-net-pci,netdev=hostnet0 \
  -device vfio-pci,host=0001:03:00.0,id=hostdev2,bus=pci.0,addr=0x4,rombar=0,x-no-mmap=false
$ /usr/bin/qemuppc -machine accel=kvm -name guest=centosalt73 -machine pseries-2.7,accel=kvm,usb=off \
  -cpu host -m 32768 -realtime mlock=off -smp 32,sockets=1,cores=4,threads=8 \
  -uuid 8a55c789-35ec-4988-b22d-7cb13306a235 -rtc base=utc -no-shutdown -boot menu=off,strict=on \
  -device pci-ohci,id=usb,bus=pci.0,addr=0x3 \
  -device spapr-vscsi,id=scsi0,reg=0x2000 \
  -drive file=/root/centosalt73.qcow2.snap0,format=qcow2,if=none,id=drive-scsi0-0-0-0 \
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
  -device virtio-net-pci,id=net0,mac=52:54:00:77:44:05,bus=pci.0,addr=0x5 \
  -nographic -vga none \
  -device usb-kbd,id=input0,bus=usb.0,port=1 \
  -device usb-mouse,id=input1,bus=usb.0,port=3 \
  -device vfio-pci,host=0001:03:00.0,id=hostdev0,bus=pci.0,addr=0x1,rombar=0,x-no-mmap=false \
  -device virtio-balloon-pci,id=balloon0,bus=pci.0,addr=0x6 \
  -msg timestamp=off
$ sudo qemu-system-ppc64 -cpu host -nodefaults -nographic -vga none -enable-kvm -m 4096 \
  -device spapr-vscsi,id=scsi0,reg=0x2000 \
  -drive file=centos.qcow2,format=qcow2,if=none,id=drive-scsi0-0-0-0 \
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
  -chardev stdio,id=conmon,mux=on,signal=off \
  -mon conmon \
  -device spapr-vty,chardev=conmon \
  -netdev user,id=hostnet0 -device virtio-net-pci,netdev=hostnet0 \
  -cdrom CentOS-7-AltArch-ppc64-Minimal-1611.iso
$ sudo qemu-system-ppc64 -cpu host -nodefaults -nographic -vga none -enable-kvm -m 8192 \
  -device spapr-vscsi,id=scsi0,reg=0x2000 \
  -drive file=centos.qcow2,format=qcow2,if=none,id=drive-scsi0-0-0-0 \
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0 \
  -chardev stdio,id=conmon,mux=on,signal=off \
  -mon conmon \
  -device spapr-vty,chardev=conmon \
  -netdev user,id=hostnet0 -device virtio-net-pci,netdev=hostnet0 \
  -smp 32,sockets=1,cores=4,threads=8
```

## Emulate memory hotplug in early stages
* init the VM
```Shell
$ sudo qemu/build/ppc64-softmmu/qemu-system-ppc64 -name test -cpu host -vga none \
 -nographic -device nec-usb-xhci,id=usb1,bus=pci.0,addr=0x3 \
 -device virtio-scsi-pci,id=virtio_scsi_pci0,bus=pci.0,addr=0x4 \
 -drive id=drive_image1,if=none,snapshot=off,cache=none,format=qcow2,file=pegas.qcow2 \
 -device scsi-hd,id=image1,drive=drive_image1 -net nic,model=virtio -net user,hostfwd=tcp::10022-:22 \
 -enable-kvm -m 4G,slots=256,maxmem=40G -kernel /boot/vmlinuz-4.15.0-rc2-ziviani+ \
 -initrd /boot/initramfs-4.15.0-rc2-ziviani+.img -S}}}
 * during the boot, using qemu command line fires a hotplug
 {{{#!highlight shell
(qemu-monitor) object_add memory-backend-ram,id=mem1,size=10G
(qemu-monitor) device_add pc-dimm,id=dimm1,memdev=mem1
(qemu-monitor) device_del dimm1
```
* Patch
  * https://lists.ozlabs.org/pipermail/linuxppc-dev/2018-January/167358.html

## Crash KVM
```Shell
PID: 61564  TASK: c000003e981e0780  CPU: 48  COMMAND: "qemu-system-ppc"
 #0 [c000003e982679a0] __schedule at c000000000b10a44
 #1 [c000003e98267a60] schedule at c000000000b113a8
 #2 [c000003e98267a90] schedule_preempt_disabled at c000000000b11910
 #3 [c000003e98267ab0] __mutex_lock at c000000000b132ec
 #4 [c000003e98267bc0] kvm_vcpu_ioctl at c00800000ea03140 [kvm]
 #5 [c000003e98267d20] do_vfs_ioctl at c000000000407d30
 #6 [c000003e98267dc0] ksys_ioctl at c000000000408674
 #7 [c000003e98267e10] sys_ioctl at c0000000004086f8
 #8 [c000003e98267e30] system_call at c00000000000b488

crash> struct -x kvm.vcpus 0xc000003da0000000
vcpus = {0xc000003db4880000, 0xc000003d52b80000, 0xc0000039e9c80000, 0xc000003d0e200000, 0xc000003d58280000, 0x0, 0x0, ...}

crash> struct -x kvm_vcpu.mutex.owner 0xc000003d58280000
  mutex.owner = {
    counter = 0xc000003a23a5c881
  },

crash> bt 0xc000003a23a5c880
PID: 61579  TASK: c000003a23a5c880  CPU: 9   COMMAND: "CPU 4/KVM"
(active)

crash> struct -x kvm_vcpu.mutex.wait_list 0xc000003d58280000
  mutex.wait_list = {
    next = 0xc000003e98267b10,
    prev = 0xc000003e98267b10
  },

crash> struct -x mutex_waiter.task 0xc000003e98267b10
  task = 0xc000003e981e0780

  13   Thread 0x7ffff37cea40 (LWP 16132) "CPU 5/KVM" kvm_ipi_signal (sig=0)
    at /home/ziviani/qemu-ppc/accel/kvm/kvm-all.c:2411
* 12   Thread 0x7ffebe3cea40 (LWP 16131) "CPU 4/KVM" cpu_has_work_POWER9 (cs=0x1165b0d0)
    at /home/ziviani/qemu-ppc/target/ppc/translate_init.inc.c:8791

qemu_global_mutex

"/home/ziviani/qemu-ppc/cpus.c", line=1218

(gdb) frame 3
#3  0x00000000109326e4 in qemu_cond_wait_impl (cond=0x1157b5e0, 
    mutex=0x1102e140 <qemu_global_mutex>, file=0x10a8f4b0 "/home/ziviani/qemu-ppc/cpus.c", 
    line=1218) at /home/ziviani/qemu-ppc/util/qemu-thread-posix.c:161
161	    err = pthread_cond_wait(&cond->cond, &mutex->lock);
(gdb) p mutex
$1 = (QemuMutex *) 0x1102e140 <qemu_global_mutex>
(gdb) p *mutex
$2 = {lock = {__data = {__lock = 2, __count = 0, __owner = 19043, __nusers = 2, 
      __kind = 0, __spins = 0, __elision = 0, __list = {__prev = 0x0, __next = 0x0}}, 
    __size = "\002\000\000\000\000\000\000\000cJ\000\000\002", '\000' <repeats 26 times>, 
    __align = 2}, file = 0x10b05950 "/home/ziviani/qemu-ppc/cpus-common.c", line = 152, 
  initialized = true}
```
* Fix a deadlock in the CPU hotplug flow
* Fix a starvation case in the CPU hotplug flow
* When a CPU is hotplugged, a thread is created for the new KVM virtual CPU. That thread is basically initialized in qemu_kvm_cpu_thread_fn, which will also get the tasks from the CPU queue (qemu_wait_io_event) and run them. However, before this process starts, the new thread will sleep waiting for the halt_cond - which will be broadcasted by qemu_cpu_kick.
```C
    while (cpu_thread_is_idle(cpu)) {
        qemu_cond_wait(cpu->halt_cond, &qemu_global_mutex);
    }
```
* While the new thread is sleeping, the main thread is possibly running papr_cpu_reset(). This function calls ppc_set_compat which runs qemu_cpu_kick (waking up that new thread). The problem happens if the new thread wakes up but cpu_thread_is_idle() evaluates to true, such condition will make the thread sleep waiting for another halt_cond that won't happen again.
* In order to make sure that cpu_thread_is_idle evaluates to false this patch moves cs->halted = 1 code before ppc_set_compat is called, so when the new thread awakes the cpu_thread_is_idle will returns false.

## NVLink
* An important feature was developed for PowerPC upstream and backported to a custom version of Ubuntu Bionic 18.04.1. The feature is known as nvlink2<<FootNote(https://wccftech.com/nvidia-volta-gv100-gpu-fast-pascal-gp100/)>> passthrough, it allows physical GPUs to be accessed from any QEMU/KVM virtual machine. The problem happens when clients want to use that feature within their virtual machines: They will need to use a custom version, not the standard Ubuntu Bionic for PowerPC that everyone knows where it's and how to install it.
* We understand that it's a huge impact in the user experience, not only the extra-difficulty to find/install the correct version but users that don't pay attention to the need of a custom version will think that the feature is simply broken.
* Due to the fact that the VM part, the code that will run in the virtual machine, is a way simpler than the host part we decide to send the patches as SRU. Fixing the user-experience problem without impacting existing use-cases.

### Test Case
* In order to reproduce the issue, it's required a Power9 system with NVLink2 + NVidia GPU and the customized Ubuntu Bionic installed (kernel + qemu).
* Then, create a virtual machine like:
  1. Create a disk image:
```Shell
$ qemu-img create sda.qcow2 -f qcow2 100G
```
  2. Find the devices to be attached:
```Shell
$ lspci | grep NVIDIA
...
0004:04:00.0 3D controller: NVIDIA Corporation GV100 [Tesla V100 SXM2] (rev a1)
...
```
  3. Detach all devices (including devices that belong to the same IOMMU group) to be passed to the virtual machine (script detach.sh attached):
```Shell
$ sudo ./detach.sh 0004:04:00.0
```
  4. Run the virtual machine:
```Shell
$ sudo qemu-system-ppc64 -nodefaults \
-chardev stdio,id=STDIO0,signal=off,mux=on \
-device spapr-vty,id=svty0,reg=0x71000010,chardev=STDIO0 \
-mon id=MON0,chardev=STDIO0,mode=readline \
-nographic -vga none -enable-kvm \
-device nec-usb-xhci,id=nec-usb-xhci0 \
-m 16384M \
-chardev socket,id=SOCKET0,server,nowait,host=localhost,port=40000 \
-mon chardev=SOCKET0,mode=control \
-smp 16,threads=4 \
-netdev "user,id=USER0,hostfwd=tcp::2222-:22" \
-device "virtio-net-pci,id=vnet0,mac=C0:41:49:4b:00:00,netdev=USER0" \
-drive file=sda.qcow2,format=qcow2,if=none,id=drive-virtio-disk0 \
-device virtio-blk-pci,scsi=off,bus=pci.0,addr=0x3,drive=drive-virtio-disk0,id=virtio-disk0,bootindex=1 \
-device "vfio-pci,id=vfio0004_04_00_0,host=0004:04:00.0" \
-device "vfio-pci,id=vfio0006_00_00_0,host=0006:00:00.0" \
-device "vfio-pci,id=vfio0006_00_00_1,host=0006:00:00.1" \
-device "vfio-pci,id=vfio0006_00_00_2,host=0006:00:00.2" \
-global spapr-pci-host-bridge.pgsz=0x10011000 \
-global spapr-pci-vfio-host-bridge.pgsz=0x10011000 \
-cdrom ubuntu-18.04.1-server-ppc64el.iso \
-machine pseries
```
  5. Install the system in the virtual machine and reboot. After booting in the installed virtual machine, download and install the drivers from `cuda-repo-ubuntu1804-10-1-local-10.1.91-418.29_1.0-1_ppc64el.deb` (NVidia website). With all nvidia drivers installed, check the result of the following commands:
```Shell
$ nvidia-smi
on Nov  5 21:11:33 2018
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 410.72       Driver Version: 410.72       CUDA Version: 10.0     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla V100-SXM2...  Off  | 00000001:00:00.0 Off |                    0 |
| N/A   32C    P0    51W / 300W |      0MiB / 32480MiB |      4%      Default |
+-------------------------------+----------------------+----------------------+
...
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+

# numactl -H
available: 2 nodes (0,255)
node 0 cpus: 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
node 0 size: 16332 MB
node 0 free: 13781 MB
node 255 cpus:
node 255 size: 16128 MB
node 255 free: 15190 MB
node distances:
node   0  255
  0:  10  40
 255:  40  10
```

### Fix
* The patchset can be found here: https://lists.ubuntu.com/archives/kernel-team/2019-March/099243.html
* There are 12 patches but the most important pieces are:
  1. 8/12: https://lists.ubuntu.com/archives/kernel-team/2019-March/099250.html
  2. 9/12: https://lists.ubuntu.com/archives/kernel-team/2019-March/099254.html
* NPU code already exists, so much of the work consists in update the code to NPU2 and to add the GPU memory in the numa layout.

### Regression (Potential)
* Potential points of problems are physical devices passed through. The code in this patchset is isolated, mostly about NPU. So regressions are more likely to happen on the host side. Anyway, there two use cases that are very important to mention:
  * CPU hotplug
    * Based on the command line above, use the following smp argument: `-smp 8,sockets=1,cores=2,threads=8,maxcpus=16`
    * After boot, check if nvidia -smi and numactl -H looks good.
    * Go to QEMU monitor and type: `(qemu) device_add host-spapr-cpu-core,id=core8,core-id=8`
    * Return back to the virtual machine console and check if your new core is plugged in, also check the `numactl -H`. Then, back on QEMU monitor, remove that core: `(qemu) device_del 8`
     * On the virtual machine console, check if that core is removed and if `numactl -H` is ok.

  * Memory hotplug
    * Considering that same command line, include the maxmem argument: `-m size=16384M,slots=256,maxmem=32768M`
    * After boot, check if `nvidia -smi` and `numactl -H` are good. Go to QEMU monitor and type:
    ```Gdb
    (qemu) object_add memory-backend-ram,id=mem1,size=1G
    (qemu) device_add pc-dimm,id=dimm1,memdev=mem1
    ```
    * Return back to the virtual machine console and check if your new dimm is plugged in, also check the `numactl -H`. Then, back on QEMU monitor, remove that memory: `(qemu) device_del dimm1`
    * On the virtual machine console, check if that memory is removed and if `numactl -H` is ok.

# Tuning
## IO
* On the host OS, list the I/O scheduler currently in use, substituting the block device with whatever is appropriate for your system:
```Shell
root@kvm:~# cat /sys/block/sda/queue/scheduler
noop deadline [cfq]
```
* Change the I/O scheduler on demand and ensure it is in use by running:
```Shell
root@kvm:~# echo deadline > /sys/block/sda/queue/scheduler
root@kvm:~# cat /sys/block/sda/queue/scheduler
noop [deadline] cfq
```
* To make the change persistent across server restarts, add the following line to the GRUB default configuration and update:
```Shell
root@kvm:~# echo 'GRUB_CMDLINE_LINUX="elevator=deadline"' >> /etc/default/grub
root@kvm:~# tail -1 /etc/default/grub
GRUB_CMDLINE_LINUX="elevator=deadline"
root@kvm:~# update-grub2
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-3.13.0-107-generic
Found initrd image: /boot/initrd.img-3.13.0-107-generic
done
root@kvm:~# cat /boot/grub/grub.cfg | grep elevator
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro elevator=deadline rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro elevator=deadline rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro recovery nomodeset elevator=deadline
```
* For the KVM instance, set up the noop I/O scheduler persistently:
```Shell
root@kvm:~# virsh console kvm1
Connected to domain kvm1
Escape character is ^]
root@kvm1:~# echo 'GRUB_CMDLINE_LINUX="elevator=noop"' >> /etc/default/grub
root@kvm1:~# tail -1 /etc/default/grub
GRUB_CMDLINE_LINUX="elevator=noop"
root@kvm1:~# update-grub2
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-3.13.0-107-generic
Found initrd image: /boot/initrd.img-3.13.0-107-generic
done
root@kvm1:~# cat /boot/grub/grub.cfg | grep elevator
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro elevator=noop rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro elevator=noop rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro recovery nomodeset elevator=noop
```
* Set a weight of 100 for the KVM instance using the blkio cgroup controller:
```Shell
root@kvm:~# virsh blkiotune --weight 100 kvm
root@kvm:~# virsh blkiotune kvm
weight : 100
device_weight :
device_read_iops_sec:
device_write_iops_sec:
device_read_bytes_sec:
device_write_bytes_sec:
```
* Find the cgroup directory hierarchy on the host:
```Shell
root@kvm:~# mount | grep cgroup
none on /sys/fs/cgroup type tmpfs (rw)
systemd on /sys/fs/cgroup/systemd type cgroup (rw,noexec,nosuid,nodev,none,name=systemd)
```
* Ensure that the cgroup for the KVM instance contains the weight that we set up earlier on the blkio controller:
```Shell
root@kvm:~# cat /sys/fs/cgroup/blkio/machine/kvm.libvirt-qemu/blkio.weight
100
```

## Memory
* Check the current HugePages settings on the host OS:
```Shell
root@kvm:~# cat /proc/meminfo | grep -i huge
AnonHugePages: 509952 kB
HugePages_Total: 0
HugePages_Free: 0
HugePages_Rsvd: 0
HugePages_Surp: 0
Hugepagesize: 2048 kB
```
* Connect to the KVM guest and check the current HugePages settings:
```Shell
root@kvm1:~# cat /proc/meminfo | grep -i huge
HugePages_Total: 0
HugePages_Free: 0
HugePages_Rsvd: 0
HugePages_Surp: 0
Hugepagesize: 2048 kB
```
* Increase the console of the pool of HugePages from 0 to 25000 on the hypervisor and verify the following:
```Shell
root@kvm:~# sysctl vm.nr_hugepages=25000
vm.nr_hugepages = 25000
root@kvm:~# cat /proc/meminfo | grep -i huge
AnonHugePages: 446464 kB
HugePages_Total: 25000
HugePages_Free: 24484
HugePages_Rsvd: 0
HugePages_Surp: 0
Hugepagesize: 2048 kB
root@kvm:~# cat /proc/sys/vm/nr_hugepages
25000
```
* Check whether the hypervisor CPU supports 2 MB and 1 GB HugePages sizes:
```Shell
root@kvm:~# cat /proc/cpuinfo | egrep -i "pse|pdpe1" | tail -1
flags : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf eagerfpu pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 fma cx16 xtpr pdcm pcid dca sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm arat epb xsaveopt pln pts dtherm tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid
```
* Set 1 GB HugePages size by editing the default GRUB configuration and rebooting:
```Shell
root@kvm:~# cat /etc/default/grub
...
GRUB_CMDLINE_LINUX_DEFAULT="rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet hugepagesz=1GB hugepages=1"
...
root@kvm:~# update-grub
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-3.13.0-107-generic
Found initrd image: /boot/initrd.img-3.13.0-107-generic
done
root@kvm:~# cat /boot/grub/grub.cfg | grep -i huge
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro elevator=deadline rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet hugepagesz=1GB hugepages=1
 linux /boot/vmlinuz-3.13.0-107-generic root=/dev/md126p1 ro elevator=deadline rd.fstab=no acpi=noirq noapic cgroup_enable=memory swapaccount=1 quiet hugepagesz=1GB hugepages=1
root@kvm:~# reboot
```
* Install the HugePages package:
```Shell
root@kvm:~# apt-get install hugepages
```
* Check the current HugePages size:
```Shell
root@kvm:~# hugeadm --pool-list
 Size      Minimum Current Maximum Default
 2097152   25000   25000   25000   *
```
* Enable HugePages support for KVM:
```Shell
root@kvm:~# sed -i 's/KVM_HUGEPAGES=0/KVM_HUGEPAGES=1/g' /etc/default/qemu-kvm
root@kvm:~# /etc/init.d/libvirt-bin restart
libvirt-bin stop/waiting
libvirt-bin start/running, process 16257
```
* Mount the HugeTable virtual filesystem on the host OS:
```Shell
root@kvm:~# mkdir /hugepages
root@kvm:~# echo "hugetlbfs /hugepages hugetlbfs mode=1770,gid=2021 0 0" >> /etc/fstab
root@kvm:~# mount -a
root@kvm:~# mount | grep hugepages
hugetlbfs on /hugepages type hugetlbfs (rw,mode=1770,gid=2021)
```
* Edit the configuration for the KVM guest and enable HugePages:
```Shell
root@kvm:~# virsh destroy kvm1
Domain kvm1 destroyed
root@kvm:~# virsh edit kvm1
...
 <memoryBacking>
   <hugepages/>
 </memoryBacking>
...
Domain kvm1 XML configuration edited.
root@kvm:~# virsh start kvm1
Domain kvm1 started
```
* If you see the following error when starting the KVM instance: error: internal error: hugetlbfs filesystem is not mounted or disabled by administrator config, make sure that the HugePages virtual filesystem was mounted successfully in step 9.
* If you see the following error when starting the KVM instance: error: internal error: process exited while connecting to monitor: file_ram_alloc: can't mmap RAM pages: Cannot allocate memory, you need to increase the HugePages pool in step 3.
* Update the memory hard limit for the KVM instance and verify, as follows:
```Shell
root@kvm:~# virsh memtune kvm1
hard_limit : unlimited
soft_limit : unlimited
swap_hard_limit: unlimited
root@kvm:~# virsh memtune kvm1 --hard-limit 2GB
root@kvm:~# virsh memtune kvm1
hard_limit : 1953125
soft_limit : unlimited
swap_hard_limit: unlimited
```

## CPU pinning
To pin a KVM virtual machine to a specific CPU and to change the CPU shares, perform the following:
* Obtain information about the available CPU cores on the hypervisor:
```Shell
root@kvm:~# virsh nodeinfo
CPU model: x86_64
CPU(s): 40
CPU frequency: 2593 MHz
CPU socket(s): 1
Core(s) per socket: 10
Thread(s) per core: 2
NUMA cell(s): 2
Memory size: 131918328 KiB
```
* Get information about the CPU allocation for the KVM guest:
```Shell
root@kvm:~# virsh vcpuinfo kvm1
VCPU: 0
CPU: 2
State: running
CPU time: 9.1s
CPU Affinity: yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
```
* Pin the KVM instance CPU (VCPU: 0) to the first hypervisor CPU (CPU: 0) and display the result:
```Shell
root@kvm:~# virsh vcpupin kvm1 0 0 --live
root@kvm:~# virsh vcpuinfo kvm1
VCPU: 0
CPU: 0
State: running
CPU time: 9.3s
CPU Affinity: y---------------------------------------
```
* List the share of runtime that is assigned to a KVM instance:
```Shell
root@kvm:~# virsh schedinfo kvm1
Scheduler : posix
cpu_shares : 1024
vcpu_period : 100000
vcpu_quota : -1
emulator_period: 100000
emulator_quota : -1
```
* Modify the current CPU weight of a running virtual machine:
```Shell
root@kvm:~# virsh schedinfo kvm cpu_shares=512
Scheduler : posix
cpu_shares : 512
vcpu_period : 100000
vcpu_quota : -1
emulator_period: 100000
emulator_quota : -1
```
* Check the CPU shares in the CPU cgroups subsystem:
```Shell
root@kvm:~# cat /sys/fs/cgroup/cpu/machine/kvm1.libvirt-qemu/cpu.shares
512
```
* Examine the updated XML instance definition:
```Shell
root@kvm:~# virsh dumpxml kvm1
...
 <vcpu placement='static'>1</vcpu>
 <cputune>
   <shares>512</shares>
   <vcpupin vcpu='0' cpuset='0'/>
 </cputune>
 ...
```

## NUMA
To enable a KVM virtual machine to run on a given NUMA node and CPU using the strict NUMA policy, perform the following steps:
* Install the numactl package and check the hardware configuration of the hypervisor:
```Shell
root@kvm:~# apt-get install numactl
...
root@kvm:~# numactl --hardware
available: 2 nodes (0-1)
node 0 cpus: 0 1 2 3 4 5 6 7 8 9 20 21 22 23 24 25 26 27 28 29
node 0 size: 64317 MB
node 0 free: 3173 MB
node 1 cpus: 10 11 12 13 14 15 16 17 18 19 30 31 32 33 34 35 36 37 38 39
node 1 size: 64509 MB
node 1 free: 31401 MB
node distances:
node 0 1
 0: 10 21
 1: 21 10
```
* Display the current NUMA placement for the KVM guest:
```Shell
root@kvm:~# numastat -c kvm1
Per-node process memory usage (in MBs) for PID 22395 (qemu-system-x86)
            Node 0    Node 1    Total
            ------    ------    -----
Huge             0         0        0
Heap             1         1        2
Stack            2         2        4
Private         39        21       59
-------     ------    ------    -----
Total           42        23       65
```
* Edit the XML instance definition, set the memory mode to strict, and select the second NUMA node (indexing starts from 0, so the second NUMA node is labeled as 1), then restart the guest:
```Shell
root@kvm:~# virsh edit kvm1
...
<vcpu placement='static' cpuset='10-11'>2</vcpu>
<numatune>
 <memory mode='strict' nodeset='1'/>
</numatune>
...
Domain kvm1 XML configuration edited.
root@kvm:~# virsh destroy kvm1
Domain kvm1 destroyed
root@kvm:~# virsh start kvm1
Domain kvm1 started
```
* Get the NUMA parameters for the KVM instance:
```Shell
root@kvm:~# virsh numatune kvm1
numa_mode : strict
numa_nodeset : 1
```
* Print the current virtual CPU affinity:
```Shell
root@kvm:~# virsh vcpuinfo kvm1
VCPU: 0
CPU: 11
State: running
CPU time: 8.4s
CPU Affinity: ----------yy----------------------------
VCPU: 1
CPU: 10
State: running
CPU time: 0.3s
CPU Affinity: ----------yy----------------------------
```
* Print the NUMA node placement for the KVM instance:
```Shell
root@kvm:~# numastat -c kvm1
Per-node process memory usage (in MBs) for PID 22395 (qemu-system-x86)
            Node 0    Node 1    Total
            ------    ------    -----
Huge             0         0        0
Heap             0         3        3
Stack            0         2        2
Private          0       174      174
-------     ------    ------    -----
Total            0       179      179
```

# Clone
* Using `virt-clone` (__note:__ original domain must be either paused or stopped):
```Shell
$ virt-clone --original domain --name new-domain --auto-clone
```

# Live Migration
* To perform a live migration using the shared storage, perform the operations listed here:
* Ensure that the iSCSI KVM instance we built earlier is running on the source host:
```Shell
root@kvm1:~# virsh list --all
 Id  Name        State
----------------------------------------------------
 26  iscsi_kvm   running
```
 * Live migrate the instance to the second libvirt server (the target node should already have the iSCSI pool configured). If this operation errors out, please consult the There's more... section of this recipe for troubleshooting tips:
```Shell
root@kvm1:~# virsh migrate --live iscsi_kvm qemu+ssh://kvm2/system
```
 * Ensure that the KVM instance has been stopped on the source host and started on the target server:
```Shell
root@kvm1:~# virsh list --all
 Id   Name       State
----------------------------------------------------
 -    iscsi_kvm  shut off

root@kvm1:~# virsh --connect qemu+ssh://kvm2/system list --all
 Id   Name     State
----------------------------------------------------
 10   iscsi_kvm  running
```
* To migrate the instance back, from the kvm2 node, run the following:
```Shell
root@kvm2:~# virsh migrate --live iscsi_kvm qemu+ssh://kvm1/system
root@kvm2:~# virsh list --all
 Id Name State
----------------------------------------------------

root@kvm2:~# virsh --connect qemu+ssh://kvm1/system list --all
 Id   Name        State
----------------------------------------------------
 28   iscsi_kvm   running
```

## Live Migration without shared storage
* To migrate an instance without shared storage, use the following steps:
* Ensure that the KVM guest is running:
```Shell
root@kvm1:~# virsh list --all
 Id   Name              State
----------------------------------------------------
 33   kvm_no_sharedfs   running
```
* Find the location of the image file:
```Shell
root@kvm1:~# virsh dumpxml kvm_no_sharedfs | grep "source file"
 <source file='/tmp/kvm_no_sharedfs.img'/>
```
* Transfer the image file to the destination host:
```Shell
root@kvm1:~# scp /tmp/kvm_no_sharedfs.img kvm2:/tmp/
kvm_no_sharedfs.img 100% 5120MB 243.8MB/s 00:21
```
* Migrate the instance and ensure that it's running on the destination host:
```Shell
root@kvm1:~# virsh migrate --live --persistent --verbose --copy-storage-all kvm_no_sharedfs qemu+ssh://kvm2/system
Migration: [100 %]
root@kvm1:~# virsh list --all
 Id     Name               State
----------------------------------------------------
 -      kvm_no_sharedfs    shut off

root@kvm1:~# virsh --connect qemu+ssh://kvm2/system list --all
 Id     Name               State
----------------------------------------------------
 17     kvm_no_sharedfs    running
```

# Extracting debug information
## QEMU
```Shell
$ qemu-system-x86_64 ... -chardev stdio,id=seabios -device isa-debugcon,iobase=0x402,chardev=seabios ...
```

## Libvirt
### KVM
```XML
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
  ...
  <qemu:commandline>
    <qemu:arg value='-global'/>
    <qemu:arg value='isa-debugcon.iobase=0x402'/>
    <qemu:arg value='-debugcon'/>
    <qemu:arg value='file:/tmp/file.log'/>
  </qemu:commandline>
</domain>
```

### XEN
```XML
<domain type="xen" xmlns:xen="http://libvirt.org/schemas/domain/xen/1.0">
  ...
  <xen:commandline>
    <xen:arg value='-global'/>
    <xen:arg value='isa-debugcon.iobase=0x402'/>
    <xen:arg value='-debugcon'/>
    <xen:arg value='file:/tmp/file.log'/>
  </xen:commandline>
</domain>
```

## References
* https://mail.coreboot.org/pipermail/seabios/2012-September/004639.html
* https://bugzilla.redhat.com/show_bug.cgi?id=1323085

# PCI
## Passthrough
* Detach the device from the host
```Shell
$ echo "0002:01:00.0" | sudo tee /sys/bus/pci/devices/0002\:01\:00.0/driver/unbind
$ lspci -s 0002:01:00.0 -n
0002:01:00.0 0c03: 104c:8241 (rev 02)
$ echo "104c 8241" | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id 
$ lspci -s0002:01:00.0 -k
0002:01:00.0 USB controller: Texas Instruments TUSB73x0 SuperSpeed USB 3.0 xHCI Host Controller (rev 02)
	Subsystem: IBM Device 04b2
	Kernel driver in use: vfio-pci
```
* Start QEMU with such device attached
```Shell
$ sudo qemu-system-ppc64 \
  -M pseries,accel=kvm -cpu host \
  -nographic -vga none -m 8192 \
  -cdrom ubuntu-16.04.3-server-ppc64el.iso \
  -device pci-ohci,id=usb,bus=pci.0,addr=0x3 \
  -device spapr-vscsi,id=scsi0,reg=0x2000 \
  -drive file=disk.img,format=qcow2,if=none,id=drive-scsi0-0-0-0 \
  -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
  -device virtio-balloon-pci,id=balloon0,bus=pci.0,addr=0x4 \
  -device vfio-pci,host=0002:01:00.0
```

## Script to automate with Python and Libvirt
* Don't remember how to use it
```Python
#!/usr/bin/env python2

import libvirt
import sys

from lxml import objectify, etree
from lxml.builder import E


def get_vm_config_flag(domain, mode="persistent"):
    flag = {"live": libvirt.VIR_DOMAIN_AFFECT_LIVE,
            "persistent": libvirt.VIR_DOMAIN_AFFECT_CONFIG,
            "current": libvirt.VIR_DOMAIN_AFFECT_CURRENT,
            "all": libvirt.VIR_DOMAIN_AFFECT_CONFIG +
            libvirt.VIR_DOMAIN_AFFECT_LIVE if domain.isActive() and
            domain.isPersistent() else libvirt.VIR_DOMAIN_AFFECT_CURRENT}

    return flag[mode]


def get_devices_same_addr(hostdev, domain, bus, slot):
    devices = []
    for device in hostdev:
        if device.attrib['type'] != 'pci':
            continue

        address = device.source.address
        if int(address.attrib['domain'], 16) != domain or \
           int(address.attrib['bus'], 16) != bus or \
           int(address.attrib['slot'], 16) != slot:
            continue

        devices.append(etree.tostring(device))

    return devices


def get_available_slot_from_guest(domain):
    '''
    Scan all guest attached devices in order to get a PCI slot not used
    '''
    xmlstr = domain.XMLDesc(0)
    root = objectify.fromstring(xmlstr)
    try:
        devices = root.devices
        slots = [int(dev.attrib['slot'], 16)
                 for dev in devices.findall('.//address')
                 if 'slot' in dev.attrib]

    except AttributeError:
        return '1'

    slots = sorted(slots)
    free = 0
    for free, slot in enumerate(slots, start=1):
        if free < slot:
            return str(free)

    return str(free + 1)


def format_pci_name_from_dict(name_dict):
    '''
    Returns a pci_dddd_bb_ss_f formated string given a xml received from
    libvirt
    '''
    return 'pci_%s_%s_%s_%s' % (name_dict.get('domain')[2:],
                                name_dict.get('bus')[2:],
                                name_dict.get('slot')[2:],
                                name_dict.get('function')[2:])


def dict_from_pci_name(name):
    '''
    Returns a dict from a given string formated like pci_dddd_bb_ss_f
    '''
    list_addr = name.split('_')
    return {'domain': list_addr[1],
            'bus': list_addr[2],
            'slot': list_addr[3],
            'function': list_addr[4]}


def get_all_pci_devices(conn):
    '''
    Returns a list with all PCI devices found in the host
    '''
    devices = conn.listAllDevices(0)
    host_pci_devs = {}

    for device in devices:
        device_xml = objectify.fromstring(device.XMLDesc(0))

        if device_xml.capability.get('type') != 'pci':
            continue

        iommu_devices = []
        try:
            for iommu_dev in device_xml.capability.iommuGroup.address:
                iommu_devices.append(format_pci_name_from_dict(iommu_dev))

        except AttributeError:
            if device_xml.parent not in host_pci_devs.keys():
                iommu_devices.append(device_xml.name)

            else:
                iommu_devices = host_pci_devs[device_xml.parent]['affected']

        host_pci_devs[device_xml.name] = {'affected': iommu_devices}

    return host_pci_devs


def get_affected_devices(devices, device_name):
    '''
    Returns a list of devices that will be affected by a given device
    passthrough
    '''
    if device_name not in devices:
        raise KeyError('PCI device %s does not found' % device_name)

    return devices[device_name]['affected']


def generate_guest_multifn_addr_xml(slot):
    return E.address(type='pci',
                     domain='0',
                     bus='0',
                     slot=slot,
                     function='0',
                     multifunction='on')


def generate_guest_addr_xml(slot, function):
    return E.address(type='pci',
                     domain='0',
                     bus='0',
                     slot=slot,
                     function=function)


def generate_host_device_xml(device):
    return E.source(E.address(domain='0x' + device['domain'],
                              bus='0x' + device['bus'],
                              slot='0x' + device['slot'],
                              function='0x' + device['function']))


def generate_device_xml(device, guest_slot=None):
    source = generate_host_device_xml(device)
    driver = E.driver(name='vfio')

    if guest_slot is None:
        return etree.tostring(E.hostdev(source,
                                        driver,
                                        mode='subsystem',
                                        type='pci',
                                        managed='yes'))

    if device['function'] == '0':
        address = generate_guest_multifn_addr_xml(guest_slot)

    else:
        address = generate_guest_addr_xml(guest_slot, device['function'])

    return etree.tostring(E.hostdev(source,
                                    driver,
                                    address,
                                    mode='subsystem',
                                    type='pci',
                                    managed='yes'))


def generate_hotplug_multifn_xml(devices, guest_slot):
    hostdevs = ''
    for device in sorted(devices, reverse=True):
        hostdevs += generate_device_xml(dict_from_pci_name(device),
                                        guest_slot)

    return '<devices>%s</devices>' % hostdevs


def reattach_devices(conn, devices):
    for device in devices:
        libvirt_dev = conn.nodeDeviceLookupByName(device)
        libvirt_dev.reAttach()


def is_guest_running(domain):
    if domain.info()[0] == 1 or domain.info()[0] == 3:
        return True

    return False


def attach_pci_device(conn, domain, devices, device_name):
    is_running = is_guest_running(domain)
    affected_devs = None
    try:
        affected_devs = get_affected_devices(devices, device_name)

    except KeyError, e:
        print e
        sys.exit(1)

    hotplug_multifn = False
    free_slot = None
    if len(affected_devs) > 1:
        free_slot = get_available_slot_from_guest(domain)

        if is_running:
            hotplug_multifn = True

    if is_running:
        for affected_dev in affected_devs:
            libvirt_dev = conn.nodeDeviceLookupByName(affected_dev)

            try:
                libvirt_dev.dettach()

            except Exception:
                print 'Cannot detach %s from host' % affected_dev
                reattach_devices(conn, affected_devs)
                sys.exit(1)

    try:
        if hotplug_multifn:
            xmlstr = generate_hotplug_multifn_xml(affected_devs, free_slot)
            domain.attachDeviceFlags(xmlstr, get_vm_config_flag(domain,
                                                                mode='all'))
            return

        for affected_dev in affected_devs:
            xmlstr = generate_device_xml(dict_from_pci_name(affected_dev),
                                         free_slot)
            domain.attachDeviceFlags(xmlstr, get_vm_config_flag(domain,
                                                                mode='all'))

    except libvirt.libvirtError, e:
        print e
        if is_running:
            reattach_devices()
        sys.exit(1)


def detach_pci_device(conn, domain, device_name):
    is_running = is_guest_running(domain)
    xmlstr = domain.XMLDesc(0)
    root = objectify.fromstring(xmlstr)

    try:
        hostdevs = root.devices.hostdev

        dom, bus, slot, _ = device_name.split('_')[1:]
        devices = get_devices_same_addr(hostdevs,
                                        int(dom, 16),
                                        int(bus, 16),
                                        int(slot, 16))

        if is_running and len(devices) > 1:
            devices_xml = '<devices>%s</devices>' % ''.join(devices)
            domain.detachDeviceFlags(devices_xml,
                                     get_vm_config_flag(domain, mode='all'))
            return

        for device in devices:
            domain.detachDeviceFlags(device, get_vm_config_flag(domain,
                                                                mode='all'))

    except:
        print 'Cannot unplug %s from guest' % device_name


def main(guest_name, pci_name):
    conn = libvirt.open('qemu:///system')
    domain = conn.lookupByName(guest_name)
    devs = get_all_pci_devices(conn)
    attach_pci_device(conn, domain, devs, pci_name)
    detach_pci_device(conn, domain, pci_name)


# main('fedora24', 'pci_0000_00_19_0')
main('0ubt1604', 'pci_0001_09_00_0')
```

# Testing

## Newer QEMU
* Running test cases (> 5.2)
```Shell
$ # run all tests
$ make check
$ # run specific test set
$ make check-qtest-i386 V=1
$ # run specific test case
$ QTEST_QEMU_BINARY=i386-softmmu/qemu-system-i386 QTEST_QEMU_IMG=qemu-img tests/qtest/ivshmem-test -m=quick -k --tap < /dev/null | ./scripts/tap-driver.pl --test-name="ivshmem-test"
```

## Older QEMU
* Running test cases
```Shell
$ # run all tests
$ make check
$ # run specific test set
$ make check-qtest-i386 V=1
$ # run specific test case
$ QTEST_LOG=1 QTEST_QEMU_BINARY=i386-softmmu/qemu-system-i386 QTEST_QEMU_IMG=qemu-img gtester -k --verbose tests/e1000e-test
```

## References
* https://wiki.qemu.org/Features/QTest

# Guest Debugging
* Add the following in guest.xml
```XML
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0' >

<qemu:commandline>
  <qemu:arg value='-gdb'/>
  <qemu:arg value='tcp::1235'/>
</qemu:commandline>
```
* Download and extract debuginfo package
```Shell
$ debuginfo-install --downloadonly kernel-3.10.0-327.el7
$ rpm2cpio kernel-debuginfo-3.10.0-327.el7.x86_64.rpm | cpio -idmv
$ rpm2cpio kernel-debuginfo-common-3.10.0-327.el7.x86_64.rpm | cpio -idmv
```
* Debug the guest
```Shell
$ gdb -tui ~/kernel-debug/var/lib/kernel-3.10.0-327.el7/boot/vmlinux
(gdb) set architecture i386:x86-64:intel
(gdb) target remote localhost:1234
(gdb) dir ~/kernel-debug/usr/src/debug/kernel-3.10.0-327.el7/linux-3.10.0-327.el7.x86_64/
```

# Libvirt
## Libvirt-TCK
* Better install TCK package (`perl-Sys-Virt-TCK`)
```Shell
$ git clone https://gitlab.com/libvirt/libvirt-tck.git
$ cd libvirt-tck
$ perl Build.PL
$ perl Build
$ perl Build test
$ sudo su # IMPORTANT, tests run by root
```
  1. Execute the test directly
```Shell
# export LIBVIRT_TCK_CONFIG="/etc/libvirt-tck/default.cfg"
# perl scripts/qemu/200-qcow2-single-backing-file.t
```
  2. Execute a group of testes
```Shell
# perl bin/libvirt-tck -c /etc/libvirt-tck/default.cfg scripts/qemu
```
  3. Execute everything
```Shell
# perl bin/libvirt-tck -c /etc/libvirt-tck/default.cfg scripts
```

# SCSI
## Bookmarks
* https://mpolednik.github.io/2017/01/23/virtio-blk-vs-virtio-scsi/
* http://elinux.org/Debugging_by_printing
* http://www.makelinux.net/books/lkd2/ch18lev1sec3
* http://www.ru.j-npcs.org/usoft/WWW/HOWTO/Module-HOWTO-6.html
* https://askubuntu.com/questions/515407/how-recipe-to-build-only-one-kernel-module
* https://fedoraproject.org/wiki/How_to_debug_Virtualization_problems
* https://fossies.org/dox/sg3_utils-1.42/sg__vpd_8c_source.html
* https://github.com/jrziviani/qemu-devel/compare/v2.9.0-rc1...v2.9.0-rc2
* https://www.linux.com/learn/kernel-newbie-corner-kernel-and-module-debugging-gdb

## Create and running commands
```Shell
$ sg_dd if=/dev/disk/by-id/scsi-35000c50084fb7747 of=/dev/null bs=4096 count=1000 verbose=5 blk_sgio=1
$ sg_raw -n -r 64 /dev/disk/by-id/scsi-35000c50084fb7747 12 01 b0 00 40 00
$ sg_inq -p 0xb0 /dev/disk/by-id/scsi-35000c50084fb7747
$ cat /sys/block/sdb/queue/max_hw_sectors_kb
$ cat /sys/block/sdb/queue/max_sectors_kb

$ sg_raw -v -n -r 64 /dev/disk/by-id/scsi-35000c50084fb7747 12 01 b0 00 40 00
    cdb to send: 12 01 b0 00 40 00 
SCSI Status: Good 

Received 64 bytes of data:
 00     00 b0 00 3c 00 00 00 08  00 00 ff ff 00 00 00 00    ...<............
 10     00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00    ................
 20     00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00    ................
 30     00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00    ................
 
 sginfo /dev/disk/by-id/scsi-36005076400818194100000000000072a
```

## Tracing
```Shell
$ strace -ff qemu-system-ppc64 -cpu host -enable-kvm -nodefaults \
  -m 2048 -nographic -vga none \
  -drive file=/root/systap/sms2p2-rhel7_3le.raw,format=raw,if=none,id=hd0 \
  -device virtio-blk,drive=hd0,bootindex=0 -device virtio-scsi-pci,id=scsi \
  -drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=testhd,rerror=stop,werror=stop \
  -device scsi-block,drive=testhd,bus=scsi.0,bootindex=1 \
  -chardev stdio,id=conmon,mux=on,signal=off -mon conmon -device spapr-vty,chardev=conmon \
  -netdev user,id=hostnet0 -device virtio-net-pci,netdev=hostnet0
```
* `-ff`: trace all threads as well
```Shell
$ strace -ff -e trace=ioctl -p 12010 2>&1 | grep SG_IO
$ strace -o scalls.txt -ff qemu-system-ppc64 -cpu host -enable-kvm -nodefaults -m 2048 -nographic -vga none \
  -drive file=/root/systap/sms2p2-rhel7_3le.raw,format=raw,if=none,id=hd0 -device virtio-blk,drive=hd0,bootindex=0 \
  -device virtio-scsi-pci,id=scsi -drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=testhd,rerror=stop,werror=stop \
  -device scsi-block,drive=testhd,bus=scsi.0,bootindex=1 -chardev stdio,id=conmon,mux=on,signal=off -mon conmon \
  -device spapr-vty,chardev=conmon -netdev user,id=hostnet0 -device virtio-net-pci,netdev=hostnet0
```

## QEMU command line
```Shell
$ qemu-system-ppc64 -cpu host -enable-kvm -nodefaults \
  -m 2048 -nographic -vga none \
  -drive file=/root/systap/sms2p2-rhel7_3le.raw,format=raw,if=none,id=hd0 \
  -device virtio-blk,drive=hd0,bootindex=0 -device virtio-scsi-pci,id=scsi \
  -drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=testhd,rerror=stop,werror=stop \
  -device scsi-block,drive=testhd,bus=scsi.0,bootindex=1 -chardev stdio,id=conmon,mux=on,signal=off -mon conmon \
  -device spapr-vty,chardev=conmon -netdev user,id=hostnet0 -device virtio-net-pci,netdev=hostnet0
```

## GDB
```Shell
$ gdb ppc64-softmmu/qemu-system-ppc64
(gdb) b /root/rpmbuild/BUILD/qemu-2.6.0/hw/scsi/scsi-disk.c:2500
(gdb) b /root/systap/qemu/hw/scsi/scsi-disk.c:scsi_read_data
(gdb) b /root/systap/qemu/hw/scsi/scsi-disk.c:scsi_handle_rw_error
(gdb) b /root/systap/qemu/hw/scsi/scsi-disk.c:scsi_check_condition
(gdb) b /root/systap/qemu/hw/block/block.c:blkconf_blocksizes
(gdb) b /root/systap/qemu/hw/scsi/scsi-disk.c:2589
(gdb) b /root/systap/qemu/hw/scsi/scsi-disk.c:334
(gdb) b /root/systap/qemu/hw/scsi/scsi-disk.c:2620
(gdb) b /root/rpmbuild/BUILD/qemu-2.6.0/hw/scsi/scsi-generic.c:264
(gdb) b /root/rpmbuild/BUILD/qemu-2.6.0/hw/scsi/scsi-generic.c:429
(gdb) b /root/rpmbuild/BUILD/qemu-2.6.0/hw/scsi/scsi-generic.c:483
(gdb) b /root/rpmbuild/BUILD/qemu-2.6.0/hw/scsi/scsi-disk.c:2136
(gdb) b /root/rpmbuild/BUILD/qemu-2.6.0/hw/scsi/scsi-disk.c:392
(gdb) r -machine pseries,accel=kvm,usb=off -m 8192 -nographic -vga none -device pci-ohci,id=usb,bus=pci.0,addr=0x5 -device virtio-scsi-pci,id=scsi0,bus=pci.0,addr=0x4 -drive file=/root/systap/sms2p2-rhel7_3le.raw,format=raw,if=none,id=drive-scsi0-0-0-0,cache=none -device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 -drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=drive-scsi0-0-0-2,cache=none -device scsi-block,bus=scsi0.0,channel=0,scsi-id=0,lun=2,drive=drive-scsi0-0-0-2,id=scsi0-0-0-2
(gdb) p /x *ptr@63
$15 = {0x0, 0xb0, 0x0, 0x3c, 0x0, 0x0, 0x0, 0x8, 0x0, 0x0, 0x2, 0x0, 0x0, 0x0, 0x2, 0x0 <repeats 48 times>}
(gdb) p /x *ptr@63
$1i = {0x0, 0xb0, 0x0, 0x3c, 0x0, 0x0, 0x0, 0x8, 0x0, 0x0, 0x2, 0x0 <repeats 52 times>}
[pid 29524] ioctl(13, SG_IO, {'S', SG_DXFER_FROM_DEV, cmd[6]=[12, 01, b0, 00, 40, 00], mx_sb_len=252, iovec_count=0, dxfer_len=64, timeout=4294967295, flags=0x1, data[64]=["\0\260\0<\0\0\0\10\0\0\377\377\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0"...], status=00, masked_status=00, sb[0]=[], host_status=0, driver_status=0, resid=0, duration=0, info=0}) = 0
```
## Extras
```
/usr/libexec/qemu-kvm -machine pseries-rhel7.3.0,accel=kvm,usb=off -m 8192 -nographic -vga none \
-device pci-ohci,id=usb,bus=pci.0,addr=0x5 \
-device virtio-scsi-pci,id=scsi0,bus=pci.0,addr=0x4 \
-drive file=/var/lib/libvirt/images/sms2p2-rhel7_3le.raw,format=raw,if=none,id=drive-scsi0-0-0-0,cache=none \
-device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
-drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=drive-scsi0-0-0-2,cache=none \-device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=2,drive=drive-scsi0-0-0-2,id=scsi0-0-0-2

[orig]/usr/libexec/qemu-kvm -machine pseries-rhel7.3.0,accel=kvm,usb=off -m 8192 -nographic -vga none \
-device pci-ohci,id=usb,bus=pci.0,addr=0x5 \
-device virtio-scsi-pci,id=scsi0,bus=pci.0,addr=0x4 \
-drive file=/var/lib/libvirt/images/sms2p2-rhel7_3le.raw,format=raw,if=none,id=drive-scsi0-0-0-0,cache=none \
-device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
-drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=drive-scsi0-0-0-2,cache=none \
-device scsi-block,bus=scsi0.0,channel=0,scsi-id=0,lun=2,drive=drive-scsi0-0-0-2,id=scsi0-0-0-2

[stef]/usr/libexec/qemu-kvm -machine pseries-rhel7.3.0,accel=kvm,usb=off -m 8192 -nographic -vga none \
-device pci-ohci,id=usb,bus=pci.0,addr=0x5 \
-device virtio-scsi-pci,id=scsi0,bus=pci.0,addr=0x4 \
-drive file=/var/lib/libvirt/images/sms2p2-rhel7_3le.raw,format=raw,if=none,id=drive-scsi0-0-0-0,cache=none \
-device scsi-hd,bus=scsi0.0,channel=0,scsi-id=0,lun=0,drive=drive-scsi0-0-0-0,id=scsi0-0-0-0,bootindex=1 \
-drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=drive0,cache=none \
-device virtio-blk,drive=drive0,scsi=off
------------------------------------------------------------------------------------------------------------------
-device pci-ohci,id=usb,bus=pci.0,addr=0x2 
-drive file=/var/lib/uvtool/libvirt/images/kvmguest-xenial-level1.qcow,format=qcow2,if=none,id=drive-virtio-disk0 
-device virtio-blk-pci,scsi=off,bus=pci.0,addr=0x3,drive=drive-virtio-disk0,id=virtio-disk0,bootindex=1 
-drive file=/var/lib/uvtool/libvirt/images/kvmguest-xenial-level1-ds.qcow,format=raw,if=none,id=drive-virtio-disk1 
-device virtio-blk-pci,scsi=off,bus=pci.0,addr=0x4,drive=drive-virtio-disk1,id=virtio-disk1

[orig]/usr/libexec/qemu-kvm -machine pseries-rhel7.3.0,accel=kvm,usb=off -m 8192 -nographic -vga none \
-device pci-ohci,id=usb,bus=pci.0,addr=0x5 \
-device virtio-scsi-pci,id=scsi0,bus=pci.0,addr=0x4 \
-hda /var/lib/libvirt/images/sms2p2-rhel7_3le.raw \
-drive file=/dev/disk/by-id/scsi-35000c50084fb7747,format=raw,if=none,id=drive-scsi0-0-0-2,cache=none \
-device scsi-block,bus=scsi0.0,channel=0,scsi-id=0,lun=2,drive=drive-scsi0-0-0-2,id=scsi0-0-0-2

qemu-system-ppc64 -m 2048 -M pseries -cpu POWER7_v2.1 -device spapr-vsc    si -enable-kvm -vga none -nographic -device spapr-vlan,netdev=net0,mac=4C:45:42:45:11:01 -drive fil    e=fourk.img,if=none,id=drive-scsi-disk0,format=qcow2,cache=none -device scsi-hd,physical_block_size=4096,logical_block_size=4096,drive=drive-scsi-disk0,id=scsi-disk0
```

# TCG
## Expand TCG Macros for PowerPC
```Shell
$ gcc -I/home/ziviani/virt/qemu/qemu-devel/tcg -I/home/ziviani/virt/qemu/qemu-devel/tcg/i386 -I/home/ziviani/virt/qemu/qemu-devel/linux-headers -I/home/ziviani/virt/qemu/qemu-devel/build/linux-headers -I. -I/home/ziviani/virt/qemu/qemu-devel -I/home/ziviani/virt/qemu/qemu-devel/include -I/home/ziviani/virt/qemu/qemu-devel/target-ppc -Itarget-ppc -I/usr/include/pixman-1    -Werror -pthread -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include   -fPIE -DPIE -m64 -D_GNU_SOURCE -D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE -Wstrict-prototypes -Wredundant-decls -Wall -Wundef -Wwrite-strings -Wmissing-prototypes -fno-strict-aliasing -fno-common -fwrapv  -Wendif-labels -Wmissing-include-dirs -Wempty-body -Wnested-externs -Wformat-security -Wformat-y2k -Winit-self -Wignored-qualifiers -Wold-style-declaration -Wold-style-definition -Wtype-limits -fstack-protector-strong -I/usr/include/p11-kit-1      -I/usr/include/libpng12    -I../linux-headers -I.. -I/home/ziviani/virt/qemu/qemu-devel/target-ppc -DNEED_CPU_H -I/home/ziviani/virt/qemu/qemu-devel/include  -MMD -MP -MT target/ppc/translate.o -MF target/ppc/translate.d -O2 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2 -g   -E -dD /home/ziviani/virt/qemu/qemu-devel/target/ppc/translate.c > /tmp/gen.c

$ c++ -I/usr/include/pixman-1 -Werror -pthread -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include   -fPIE -DPIE -m64 -D_GNU_SOURCE -D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE -Wstrict-prototypes -Wredundant-decls -Wall -Wundef -Wwrite-strings -Wmissing-prototypes -fno-strict-aliasing -fno-common -fwrapv  -Wendif-labels -Wmissing-include-dirs -Wempty-body -Wnested-externs -Wformat-security -Wformat-y2k -Winit-self -Wignored-qualifiers -Wold-style-declaration -Wold-style-definition -Wtype-limits -fstack-protector-strong -I/usr/include/p11-kit-1      -I/usr/include/libpng12    -I../linux-headers -I.. -I/home/ziviani/virt/qemu/qemu-devel/target-ppc -DNEED_CPU_H -I/home/ziviani/virt/qemu/qemu-devel/include -O2 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2 -g  -Wl,--warn-common -Wl,-z,relro -Wl,-z,now -pie -m64 -g   -o qemu-system-ppc64 exec.o translate-all.o cpu-exec.o translate-common.o cpu-exec-common.o tcg/tcg.o tcg/tcg-op.o tcg/optimize.o tcg/tcg-common.o fpu/softfloat.o disas.o gdbstub-xml.o kvm-stub.o libdecnumber/decContext.o libdecnumber/decNumber.o libdecnumber/dpd/decimal32.o libdecnumber/dpd/decimal64.o libdecnumber/dpd/decimal128.o arch_init.o cpus.o monitor.o gdbstub.o balloon.o ioport.o numa.o qtest.o bootdevice.o memory.o cputlb.o memory_mapping.o dump.o migration/ram.o migration/savevm.o xen-common-stub.o xen-hvm-stub.o hw/block/virtio-blk.o hw/block/dataplane/virtio-blk.o hw/char/spapr_vty.o hw/char/virtio-serial-bus.o hw/core/nmi.o hw/cpu/core.o hw/display/vga.o hw/display/virtio-gpu.o hw/display/virtio-gpu-3d.o hw/display/virtio-gpu-pci.o hw/display/virtio-vga.o hw/intc/xics.o hw/intc/xics_spapr.o hw/misc/ivshmem.o hw/misc/edu.o hw/net/spapr_llan.o hw/net/xilinx_ethlite.o hw/net/virtio-net.o hw/net/vhost_net.o hw/net/fsl_etsec/etsec.o hw/net/fsl_etsec/registers.o hw/net/fsl_etsec/rings.o hw/net/fsl_etsec/miim.o hw/nvram/spapr_nvram.o hw/scsi/spapr_vscsi.o hw/scsi/virtio-scsi.o hw/scsi/virtio-scsi-dataplane.o hw/scsi/vhost-scsi.o hw/timer/mc146818rtc.o hw/vfio/common.o hw/vfio/pci.o hw/vfio/pci-quirks.o hw/vfio/platform.o hw/vfio/calxeda-xgmac.o hw/vfio/amd-xgbe.o hw/vfio/spapr.o hw/virtio/virtio.o hw/virtio/virtio-balloon.o hw/virtio/vhost.o hw/virtio/vhost-backend.o hw/virtio/vhost-user.o hw/virtio/vhost-vsock.o hw/ppc/ppc.o hw/ppc/ppc_booke.o hw/ppc/fdt.o hw/ppc/spapr.o hw/ppc/spapr_vio.o hw/ppc/spapr_events.o hw/ppc/spapr_hcall.o hw/ppc/spapr_iommu.o hw/ppc/spapr_rtas.o hw/ppc/spapr_pci.o hw/ppc/spapr_rtc.o hw/ppc/spapr_drc.o hw/ppc/spapr_rng.o hw/ppc/spapr_cpu_core.o hw/ppc/spapr_pci_vfio.o hw/ppc/spapr_rtas_ddw.o hw/ppc/ppc405_boards.o hw/ppc/ppc4xx_devs.o hw/ppc/ppc405_uc.o hw/ppc/ppc440_bamboo.o hw/ppc/ppc4xx_pci.o hw/ppc/prep.o hw/ppc/mac_oldworld.o hw/ppc/mac_newworld.o hw/ppc/e500.o hw/ppc/mpc8544ds.o hw/ppc/e500plat.o hw/ppc/mpc8544_guts.o hw/ppc/ppce500_spin.o hw/ppc/virtex_ml507.o target-ppc/cpu-models.o target-ppc/translate.o target-ppc/machine.o target-ppc/mmu_helper.o target-ppc/mmu-hash32.o target-ppc/monitor.o target-ppc/mmu-hash64.o target-ppc/arch_dump.o target-ppc/kvm-stub.o target-ppc/dfp_helper.o target-ppc/excp_helper.o target-ppc/fpu_helper.o target-ppc/int_helper.o target-ppc/timebase_helper.o target-ppc/misc_helper.o target-ppc/mem_helper.o target-ppc/gdbstub.o ../blockdev.o ../blockdev-nbd.o ../iothread.o ../qdev-monitor.o ../device-hotplug.o ../os-posix.o ../qemu-char.o ../page_cache.o ../accel.o ../bt-host.o ../bt-vhci.o ../dma-helpers.o ../vl.o ../tpm.o ../device_tree.o ../qmp-marshal.o ../qmp-introspect.o ../qmp.o ../hmp.o ../tcg-runtime.o ../cpus-common.o ../audio/audio.o ../audio/noaudio.o ../audio/wavaudio.o ../audio/mixeng.o ../audio/ossaudio.o ../audio/wavcapture.o ../backends/rng.o ../backends/rng-egd.o ../backends/rng-random.o ../backends/msmouse.o ../backends/testdev.o ../backends/tpm.o ../backends/hostmem.o ../backends/hostmem-ram.o ../backends/hostmem-file.o ../block/stream.o ../disas/i386.o ../disas/ppc.o ../fsdev/qemu-fsdev-dummy.o ../fsdev/qemu-fsdev-opts.o ../hw/audio/sb16.o ../hw/audio/es1370.o ../hw/audio/ac97.o ../hw/audio/fmopl.o ../hw/audio/adlib.o ../hw/audio/gus.o ../hw/audio/gusemu_hal.o ../hw/audio/gusemu_mixer.o ../hw/audio/cs4231a.o ../hw/audio/intel-hda.o ../hw/audio/hda-codec.o ../hw/audio/pcspk.o ../hw/block/block.o ../hw/block/cdrom.o ../hw/block/hd-geometry.o ../hw/block/fdc.o ../hw/block/pflash_cfi01.o ../hw/block/pflash_cfi02.o ../hw/block/nvme.o ../hw/bt/core.o ../hw/bt/l2cap.o ../hw/bt/sdp.o ../hw/bt/hci.o ../hw/bt/hid.o ../hw/bt/hci-csr.o ../hw/char/ipoctal232.o ../hw/char/escc.o ../hw/char/parallel.o ../hw/char/serial.o ../hw/char/serial-isa.o ../hw/char/serial-pci.o ../hw/char/virtio-console.o ../hw/char/xilinx_uartlite.o ../hw/core/qdev.o ../hw/core/qdev-properties.o ../hw/core/bus.o ../hw/core/fw-path-provider.o ../hw/core/irq.o ../hw/core/hotplug.o ../hw/core/ptimer.o ../hw/core/sysbus.o ../hw/core/machine.o ../hw/core/null-machine.o ../hw/core/loader.o ../hw/core/qdev-properties-system.o ../hw/core/register.o ../hw/core/platform-bus.o ../hw/display/vga-pci.o ../hw/dma/i82374.o ../hw/dma/i8257.o ../hw/gpio/mpc8xxx.o ../hw/i2c/core.o ../hw/i2c/smbus.o ../hw/i2c/smbus_eeprom.o ../hw/ide/core.o ../hw/ide/atapi.o ../hw/ide/qdev.o ../hw/ide/pci.o ../hw/ide/isa.o ../hw/ide/cmd646.o ../hw/ide/macio.o ../hw/ide/ahci.o ../hw/ide/ich.o ../hw/input/adb.o ../hw/input/hid.o ../hw/input/pckbd.o ../hw/input/ps2.o ../hw/input/virtio-input.o ../hw/input/virtio-input-hid.o ../hw/input/virtio-input-host.o ../hw/intc/heathrow_pic.o ../hw/intc/i8259_common.o ../hw/intc/i8259.o ../hw/intc/xilinx_intc.o ../hw/intc/openpic.o ../hw/ipack/ipack.o ../hw/ipack/tpci200.o ../hw/isa/isa-bus.o ../hw/isa/i82378.o ../hw/isa/pc87312.o ../hw/mem/pc-dimm.o ../hw/misc/pc-testdev.o ../hw/misc/pci-testdev.o ../hw/misc/macio/macio.o ../hw/misc/macio/cuda.o ../hw/misc/macio/mac_dbdma.o ../hw/net/ne2000.o ../hw/net/eepro100.o ../hw/net/pcnet-pci.o ../hw/net/pcnet.o ../hw/net/e1000.o ../hw/net/e1000x_common.o ../hw/net/net_tx_pkt.o ../hw/net/net_rx_pkt.o ../hw/net/e1000e.o ../hw/net/e1000e_core.o ../hw/net/rtl8139.o ../hw/net/vmxnet3.o ../hw/net/ne2000-isa.o ../hw/net/rocker/rocker.o ../hw/net/rocker/rocker_fp.o ../hw/net/rocker/rocker_desc.o ../hw/net/rocker/rocker_world.o ../hw/net/rocker/rocker_of_dpa.o ../hw/nvram/eeprom93xx.o ../hw/nvram/fw_cfg.o ../hw/nvram/mac_nvram.o ../hw/pci-bridge/pci_bridge_dev.o ../hw/pci-bridge/pci_expander_bridge.o ../hw/pci-bridge/dec.o ../hw/pci-host/pam.o ../hw/pci-host/prep.o ../hw/pci-host/grackle.o ../hw/pci-host/uninorth.o ../hw/pci-host/ppce500.o ../hw/pci/pci.o ../hw/pci/pci_bridge.o ../hw/pci/msix.o ../hw/pci/msi.o ../hw/pci/shpc.o ../hw/pci/slotid_cap.o ../hw/pci/pci_host.o ../hw/pci/pcie_host.o ../hw/pci/pcie.o ../hw/pci/pcie_aer.o ../hw/pci/pcie_port.o ../hw/pcmcia/pcmcia.o ../hw/scsi/scsi-disk.o ../hw/scsi/scsi-generic.o ../hw/scsi/scsi-bus.o ../hw/scsi/lsi53c895a.o ../hw/scsi/mptsas.o ../hw/scsi/mptconfig.o ../hw/scsi/mptendian.o ../hw/scsi/megasas.o ../hw/scsi/vmw_pvscsi.o ../hw/scsi/esp.o ../hw/scsi/esp-pci.o ../hw/sd/sd.o ../hw/sd/core.o ../hw/sd/sdhci.o ../hw/timer/i8254_common.o ../hw/timer/i8254.o ../hw/timer/m48t59.o ../hw/timer/xilinx_timer.o ../hw/tpm/tpm_passthrough.o ../hw/tpm/tpm_util.o ../hw/usb/core.o ../hw/usb/combined-packet.o ../hw/usb/bus.o ../hw/usb/libhw.o ../hw/usb/desc.o ../hw/usb/desc-msos.o ../hw/usb/hcd-uhci.o ../hw/usb/hcd-ohci.o ../hw/usb/hcd-ehci.o ../hw/usb/hcd-ehci-pci.o ../hw/usb/hcd-xhci.o ../hw/usb/dev-hub.o ../hw/usb/dev-hid.o ../hw/usb/dev-wacom.o ../hw/usb/dev-storage.o ../hw/usb/dev-uas.o ../hw/usb/dev-audio.o ../hw/usb/dev-serial.o ../hw/usb/dev-network.o ../hw/usb/dev-bluetooth.o ../hw/usb/dev-smartcard-reader.o ../hw/usb/dev-mtp.o ../hw/usb/host-stub.o ../hw/virtio/virtio-rng.o ../hw/virtio/virtio-pci.o ../hw/virtio/virtio-bus.o ../hw/virtio/virtio-mmio.o ../hw/watchdog/watchdog.o ../hw/watchdog/wdt_i6300esb.o ../migration/migration.o ../migration/socket.o ../migration/fd.o ../migration/exec.o ../migration/tls.o ../migration/vmstate.o ../migration/qemu-file.o ../migration/qemu-file-channel.o ../migration/xbzrle.o ../migration/postcopy-ram.o ../migration/qjson.o ../migration/block.o ../net/net.o ../net/queue.o ../net/checksum.o ../net/util.o ../net/hub.o ../net/socket.o ../net/dump.o ../net/eth.o ../net/l2tpv3.o ../net/tap.o ../net/vhost-user.o ../net/tap-linux.o ../net/slirp.o ../net/filter.o ../net/filter-buffer.o ../net/filter-mirror.o ../net/colo-compare.o ../net/colo.o ../net/filter-rewriter.o ../qom/cpu.o ../replay/replay.o ../replay/replay-internal.o ../replay/replay-events.o ../replay/replay-time.o ../replay/replay-input.o ../replay/replay-char.o ../replay/replay-snapshot.o ../slirp/cksum.o ../slirp/if.o ../slirp/ip_icmp.o ../slirp/ip6_icmp.o ../slirp/ip6_input.o ../slirp/ip6_output.o ../slirp/ip_input.o ../slirp/ip_output.o ../slirp/dnssearch.o ../slirp/dhcpv6.o ../slirp/slirp.o ../slirp/mbuf.o ../slirp/misc.o ../slirp/sbuf.o ../slirp/socket.o ../slirp/tcp_input.o ../slirp/tcp_output.o ../slirp/tcp_subr.o ../slirp/tcp_timer.o ../slirp/udp.o ../slirp/udp6.o ../slirp/bootp.o ../slirp/tftp.o ../slirp/arp_table.o ../slirp/ndp_table.o ../ui/keymaps.o ../ui/console.o ../ui/cursor.o ../ui/qemu-pixman.o ../ui/input.o ../ui/input-keymap.o ../ui/input-legacy.o ../ui/input-linux.o ../ui/curses.o ../ui/vnc.o ../ui/vnc-enc-zlib.o ../ui/vnc-enc-hextile.o ../ui/vnc-enc-tight.o ../ui/vnc-palette.o ../ui/vnc-enc-zrle.o ../ui/vnc-auth-vencrypt.o ../ui/vnc-auth-sasl.o ../ui/vnc-ws.o ../ui/vnc-jobs.o ../ui/gtk.o ../ui/x_keymap.o trace/generated-helpers.o trace/control-target.o ../qom/object.o ../qom/container.o ../qom/qom-qobject.o ../qom/object_interfaces.o ../async.o ../thread-pool.o ../block.o ../blockjob.o ../main-loop.o ../iohandler.o ../qemu-timer.o ../aio-posix.o ../qemu-io-cmds.o ../replication.o ../block/raw_bsd.o ../block/qcow.o ../block/vdi.o ../block/vmdk.o ../block/cloop.o ../block/bochs.o ../block/vpc.o ../block/vvfat.o ../block/dmg.o ../block/qcow2.o ../block/qcow2-refcount.o ../block/qcow2-cluster.o ../block/qcow2-snapshot.o ../block/qcow2-cache.o ../block/qed.o ../block/qed-gencb.o ../block/qed-l2-cache.o ../block/qed-table.o ../block/qed-cluster.o ../block/qed-check.o ../block/vhdx.o ../block/vhdx-endian.o ../block/vhdx-log.o ../block/quorum.o ../block/parallels.o ../block/blkdebug.o ../block/blkverify.o ../block/blkreplay.o ../block/block-backend.o ../block/snapshot.o ../block/qapi.o ../block/raw-posix.o ../block/null.o ../block/mirror.o ../block/commit.o ../block/io.o ../block/throttle-groups.o ../block/nbd.o ../block/nbd-client.o ../block/sheepdog.o ../block/accounting.o ../block/dirty-bitmap.o ../block/write-threshold.o ../block/backup.o ../block/replication.o ../block/crypto.o ../nbd/server.o ../nbd/client.o ../nbd/common.o ../block/curl.o ../crypto/init.o ../crypto/hash.o ../crypto/hash-nettle.o ../crypto/aes.o ../crypto/desrfb.o ../crypto/cipher.o ../crypto/tlscreds.o ../crypto/tlscredsanon.o ../crypto/tlscredsx509.o ../crypto/tlssession.o ../crypto/secret.o ../crypto/random-gnutls.o ../crypto/pbkdf.o ../crypto/pbkdf-nettle.o ../crypto/ivgen.o ../crypto/ivgen-essiv.o ../crypto/ivgen-plain.o ../crypto/ivgen-plain64.o ../crypto/afsplit.o ../crypto/xts.o ../crypto/block.o ../crypto/block-qcow.o ../crypto/block-luks.o ../io/channel.o ../io/channel-buffer.o ../io/channel-command.o ../io/channel-file.o ../io/channel-socket.o ../io/channel-tls.o ../io/channel-watch.o ../io/channel-websock.o ../io/channel-util.o ../io/task.o  ../libqemuutil.a ../libqemustub.a  -lz -lcurl -lpixman-1   -lutil -lncurses -ltinfo    -lpng12   -lsasl2 -lnettle   -lgnutls   -lgtk-x11-2.0 -lgdk-x11-2.0 -lpangocairo-1.0 -latk-1.0 -lcairo -lgdk_pixbuf-2.0 -lgio-2.0 -lpangoft2-1.0 -lpango-1.0 -lgobject-2.0 -lglib-2.0 -lfontconfig -lfreetype   -lX11    -lfdt -lm -lgthread-2.0 -pthread -lglib-2.0    -lz -lrt
```

# Bookmarks
## People
* [Stefan Hajnoczi](http://blog.vmsplice.net/)
* [Bharata Rao](https://raobharata.wordpress.com/)
* [Richard WM Jones](https://rwmj.wordpress.com)

## QEMU/KVM
* [QEMU WIki](https://en.wikibooks.org/wiki/QEMU)
* [Don't get confusing when exploring QEMU](https://the-hydra.blogspot.com/2011/04/getting-confused-when-exploring-qemu.html)
* [Developing for non-x86 targets using QEMU](https://landley.net/aboriginal/presentation.html)
* [Live Migration](https://developers.redhat.com/blog/2015/03/24/live-migrating-qemu-kvm-virtual-machines/)
* [VFIO vs VirtIO](http://www.linux-kvm.org/page/10G_NIC_performance:_VFIO_vs_virtio)
* [Migration](https://www.linux-kvm.org/page/Migration)
* [Understanding QEMU devices](https://lists.gnu.org/archive/html/qemu-devel/2017-07/msg05939.html)
* [QEMU Testing](https://wiki.qemu.org/Testing)
* [PCI Hotplug](http://www.linux-kvm.org/page/Hotadd_pci_devices)
* [QEMU Options](https://wiki.gentoo.org/wiki/QEMU/Options)
* [VirtIO - Case of Study of IO paravirt.](https://lettieri.iet.unipi.it/virtualization/2016/20161124-io-paravirtualization-tour.pdf)
* [_Not_ deep dive in KVM driver](https://linux-kvm-internals.blogspot.com/)

## QEMU/TCG
* [Call custom function from TCG](https://fulcronz27.wordpress.com/2014/06/09/qemu-call-a-custom-function-from-tcg/)
* [Signal handling with QEMU User](https://stackoverflow.com/questions/31383859/signal-handling-with-qemu-user)
* [Debug OVMF](https://github.com/tianocore/tianocore.github.io/wiki/How-to-debug-OVMF-with-QEMU-using-GDB)
* [QEMU Code Flow](https://stackoverflow.com/questions/20675226/qemu-code-flow-instruction-cache-and-tcg)
* ![flow](https://i.stack.imgur.com/WI20w.jpg)

## Debug
* [Debugging via serial port](https://tthtlc.wordpress.com/2014/01/14/how-to-do-kernel-debugging-via-gdb-over-serial-port-via-qemu/)
* [Debugging Libvirt](https://events.static.linuxfound.org/sites/events/files/slides/Debugging-libvirt-QEMU-in-OpenStack-2015-CloudOpen-Eu.pdf)
* [How to troubleshoot VMs - PDF](https://vmsplice.net/~stefan/stefanha-fosdem-2015.pdf)
* [QEMU Tracepoints with SystemTAP](https://sourceware.org/legacy-ml/systemtap/2011-q3/msg00321.html)
* [How to write trace analysis scripts](http://blog.vmsplice.net/2011/03/how-to-write-trace-analysis-scripts-for.html)
* [Tracing GUEST execution](https://rwmj.wordpress.com/2016/03/17/tracing-qemu-guest-execution/)
* [Kernel and driver debugging with GDB](https://www.linux.com/training-tutorials/kernel-newbie-corner-kernel-and-module-debugging-gdb/)

# Hack
* [VM escape - case study](http://phrack.org/papers/vm-escape-qemu-case-study.html)
* [Homebrew QEMU](https://unixism.net/2019/10/sparkler-kvm-based-virtual-machine-manager/)

## PowerPC
* [Opcode table checks](https://sourceware.org/legacy-ml/binutils/2007-04/msg00252.html)
* [Hypercall ABI](http://www.linux-kvm.org/page/PowerPC_Hypercall_ABI)
* [PowerPC Exit timings](http://www.linux-kvm.org/page/PowerPC_Exittimings)

## C
* [Binary to Decimal](http://homepage.divms.uiowa.edu/~jones/bcd/decimal.html)
* [Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)

## Kernel
* [Understanding Kernel Oops](https://www.opensourceforu.com/2011/01/understanding-a-kernel-oops/)