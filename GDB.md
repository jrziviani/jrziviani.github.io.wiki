# Breakpoints
## Conditional Breakpoint
```Shell
(gdb) break context_switch if next == init_task
```
## Command 
* run a command when hit a breakpoint
```Shell
(gdb) b do_mmap_pgoff
Breakpoint 1 at 0xffffffff8111a441: file mm/mmap.c, line 940.
(gdb) command 1
Type commands for when breakpoint 1 is hit, one per line.
End with a line saying just "end".
> print addr
> print len
> print prot
> end
```

# Arguments
* `gdb --args`
  * Pass arguments to the program
  ```Shell
  $ gdb --args pizzamaker --deep-dish --toppings=pepperoni
  ```

# Substitute Path
* When debug symbols points to absolute paths, `substitute-path` makes the conversion to the source path
 ```Bash
 $ apt-get source linux-image-2.6.32-25-generic
 $ sudo apt-get install linux-image-2.6.32-25-generic-dbgsym
 $ gdb /usr/lib/debug/boot/vmlinux-2.6.32-25-generic
 ```
 ```Bash
 (gdb) list schedule
 5519    /build/buildd/linux-2.6.32/kernel/sched.c: No such file or directory.
     in /build/buildd/linux-2.6.32/kernel/sched.c
 (gdb) set substitute-path /build/buildd/linux-2.6.32 /home/nelhage/src/linux-2.6.32/
 (gdb) list schedule
 5519
 5520    static void put_prev_task(struct rq *rq, struct task_struct *p)
 5521    {
 5522        u64 runtime = p->se.sum_exec_runtime - p->se.prev_sum_exec_runtime;
 5523
 5524        update_avg(&p->se.avg_running, runtime);
 5525
 5526        if (p->state == TASK_RUNNING) {
 ```

# Macros
```Shell
$ make KCFLAGS=-ggdb3
```
```Shell
(gdb) break schedule
(gdb) continue
(gdb) p/x GFP_ATOMIC
$1 = 0x20
(gdb) p task_is_stopped_or_traced(init_task)
$2 = 0
(gdb) macro expand task_is_stopped_or_traced(init_task)
expands to: ((init_task->state & (4 | 8)) != 0)
(gdb) info macro task_is_stopped_or_traced
Defined at include/linux/sched.h:218
  included at include/linux/nmi.h:7
  included at kernel/sched.c:31
#define task_is_stopped_or_traced(task) ((task->state & (__TASK_STOPPED | __TASK_TRACED)) != 0)
```
