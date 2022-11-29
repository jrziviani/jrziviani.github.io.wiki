# iomap_good.c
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

# iomap.c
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