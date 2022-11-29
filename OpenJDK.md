# General
## Compiling
* with everything I usually need
```Shell
$ sh ../configure                              \
   --with-debug-level=slowdebug                \
   --with-native-debug-symbols=internal        \
   --prefix=/home/ziviani/openjdk/jdk_binaries \
   --disable-docs                              \
   --disable-bootstrap                         \
   --disable-hotspot-test-in-build             \
   --with-jtreg=/home/ziviani/openjdk/jtreg/build/images/jtreg

$ make hotspot   # rebuild only hotspot
$ make LOG=debug # useful to see AD files build
```

## Compiling JTREG
```Shell
$ hg clone https://hg.openjdk.java.net/code-tools/jtreg
$ sh make/build-all.sh /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.252.b09-1.fc32.ppc64le
```

## IdealGraphVisualizer
* Need ===> JDK8 <===
```Shell
$ cd ~
$ cd openjdk/jdk/src/utils/IdealGraphVisualizer
$ ant build
```

# Patches
## Steps
1. Open a new ticket in https://bugs.openjdk.java.net/projects/JDK/issues/JDK-8213225?filter=allopenissues
  * example: https://bugs.openjdk.java.net/browse/JDK-8235791

## Patches
### Byte Reverse
* RFR(M): 8248190: PPC: Enable Power10 system and use new byte-reverse
* https://mail.openjdk.java.net/pipermail/hotspot-compiler-dev/2020-June/038748.html
```Java
import java.io.IOException;

class ReverseBytes
{
    public static void main(String[] args) throws IOException
    {
        for (int i = 0; i < 1000000; ++i) {
            if (Integer.reverseBytes(0x12345678) != 0x78563412) {
                throw new RuntimeException();
            }

            if (Long.reverseBytes(0x123456789ABCDEF0L) != 0xF0DEBC9A78563412L) {
                throw new RuntimeException();
            }

            if (Short.reverseBytes((short)0x1234) != (short)0x3412) {
                throw new RuntimeException();
            }

            if (Character.reverseBytes((char)0xabcd) != (char)0xcdab) {
                throw new RuntimeException();
            }
        }
        System.out.println("ok");
    }
}
```
```Shell
$ openjdk/jdk_binaries/bin/java -Xcomp -XX:CompileThreshold=1 -XX:-TieredCompilation -XX:+UnlockDiagnosticVMOptions -XX:+PrintOptoAssembly -XX:-UseSIGTRAP -XX:+UseByteReverseInstructions ReverseBytes | grep 'BRD\|BRH\|BRW\|EXTSH'
054     BRW  R17, R18
070     BRD  R14, R14
080     BRH   R14, R15
        EXTSH R14, R14
0a0     BRH  R17, R15
```

## Load array
* https://openpowerfoundation.org/wp-content/uploads/resources/Vector-Intrinsics/Vector-Intrinsics-20180306.pdf
* https://gcc.gnu.org/legacy-ml/gcc-patches/2015-12/msg02172.html
* RFR(M): 8248191: PPC: Implement Load/Store Vector with lxvl/stxvl in Power10
* https://mail.openjdk.java.net/pipermail/hotspot-compiler-dev/2020-July/038813.html
```Shell
$ make test TEST=jtreg:test/hotspot/jtreg:tier1 JTREG="JOBS=40"

# forcing lxvl error (load only 8 bytes)
==============================
Test summary
==============================
   TEST                                              TOTAL  PASS  FAIL ERROR   
>> jtreg:test/hotspot/jtreg:tier1                     1464  1423    41     0 <<
==============================
TEST FAILURE

# using lxvl
==============================
Test summary
==============================
   TEST                                              TOTAL  PASS  FAIL ERROR   
>> jtreg:test/hotspot/jtreg:tier1                     1464  1462     2     0 <<
==============================

# using old instruction
==============================
Test summary
==============================
   TEST                                              TOTAL  PASS  FAIL ERROR   
>> jtreg:test/hotspot/jtreg:tier1                     1464  1462     2     0 <<
==============================
TEST FAILURE
```

