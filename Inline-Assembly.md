# Introduction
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

# Qualifiers
* `volatile`: disable compiler optimizations
* `inline`: take the smallest asm statement size possible
  * https://gcc.gnu.org/onlinedocs/gcc/Size-of-an-asm.html#Size-of-an-asm - Size of asm statement
* `goto`: inform the compiler that statement may perform a jump to one of the labels listed in _goto labels_.

# Constraints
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

# Modifiers
https://gcc.gnu.org/onlinedocs/gcc/Simple-Constraints.html#Simple-Constraints
* `=`: operand is written to by the instruction
* `+`: operand is both read and written by the instruction
* `&`: _earlyclobber_ operand, written before the instruction is finished using input operands, therefore, this operand may not lie in a register that is ready by the instruction as part of the memory address.
* `%`: declares the instruction to be cummutative for the operand and the following operand, it means the compiler may interchange the two operands if that is the cheapest way to make all operands fit the constraints - read-only operands.
* machine contraints: https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html#Machine-Constraints

# Clobbers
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

## Goto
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

## Example (PowerPC)
https://gcc.gnu.org/onlinedocs/gcc/Machine-Constraints.html#Machine-Constraints

### PowerPC constraints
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

## Code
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
