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
* Open a new ticket in https://bugs.openjdk.java.net/projects/JDK/issues/JDK-8213225?filter=allopenissues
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
  * Code is **TOO LARGE**
  * Code is **NOT too HOT** (_executed not too often_)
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

# Testing
## JTREG
```Shell
$ JT_JAVA=/home/ziviani/openjdk/jdk_binaries/bin/java \
  /home/ziviani/openjdk/jtreg/bin/jtreg -va -conc:1 \
  -jdk:./build/jdk ./test/./hotspot/jtreg/compiler/jsr292/ContinuousCallSiteTargetChange.java
$ make test TEST=jtreg:test/hotspot/jtreg:tier1 JTREG="JOBS=40"
$ make test TEST=jtreg:test/hotspot/jtreg/serviceability/sa/TestInstanceKlassSizeForInterface.java
```
* https://hg.openjdk.java.net/jdk/jdk11/raw-file/tip/doc/testing.html
* https://htmlpreview.github.io/?https://github.com/openjdk/jdk/blob/master/doc/hotspot-unit-tests.html

## GTest
* Required version: 1.8.0
* [Github](https://github.com/google/googletest.git)
```Shell
$ git clone https://github.com/google/googletest.git
$ cd googletest
$ git checkout release-1.8.0
$ cd ../jdk/build
$ sh ../configure ... --with-gtest=/home/ziviani/googletest
```

## Microbenchmarks
* https://web.archive.org/web/20181018130828/http://java-performance.info:80/jmh
* https://www.oracle.com/technical-resources/articles/java/architect-benchmarking.html
```Shell
   $ hg clone http://hg.openjdk.java.net/code-tools/jmh/ openjdk-jmh
   $ cd openjdk-jmh
   $ mvn archetype:generate \
       -DinteractiveMode=false \
       -DarchetypeGroupId=org.openjdk.jmh \
       -DarchetypeArtifactId=jmh-java-benchmark-archetype \
       -DgroupId=com.mycompany \
       -DartifactId=benchmarks \
       -Dversion=1.0-SNAPSHOT
   $ cd benchmarks/
   $ mvn package
     (...)
   $ java  \
       -jar target/microbenchmarks.jar 
       (…)
```
* https://wiki.openjdk.java.net/display/HotSpot/MicroBenchmarks
* https://nitschinger.at/Using-JMH-for-Java-Microbenchmarking/

# Tracing
## Perf Map Agent
1. Get perf map agent for Java
```Shell
$ git clone https://github.com/jvm-profiling-tools/perf-map-agent.git
$ cd perf-map-agent
```
2. include the following code in `src/c/perf-map-agent.c`:
```C
JNIEXPORT jint JNICALL Agent_OnLoad(JavaVM *vm, char *options, void *reserved)
{
    open_map_file();

    jvmtiEnv *jvmti;
    (*vm)->GetEnv(vm, (void **)&jvmti, JVMTI_VERSION_1);
    enable_capabilities(jvmti);
    set_callbacks(jvmti);
    set_notification_mode(jvmti, JVMTI_ENABLE);

    return 0;
}
```
3. Configure the environment
```Shell
$ mkdir build
$ cd build
$ export JAVA_HOME=/home/ziviani/openjdk/jdk_binaries/jvm/openjdk-14-internal
```
4. Build
```Shell
$ cmake ..
$ make -j4
```
5. pass to java command:
```Shell
$ perf record -a -g -F 49 -- $JPATH/java \
  -agentpath:/home/ziviani/openjdk/perf-map-agent/build/out/libperfmap.so \
  -XX:+PreserveFramePointer
```

## FlameGraph
1. Download [FlameGraph](https://github.com/brendangregg/FlameGraph) and run `perf script`
```Shell
$ git clone https://github.com/brendangregg/FlameGraph
$ perf script > out.stacks01
```
2. Run flamegraph, output will be a **SVG** file
```Shell
$ cat out.stacks01 \
  | ../FlameGraph/stackcollapse-perf.pl \
  | grep -v cpu_idle \
  | ../FlameGraph/flamegraph.pl \
  --color=java \
  --hash > out.stacks01.svg
```

## OProfile
1. Download and build the latest version:
```Shell
$ wget https://prdownloads.sourceforge.net/oprofile/oprofile-1.4.0.tar.gz
$ tar xf oprofile-1.4.0.tar.gz
$ cd oprofile-1.4.0
$ ./configure --prefix=/home/ziviani/oprofile --with-java=/home/ziviani/openjdk/jdk/build/images/jdk
$ make -j8 install
```
2. Run the java program to profile:
```Shell
$ cd ~/oprofile/bin
$ sudo LD_LIBRARY_PATH=/home/ziviani/oprofile/lib/oprofile ./operf /home/ziviani/openjdk/jdk/build/images/jdk/bin/java -agentlib:jvmti_oprofile SimpleProgram
```

# Tuning
* Oracle Tips: https://www.oracle.com/java/technologies/java-tuning.html

# Utils
## IGV
Using Ideal Graph Visualizer
1. Open a vncserver in the server:
```Shell
[server] $ vncserver -xstartup /usr/bin/xterm
```
2. Create a tunnel locally:
```Shell
[local] $ ssh -L 5901:localhost:5901 -l ziviani 9.40.192.157
```

3. Connect to the vnc:
```Shell
[local] $ vncviewer -SecurityTypes VncAuth -passwd /home/ziviani/.vnc/passwd localhost:1
                                                   -------------------------
                                                   copied from [server]~/.vnc/passwd
```

4. In the vnc client, go to IGV and start it:
```Shell
[vnc] $ cd ~/jdk_gold/src/utils/IdealGraphVisualizer
[vnc] $ sh igv.sh
```

5. Run the desired application with the following options:
```Shell
$ ../openjdk/jdk_binaries/bin/java -Xcomp -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints -XX:CompileOnly=Simple.simple_comp -XX:PrintIdealGraphLevel=3 Simple
```

## Force C2
* Need to tension JAVA code in order to force C2 to kick in:
```Java
import java.io.IOException;

class Hello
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
$ jdk_binaries/bin/javac hello.java
$ jdk_binaries/bin/java -Xcomp -XX:CompileThreshold=1 -XX:-UseByteReverseInstruction Hello

BRW_OPCODE    = (31u << OPCODE_SHIFT | 155u << 1) ==> '0x7c000136'
                           26
hex(0x7e2f0136 & ((31 << 26) | (155 << 1)))       ==> '0x7c000136'
       +-> SIGILL
```

## Tunning
* Inlining tunning
  * `-XX:MaxInlineSize=35` __(largest inlineable method - bytecode)__
  * `-XX:InlineSmallCode=#` __(largest inlineable COMPILED method)__
  * `-XX:FreqInlineSize=#` __(largest frequently called method)__
  * `-XX:MaxInlineLevel=9` __(how deep calls can inline)__
  * `-XX:MaxRecursiveInlineLevel=#` __(recursive inline)__

# Benchmarking
## SPECjbb2015
```Shell
##
## This is an example of what a run sh script might look like
##

date
echo $CLASSPATH
CLASSPATH=./jbb.jar:./check.jar:$CLASSPATH
echo $CLASSPATH
export CLASSPATH

pkill java
ulimit -n 100000
ppc64_cpu --dscr=1

## Memory
echo 0 > /proc/sys/vm/nr_hugepages
free && sync && echo 3 > /proc/sys/vm/drop_caches && free

## OS scheduler
echo 1000 > /proc/sys/kernel/sched_migration_cost_ns
echo 150000000 > /proc/sys/kernel/sched_min_granularity_ns
echo 1000000000 > /proc/sys/kernel/sched_wakeup_granularity_ns

## CPU governor
cpupower frequency-set -g performance -u 3.8Ghz -d 3.8Ghz

JVM_ARGS=''

/root/bin/bin/java -fullversion
/root/bin/bin/java -Xms8g -Xmx8g -Xmn5g -XX:ParallelGCThreads=48 -XX:TargetSurvivorRatio=90 -XX:-UseBiasedLocking -XX:+PrintBytecodeHistogram spec.jbb.JBBmain -propfile SPECjbb.props
date
```

## SPECjvm2008
* need OpenJDK 8 **with -devel packages installed**
* https://www.spec.org/jvm2008

## Installing
* Accept default values
```Shell
$ dnf install -y vim tmux tar java-1.8.0-openjdk.ppc64le java-1.8.0-openjdk-devel.ppc64le kernel-tools
$ java -jar SPECjvm2008_1_01_setup.jar -i console
```
* If the system has more than one numa node, then it could be necessary to install numactl and run the tests like
```Shell
$ numactl --physcpubind=0-63 --membind=0-63 javac -jar ...
```
* Trial run
```Shell
$ cd /SPECjvm2008 # default installed here
$ java -jar SPECjvm2008.jar -wt 5s -it 5s -bt 2 compress

SPECjvm2008 Peak
  Properties file:   none
  Benchmarks:        compress

  WARNING: Run will not be compliant.
  Not a compliant sequence of benchmarks for publication.
  Property specjvm.iteration.time must be at least 240 seconds for publication.

  Kit signature and checksum is validated.
  This can take several minutes.
  Use argument '-ikv' to skip this.
  ....................................passed.

--- --- --- --- --- --- --- --- ---

  Benchmark:   check
  Run mode:    static run
  Test type:   functional
  Threads:     1
  Iterations:  1
  Run length:  1 operation

Iteration 1 (1 operation) begins: Tue Jun 23 00:05:41 EDT 2020
Iteration 1 (1 operation) ends:   Tue Jun 23 00:05:41 EDT 2020
Iteration 1 (1 operation) result: PASSED

Valid run!


--- --- --- --- --- --- --- --- ---

  Benchmark:   compress
  Run mode:    timed run
  Test type:   multi
  Threads:     2
  Warmup:      5s
  Iterations:  1
  Run length:  5s

Warmup (5s) begins: Tue Jun 23 00:05:42 EDT 2020
Warmup (5s) ends:   Tue Jun 23 00:05:48 EDT 2020
Warmup (5s) result: 93.28 ops/m

Iteration 1 (5s) begins: Tue Jun 23 00:05:48 EDT 2020
Iteration 1 (5s) ends:   Tue Jun 23 00:05:55 EDT 2020
Iteration 1 (5s) result: 98.90 ops/m

Valid run!
Score on compress: 98.90 ops/m

Results are stored in: 
/SPECjvm2008/results/SPECjvm2008.001/SPECjvm2008.001.raw
Generating reports in:
/SPECjvm2008/results/SPECjvm2008.001

Noncompliant composite result: 98.9 ops/m
```

## Problem AES
* Script:
```Shell
#!/bin/bash
$ pushd /home/ziviani/SPECjvm2008
$ /home/ziviani/openjdk/jdk_binaries/bin/java                                    \
    -Djava.awt.headless=true -Xmx512m                                            \
    --limit-modules=java.base,java.desktop,java.sql,java.naming,java.xml -server \
    -Djava.io.tmpdir=/tmp/zvn/benchmarks/results                                 \
    -jar /home/ziviani/SPECjvm2008/SPECjvm2008.jar                               \
    -wt 45 -it 45 -bt 8 --base -ikv compress crypto.aes
$ popd
```
* Run
```Shell
$ for i in {0..99}; do echo $i; ./doit.sh; done
```

## Script
```Shell
#!/bin/bash
  
pkill java 
ulimit -n 100000
ppc64_cpu --dscr=1

## Memory
echo 0 > /proc/sys/vm/nr_hugepages
sync && echo 3 > /proc/sys/vm/drop_caches

## OS scheduler
echo 1000 > /proc/sys/kernel/sched_migration_cost_ns
echo 150000000 > /proc/sys/kernel/sched_min_granularity_ns
echo 1000000000 > /proc/sys/kernel/sched_wakeup_granularity_ns

## CPU governor
cpupower frequency-set -g performance -u 3.8Ghz -d 3.8Ghz > /dev/null 2>&1

JVM_ARGS='-Xms8g -Xmx8g -Xmn5g -XX:ParallelGCThreads=48 -XX:+CMSScavengeBeforeRemark -XX:TargetSurvivorRatio=90 -XX:+UseParallelOldGC -XX:+AggressiveOpts'

pushd /SPECjvm2008/ > /dev/null
java $JVM_ARGS -XX:+UseBiasedLocking -jar SPECjvm2008.jar -ikv -wt 5s -i 10
java $JVM_ARGS -XX:-UseBiasedLocking -jar SPECjvm2008.jar -ikv -wt 5s -i 10
popd > /dev/null
```

# Bookmarks
## lxvd2x|stxvd2x, lxvl|stxvl
* https://gcc.gcc.gnu.narkive.com/cYDbz5LJ/lvx-versus-lxvd2x-on-power8
* https://gcc.gnu.org/legacy-ml/gcc/2015-03/msg00140.html
* https://gcc.gnu.org/legacy-ml/gcc/2015-03/msg00140.html

## xxeval
* https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg235540.html

## New instructions
* https://developer.amd.com/wordpress/media/2012/10/AddingNewInstructionsToHotspot1.pdf