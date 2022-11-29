# Cross-compiling
```Shell
$ ARCH=ppc64le CROSS_PREFIX=powerpc64le-linux-gnu- ./configure -s
$ make
$ ../../qemu/qemu-devel/build/ppc64le-linux-user/qemu-ppc64le -cpu POWER9 ./risu -h <host> /tmp/test.bin
```

# Tuning
## DSCR
* Reference: **PowerISA_public.v3.0B.pdf**
* Data Stream Control Register (DSCR) allow user to have some control of **prefetch** of data stream in the processor.
```
 - bits  0-38: not used
 - bit     39: SWTE (software transient enable)
 - bit     40: HWTE (hardware transiend enable)
 - bit     41: STE (store transient enable)
 - bit     42: LTE (load transient enable)
 - bit     43: SWUE (software unit count enable)
 - bit     44: HWUE (hardware unit count enable)
 - bits 45-54: UNITCNT (unit count)
 - bits 55-57: URG (depth attainment urgency)
 - bit     58: LSD (load stream disable)
 - bit     59: SNSE (stride-n stream enable)
 - bit     60: SSE (store stream enable)
 - bits 61-63: DPFD (default prefetch depth) - the most important for us here,
               supply prefetch depth for hw and sw-detected stream
               0 - default
               1 - none
               2 - shallowest
               3 - shallow
               4 - medium
               5 - deep
               6 - deeper
               7 - deepest
               This is an estimate of how many elements ahead of the point
               of the stream use the latency-reducing action should go. The value
               reflects a comparison of the rate of consumption of the elements
               of the data stream and the latency to bring an arbitrary element
               of the stream into cache.
```
* The latency-reducing actions taken in response to a program's hints about access to a data stream, including the depth and urgency parameters, may vary based on its behavior and on the behavior of other programs sharing platform resources, as well as on the design of the platform resources they use. Without actually changing the stream specification or DSCR parameters, the processor may adjust its actions (e.g. slow down prefetches or be more selective choosing them) based on their effectiveness and on the availability of storage bandwidth. In general, the goal of this variation is to improve overall system performance and fairness across the set of programs that share resources. There often will be a performance benefit, however, from adjusting stream specifications to the platform and co-resident programs to adjust for these actions by the processor.

## Kernel structs
* thread_struct:
  * dscr         - thread DSCR value
  * dscr_inherit - thread has changed default DSCR
* PACA:
  * dscr_default - per-CPU DSCR default value
* sysfs.c:
  * dscr_default - system DSCR default value
* sysfs interface:
  * Global DSCR default: `/sys/devices/system/cpu/dscr_default`
  * CPU specific DSCR default: `/sys/devices/system/cpu/cpuN/dscr`
```Shell
$ ppc64_cpu --help
Usage: ppc64_cpu [command] [options]
...
ppc64_cpu --dscr                    # Get current DSCR system setting
ppc64_cpu --dscr=<val>              # Change DSCR system setting
ppc64_cpu --dscr [-p <pid>]         # Get DSCR setting for process <pid>
ppc64_cpu --dscr=<val> [-p <pid>]   # Change DSCR setting for process <pid>
...
```