* Testing the instructions
```C
#include <stdio.h>
#include <inttypes.h>
#include <time.h>
#include <stdlib.h>

#define TOTAL_RUN 10

typedef __int128_t __attribute__((__vector_size__(16))) vector_128_t;

typedef union
{
    vector_128_t v;
    uint8_t uc[sizeof(__int128_t)];
} v128_t;

void print_vector(vector_128_t *v)
{
    size_t i = 15;
    v128_t vec = { .v = *v };
    printf("0x");
    do {
        printf("%x", vec.uc[i]);
    } while (--i);
    printf("%x", vec.uc[i]);
    printf("\n");
}

int main(void)
{
    clock_t start;
    size_t TOTAL = 409600000UL;
    double median[4] = { 0.0 };

    vector_128_t vrt = (vector_128_t){ 0ULL };
    unsigned long ra[2] = {0x1123456789ABCDEF, 0x1123456789ABCDEF};
    unsigned long rb = (16UL << 56);
    //rb = 0;

    unsigned char *rx = malloc(TOTAL);
    unsigned char *px = NULL;

    unsigned int ret[4] = { 0 };
    unsigned char *tmp = (unsigned char*)&ret;
    vector_128_t vrs = (vector_128_t){ 150ULL };

    goto store;

    for (int run = 1; run <= TOTAL_RUN; run++) {
        printf("Run case #%d ... ", run);
        fflush(stdout);
        for (size_t i = 0; i < TOTAL; i++) {
                for (size_t i = 0; i < TOTAL; i++) {
            rx[i] = (i % 15) + '0';
        }

        start = clock();
        for (size_t i = 0; i < 100000; i++) {
            for (size_t j = 0; j < 4096; j++) {
                px = &rx[0] + j + (i * 4096);

                asm volatile("lxvl %x0, %1, %2\n\t"
                             : "=&wa"(vrt)
                             : "r"(px), "r"(rb));
            }
            //printf("0x%hhn: %c, ", px, rx[0]);
            //printf("0x%x, ", px);
            //printf("0x%x, ", rx + (i * 4096));
        }
        median[0] += ((double)clock() - start) / CLOCKS_PER_SEC;
        //printf("\nlxvl time [1]: %f secs\n", ((double)clock() - start) / CLOCKS_PER_SEC);

        start = clock();
        for (int i = 0; i < 4096; i++) {
            for (int j = 0; j < 100000; j++) {
                px = &rx[0] + (j * 4096) + i;

                asm volatile("lxvl %x0, %1, %2\n\t"
                             : "=&wa"(vrt)
                             : "r"(px), "r"(rb));
            }
        }
        median[1] += ((double)clock() - start) / CLOCKS_PER_SEC;
        //printf("lxvl time [2]: %f secs\n", ((double)clock() - start) / CLOCKS_PER_SEC);
        //print_vector(&vrt);

        vrt = (vector_128_t){ 0ULL };

        start = clock();
        for (int i = 0; i < 100000; i++) {
            for (int j = 0; j < 4096; j++) {
                px = &rx[0] + j + (i * 4096);

                asm volatile("lxvd2x %x0, 0, %1\n\t"
                             : "=&wa"(vrt)
                             : "r"(px));
            }
        }
        median[2] += ((double)clock() - start) / CLOCKS_PER_SEC;
        //printf("lxv2d time [1]: %f secs\n", ((double)clock() - start) / CLOCKS_PER_SEC);
        //print_vector(&vrt);

        start = clock();
        for (int i = 0; i < 4096; i++) {
            for (int j = 0; j < 100000; j++) {
                px = &rx[0] + i + (j * 4096);

                asm volatile("lxvd2x %x0, 0, %1\n\t"
                             : "=&wa"(vrt)
                             : "r"(px));
            }
        }
        median[3] += ((double)clock() - start) / CLOCKS_PER_SEC;
        //printf("lxv2d time [2]: %f secs\n", ((double)clock() - start) / CLOCKS_PER_SEC);
        printf("done.\n");
    }

    printf("lxvl   time [1]: %f secs\n", median[0] / TOTAL_RUN);
    printf("lxvl   time [2]: %f secs\n", median[1] / TOTAL_RUN);
    printf("lxvd2x time [1]: %f secs\n", median[2] / TOTAL_RUN);
    printf("lxvd2x time [2]: %f secs\n", median[3] / TOTAL_RUN);

    free(rx);

    /*
    asm volatile("lxvl %x0, %1, %2\n\t"
                 : "=&wa"(vrt)
                 : "r"(rap),"r"(rb));
    */
    /*
    vector_128_t vrt = (vector_128_t){ 0ULL };
    unsigned long ra[2] = {0x1123456789ABCDEF, 0x1123456789ABCDEF};
    unsigned long rb = (16UL << 56);
    */
store:
    for (size_t i = 0; i < 100000; i++) {
        for (size_t j = 0; j < 4096; j++) {
            asm volatile("stxvl %x0, %1, %2\n\t"
                    :
                    : "wa"(vrs), "r"(&ret), "r"(rb));
        }
    }


    return 0;
}
```

