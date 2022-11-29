# Internals

## GIT Server
* https://github.com/gcc-mirror/gcc.git

## Debugging
```Bash
$ gcc test.c -o test -fdump-rtl-all
$ gcc test.c -o test -fdump-tree-all
```

## PowerPC
* PowerPC file is [gcc tree]/gcc/config/rs6000/rs6000.md

## Relevant links
* [setbc commit](https://github.com/gcc-mirror/gcc/commit/98329e3f5b85acc50d08c3f0680a30f6e728c033)
* [setbc review](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg214090.html)
* [setbc review II](https://reviews.llvm.org/D86252)

# IOMap - scratching

## iomap_good.c
* Who knows why I named it good...:-\
```C
#include <sys/mman.h>
#include <stdio.h>
#include <stdint.h>
#include <unistd.h>
#include <fcntl.h>
#include <altivec.h>

#include <stdlib.h>
#define DEVICE "/dev/mem"
#define ulong unsigned long 

typedef __int128_t __attribute__((__vector_size__(16))) vector_128_t;

typedef union {
    vector_128_t v;
    unsigned char uc[sizeof(__int128_t)];
} v128_t;


void print_bytes(unsigned int n)
{
    printf("%x", n);
}

void printer(vector_128_t *v)
{
    //size_t i = sizeof(__int128_t) - 1; // nibbles
    size_t i = 15;
    v128_t vec = { .v = *v };

    printf("0x");
    do {
        print_bytes(vec.uc[i]);
    } while (--i);
    print_bytes(vec.uc[i]);
    printf("\n");
}

__int128_t load(unsigned long long hi, unsigned long long lo)
{
    __int128_t x = ((__int128_t)hi << 64) | (lo & 0xffffffffffffffff);
    return x;
}

int main()
{
    //ulong io_base = 0x250000010000; // <= value goes here
    //ulong io_base   = 0x210000040000;
    ulong io_base = 0x210000030000;
    //ulong io_base = 0x210000040000;

    void *io_mem;

    volatile uint32_t *io_address;
    uint64_t write_data = 0x1234;
    uint64_t read_data = 0;
    uint32_t *address = (uint32_t*)malloc(sizeof(vector_128_t));

    vector_128_t vrt = (vector_128_t){ 0ULL };
    vector_128_t vrs = (vector_128_t){ load(0x1234567855554444, 0xAAAABBBB87654321) };

    int iofd;

    // map the memory
    iofd = open(DEVICE, O_RDWR);
    if (iofd == -1) {
        fprintf(stderr, "can't open /dev/mem for rw\n");
        return 1;
    }

    io_mem = mmap(NULL,
                  sizeof(vector_128_t),
                  PROT_READ | PROT_WRITE,
                  MAP_SHARED,
                  iofd,
                  io_base);

    if (io_mem == MAP_FAILED) {
        fprintf(stderr, "can't map mmio\n");
        return 2;
    }

    close(iofd);

    // set the address
    io_address = io_mem;

    // write
    //*io_address = write_data;

    asm volatile ("stvx %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(address));

    asm volatile ("stvx %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(io_address));

/*
    asm volatile ("stxvd2x %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(io_address));
*/
    // read
    //read_data = *io_address;
    vrt = *(vector_128_t*)io_address;
    printf("io_address: %p\n", io_address);
    printer(&vrt);

    asm volatile ("vxor 0, 0, 0\n\t");

    asm volatile ("lvx %0, 0, %1\n\t"
                  : "=&v"(vrt)
                  : "r"(address));
                  /*: "=&v"(vrt));*/

    printf("address: %p\n", address);
    printer(&vrt);

    asm volatile ("stvx %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(io_address));
    asm volatile ("vxor 0, 0, 0\n\t");

    asm volatile ("lvx %0, 0, %1\n\t"
                  : "=&v"(vrt)
                  : "r"(io_address));
                  /*: "=&v"(vrt));*/

    printf("io_address: %p\n", io_address);
    printer(&vrt);

    //printf("read_data: 0x%x\n", read_data);
/*
    if (read_data == write_data) {
        fprintf(stdout, "read/write are ok: 0x%x\n", read_data);
    }
    else {
        fprintf(stdout, "ohhh :-( => write: 0x%x - read: 0x%x\n", write_data, read_data);
    }
*/
    if (munmap(io_mem, getpagesize())) {
        fprintf(stderr, "wow, can't unmap?\n");
        return 3;
    }

    return 0;
}
```

## iomap.c
```C
#include <sys/mman.h>
#include <stdio.h>
#include <stdint.h>
#include <unistd.h>
#include <fcntl.h>
#include <altivec.h>

#include <stdlib.h>
#define DEVICE "/dev/mem"
#define ulong unsigned long 

typedef __int128_t __attribute__((__vector_size__(16))) vector_128_t;

typedef union {
    vector_128_t v;
    unsigned char uc[sizeof(__int128_t)];
} v128_t;


void print_bytes(unsigned int n)
{
    printf("%x", n);
}

void printer(vector_128_t *v)
{
    size_t i = 15;
    v128_t vec = { .v = *v };

    printf("0x");
    do {
        print_bytes(vec.uc[i]);
    } while (--i);
    print_bytes(vec.uc[i]);
    printf("\n");
}

__int128_t load(unsigned long long hi, unsigned long long lo)
{
    __int128_t x = ((__int128_t)hi << 64) | (lo & 0xffffffffffffffff);
    return x;
}

int main()
{
    //ulong io_base   = 0x210000040000;
    ulong io_base = 0x210000030000;
    //ulong io_base = 0x210000040000;

    void *io_mem;

    volatile uint64_t *io_address;
    uint64_t *address = (uint64_t*)malloc(sizeof(vector_128_t));

    vector_128_t vrt = (vector_128_t){ 0ULL };
    vector_128_t vrs = (vector_128_t){ load(0x1234567855554444, 0xAAAABBBB87654321) };

    int iofd;

    // map the memory
    iofd = open(DEVICE, O_RDWR);
    if (iofd == -1) {
        fprintf(stderr, "can't open /dev/mem for rw\n");
        return 1;
    }

    io_mem = mmap(NULL,
                  getpagesize(),
                  PROT_READ | PROT_WRITE,
                  MAP_SHARED,
                  iofd,
                  io_base);

    if (io_mem == MAP_FAILED) {
        fprintf(stderr, "can't map mmio\n");
        return 2;
    }

    close(iofd);

    io_address = io_mem;
    asm volatile ("stvx %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(address));

    asm volatile ("stvx %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(io_address));

/*
    asm volatile ("stxvd2x %0, 0, %1\n\t"
                  :
                  : "v"(vrs), "r"(io_address));
*/

    asm volatile ("vxor 0, 0, 0\n\t");
    asm volatile ("lvx %0, 0, %1\n\t"
                  : "=&v"(vrt)
                  : "r"(address));

    printf("address: %p\n", address);
    printer(&vrt);

    asm volatile ("vxor 0, 0, 0\n\t");
    asm volatile ("lvx %0, 0, %1\n\t"
                  : "=&v"(vrt)
                  : "r"(io_address));

    printf("io_address: %p\n", io_address);
    printer(&vrt);

    if (munmap(io_mem, getpagesize())) {
        fprintf(stderr, ":-(\n");
        return 3;
    }

    return 0;
}
```

# Fork PTY - scratching
```C
#include <stdio.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

#include <pty.h>
#include <termios.h>
#include <fcntl.h>

#include <sys/select.h>
#include <sys/wait.h>

int main()
{

    int master;
    pid_t pid;

    pid = forkpty(&master, NULL, NULL, NULL);

    // impossible to fork
    if (pid < 0) {
        return 1;
    }

    // child
    else if (pid == 0) {

        char *args[] = { NULL };

        // run the BC calculator
        execvp("/usr/bin/bc", args);
    }

    // parent
    else {
        // remove the echo
        struct termios tios;
        tcgetattr(master, &tios);
        tios.c_lflag &= ~(ECHO | ECHONL);
        tcsetattr(master, TCSAFLUSH, &tios);

        for (;;) {

            // define estruturas para o select, que serve para verificar qual
            // se tornou "pronto pra uso"
            fd_set          read_fd;
            fd_set          write_fd;
            fd_set          except_fd;

            // inicializa as estruturas
            FD_ZERO(&read_fd);
            FD_ZERO(&write_fd);
            FD_ZERO(&except_fd);

            // atribui o descritor master, obtido pelo forkpty, ao read_fd
            FD_SET(master, &read_fd);
            // atribui o stdin ao read_fd
            FD_SET(STDIN_FILENO, &read_fd);

            // o descritor tem que ser unico para o programa, a documentacao
            // recomenda um calculo entre os descritores sendo usados + 1
            select(master+1, &read_fd, &write_fd, &except_fd, NULL);

            char input;
            char output;

            // read_fd esta atribuido com read_fd?
            if (FD_ISSET(master, &read_fd))
            {
                // leia o que bc esta mandando
                if (read(master, &output, 1) != -1)
                    // e escreva isso na saida padrao
                    write(STDOUT_FILENO, &output, 1);
                else
                    break;
            }

            // read_fd esta atribuido com a entrada padrao?
            if (FD_ISSET(STDIN_FILENO, &read_fd))
            {
                // leia a entrada padrao
                read(STDIN_FILENO, &input, 1);
                // e escreva no bc
                write(master, &input, 1);
            }
        }
    }
    return 0;
}
```

# Inline Assembly
**asm** keyword is a GNU extension, **ansi** and other **std** should use _**asm**_.

```C
asm asm-qualifiers (asm template
                    : output operands
                    : input operands
                    : clobbers)

asm asm-qualifiers (asm template
                    :
                    : input operands
                    : clobbers
                    : goto label)}}}
```

## Qualifiers
* `volatile`: disable compiler optimizations
* `inline`: take the smallest asm statement size possible
  * https://gcc.gnu.org/onlinedocs/gcc/Size-of-an-asm.html#Size-of-an-asm - Size of asm statement
* `goto`: inform the compiler that statement may perform a jump to one of the labels listed in _goto labels_.

## Constraints
https://gcc.gnu.org/onlinedocs/gcc/Simple-Constraints.html#Simple-Constraints
* `m`: memory operand, with any kind of address that the machine supports in general
* `o`: memory operand, but only if the address is _offsettable_
* `V`: memory operand that is not _offsettable_, fits `m` but not `o`
* `<`: memory operand with autodecrement addressing
* `>`: memory operand with autoincrement addressing
* `r`: register operand that is in a general register
* `i`: immediate integer operand
* `n`: immediate integer operand with a known numeric value is allowed
* `g`: any register, memory or immediate integer is allowed

## Modifiers
https://gcc.gnu.org/onlinedocs/gcc/Simple-Constraints.html#Simple-Constraints
* `=`: operand is written to by the instruction
* `+`: operand is both read and written by the instruction
* `&`: _earlyclobber_ operand, written before the instruction is finished using input operands, therefore, this operand may not lie in a register that is ready by the instruction as part of the memory address.
* `%`: declares the instruction to be cummutative for the operand and the following operand, it means the compiler may interchange the two operands if that is the cheapest way to make all operands fit the constraints - read-only operands.
* machine contraints: https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html#Machine-Constraints

## Clobbers
* Compiler knows that output registers will be written to, but input registers my be overwritten as a side effect. In order to inform the compiler about them, list in the clobber list.
* `cc`: indicates the assembler code modifies the flags register, `cc` serves to name this register
* `memory`: tells the compiler the assembly code performs memory reads/writes to items other than those listed in the input/output operands.
```C
void dscal (size_t n, double *x, double alpha)
{
    asm ("/* lots of asm here */"
         : "+m" (*(double (*)[n]) x), "+&r" (n), "+b" (x)
         : "d" (alpha), "b" (32), "b" (48), "b" (64),
           "b" (80), "b" (96), "b" (112)
         : "cr0",
           "vs32","vs33","vs34","vs35","vs36","vs37","vs38","vs39",
           "vs40","vs41","vs42","vs43","vs44","vs45","vs46","vs47");
}
```

### Goto
```C
asm goto (
   "btl %1, %0\n\t"
   "jc %l2"
   : /* No outputs. */
   : "r" (p1), "r" (p2) 
   : "cc" 
   : carry);
return 0;

carry:
return 1;
```

### Example (PowerPC)
https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html#Machine-Constraints

#### PowerPC constraints
* `r`: GPR, `r0` to `r31`
* `b`: GPR, `r1` to `r31`
* `f`: FPR, `f0` to `f31`
* `v`: Altivec (VR), `v0` to `v31`
* `wa`: VSX register (VSR), `vs0` to `vs63` (this is either a FPR or a VR)
  * `FPR` (`vs0` to `vs31`), VR (`vs32` to `vs63`)
* `c`: counter register
* `l`: link register
* `x`: cr0
* `y`: any condition register `cr0...cr7`
```C
asm volatile("lxvl %x0, %1, %2\n\t"
             : "=&wa"(vrt)
             : "r"(px), "r"(rb));

asm volatile("stxvl %x0, %1, %2\n\t"
             :
             : "wa"(vrs), "r"(&ret), "r"(rb));
```

* `%x0`: `%x` must be used when using `wa` _BUT NOT_ when using (VR) `v` operands
* `=&wa`: `&` is an earlyclobber see [Modifiers](#Modifiers), which requires an write operand, so `=` should not be relevant here.

### Code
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