# GDB Debugging
## GDB init
```Shell
$ cat ~/.gdbinit
handle SIGSEGV nostop noprint pass
handle SIGBUS nostop noprint pass
handle SIGFPE nostop noprint pass
handle SIGPIPE nostop noprint pass
handle SIGILL nostop noprint pass
set confirm off
set breakpoint pending on
thread apply all bt
set overload-resolution off
```

## Calling Hotspot helpers
* Inside GDB:
```Shell
call help()
"Executing help"
basic
  pp(void* p)   - try to make sense of p
  pv(intptr_t p)- ((PrintableResourceObj*) p)->print()
  ps()          - print current thread stack
  pss()         - print all thread stacks
  pm(int pc)    - print Method* given compiled PC
  findm(intptr_t pc) - finds Method*
  find(intptr_t x)   - finds & prints nmethod/stub/bytecode/oop based on pointer into it
  pns(void* sp, void* fp, void* pc)  - print native (i.e. mixed) stack trace. E.g.
                   pns($sp, $rbp, $pc) on Linux/amd64 and Solaris/amd64 or
                   pns($sp, $ebp, $pc) on Linux/x86 or
                   pns($sp, 0, $pc)    on Linux/ppc64 or
                   pns($sp + 0x7ff, 0, $pc) on Solaris/SPARC
                 - in gdb do 'set overload-resolution off' before calling pns()
                 - in dbx do 'frame 1' before calling pns()
misc.
  flush()       - flushes the log file
  events()      - dump events from ring buffers
compiler debugging
  debug()       - to set things up for compiler debugging
  ndebug()      - undo debug
```
```Shell
(gdb) call pns($sp, 0, $pc)
    "Executing pns"
    Native frames: (J=compiled Java code, A=aot compiled Java code, j=interpreted, Vv=VM code, C=native code)
    v  ~StubRoutines::CRC32_updateBytes
    j  java.util.zip.CRC32.update([BII)V+44 java.base
    j  TestCRC32.main([Ljava/lang/String;)V+68
    v  ~StubRoutines::call_stub
    V  [libjvm.so+0xc97eec]  JavaCalls::call_helper(JavaValue*, methodHandle const&, JavaCallArguments*, Thread*)+0x6c0
    V  [libjvm.so+0x1234378]  os::os_exception_wrapper(void (*)(JavaValue*, methodHandle const&, JavaCallArguments*, Thread*), JavaValue*, methodHandle const&, JavaCallArguments*, Thread*)+0x54
    V  [libjvm.so+0xc97804]  JavaCalls::call(JavaValue*, methodHandle const&, JavaCallArguments*, Thread*)+0xe8
    V  [libjvm.so+0xdac2e0]  jni_invoke_static(JNIEnv_*, JavaValue*, _jobject*, JNICallType, _jmethodID*, JNI_ArgumentPusher*, Thread*)+0x220
    V  [libjvm.so+0xdca28c]  jni_CallStaticVoidMethod+0x408
    C  [libjli.so+0x602c]  JavaMain+0x101c
    C  [libpthread.so.0+0x8ae0]  start_thread+0x100
```

## General
* Print info about compiled methods
  * `-XX:+PrintCompilation`
* Print info about inlining decision
  * `-XX:+PrintInlining`
* Print assembly code
  * `-XX:+PrintAssembly`
  * `-XX:+PrintOptoAssembly` (_C2 only_)
* Dumps compilation information (_hotspot.log_ | hotspot_pid%.log)
  * `-XX:+LogCompilation`
* Print intrinsic code called from C2
  * `-XX:+PrintStubCode`
* Forces C2 to kick in immediately
  * `-XX:-TieredCompilation` `-Xcomp`
* Specify machine architecture when printing assembly
  * `-XX:PrintAssemblyOptions=power9`
* Control compilation policy
  * `-XX:CompileCommand=...`
  * Control method compilation
    * `-XX:CompileCommand=exclude class.name::methodName` _[method signature]_
    * `exclude`: never compile
    * `inline`: always inline
    * `dontinline`: never inline

## Examples
```Shell
$ java -XX:+PrintCompilation
988     1       java.lang.String::hashCode (55 bytes)
1271    2       sun.nio.cs.UTF_8$Encoder::encode (361 bytes)
1406    3       java.lang.String::charAt (29 bytes)
2043  470 % !   jdk.nashorn.internal.ir.FunctionNode::accept @ 136 (265 bytes)
         +---+
           |
           +--> % (OSR compilation)
           +--> ! (has exception handles, may be expensive)
           +--> s (synchronized method)

2028  466 n     java.lang.Class::isArray (native)
          |
          +--> n (native method)

621   160       java.lang.Object::equals (11 bytes) made not entrant
                                                   +----------------+
                                                         |
     don't allow new calls into this compiled version <--+

1807  160       java.lang.Object::equals (11 bytes) made zombie
                                                   +-----------+
                                                         |
               can safely throw away compiled version <--+
```

* No JIT can happens because:
  * Code is '''TOO LARGE'''
  * Code is '''NOT''' ''too'' '''HOT''' (''executed not too often'')
```Shell
$ java -XX:+PrintCompilation -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining
75      1       java.lang.String::hashCode (55 bytes)
88      2       sun.nio.cs.UTF_8$Encoder::encode (361 bytes)
                @ 14 java.lang.Math::min (11 bytes) (intrinsic)
                @ 139 java.lang.Character::isSurrogate (18 bytes) never executed
103     3       java.lang.String::charAt (29 bytes)
```
* Intrinsics
  * Known to the JIT compiler
  * method bytcode is ignored
  * inserts best native code
  * Existing intrinsics
    * `String::equals`, `Math::*`, `System::arraycopy`, `Object::hashCode`
    * `Object::getClass`, `sun.misc.Unsafe::*`
```Shell
$ java -XX:CompileOnly=java.util.zip.CRC32::update -XX:+PrintStubCode -XX:+PrintAssembly crc32 | fgrep "StubRoutines::CRC32_updateBytes"
```

## Stuff
```Shell
$ jdk_gold/build/jdk/bin/java -Xcomp -XX:CompileThreshold=1 -XX:-TieredCompilation -XX:+UnlockDiagnosticVMOptions -XX:+PrintOptoAssembly -XX:-UseSIGTRAP LoadArray | grep 'LXV\|STXV'
44c     LXVD2X      VSR32, [R17]        // load 16-byte Vector
450     STXVD2X     [R19], VSR32        // store 16-byte Vector
4d4     LXVD2X      VSR32, [R20]        // load 16-byte Vector
4f0     STXVD2X     [R31], VSR32        // store 16-byte Vector
4f4     LXVD2X      VSR32, [R5]         // load 16-byte Vector
```

## AD Files
* build with `LOG=debug`
* OUTPUT_DIR/hotspot/variant-server/gensrc/adfiles
* Patch to pring generated code:
```Cpp
From 1580635b591fe054094707d93c897095cf76c95f Mon Sep 17 00:00:00 2001
From: Jose Ricardo Ziviani <joserz@linux.ibm.com>
Date: Fri, 16 Oct 2020 21:43:55 -0300
Subject: [PATCH] debug1

---
 src/hotspot/share/adlc/output_c.cpp | 15 +++++++++++++++
 1 file changed, 15 insertions(+)

diff --git a/src/hotspot/share/adlc/output_c.cpp b/src/hotspot/share/adlc/output_c.cpp
index 674748dd1aa..4e76c76c560 100644
--- a/src/hotspot/share/adlc/output_c.cpp
+++ b/src/hotspot/share/adlc/output_c.cpp
@@ -1439,6 +1439,12 @@ void ArchDesc::defineExpand(FILE *fp, InstructForm *node) {
     unsigned      numo     = node->num_opnds() +
                                 node->_exprule->_newopers.count();
 
+    /*
+      if (node->_ident == std::string("cmpL3_reg_reg_bc")) {
+        fprintf(fp," printf(\"init ------------\\n\");\n");
+      }
+    */
+
     // If necessary, generate any operands created in expand rule
     if (node->_exprule->_newopers.count()) {
       for(node->_exprule->_newopers.reset();
@@ -1583,6 +1589,15 @@ void ArchDesc::defineExpand(FILE *fp, InstructForm *node) {
             fprintf(fp,"  n%d->set_opnd_array(%d, op%d->clone()); // %s\n",
                     cnt, new_pos, exp_pos-node->num_opnds(), opid);
             // Check for who defines this operand & add edge if needed
+            /*
+            if (node->_ident == std::string("cmpL3_reg_reg_bc")) {
+                fprintf(fp,"  if (tmp3 != NULL) {\n");
+                fprintf(fp,"    printf(\"ZVN 0x%%llx\\n\", tmp3);\n");
+                fprintf(fp,"    tmp3->fast_dump();\n");
+                fprintf(fp, " } else printf(\"TMP3 NULL\\n\");\n");
+                //fprintf(fp,"printf(\"===>%%lld\\n\", op0->as_ConditionRegister(ra_,this);\n");
+            }
+            */
             fprintf(fp,"  if(tmp%d != NULL)\n", exp_pos);
             fprintf(fp,"    n%d->add_req(tmp%d);\n", cnt, exp_pos);
           }
-- 
2.28.0
```

## References
* https://wiki.openjdk.java.net/display/HotSpot/PrintAssembly
* https://jcdav.is/2015/08/30/reading-assembly-from-hotspot/


