An example of compiling hello world example

main.c
```
#include <stdio.h>
int main(void)
{
  printf("hello world\n");
  return 0;
} 
```

Makefile
```
CC=armv6j-hardfloat-linux-gnueabi-gcc
OUTPUT = hello
all: hello
hello: main.o
    $(CC) -o $@ $<
clean:
    rm -rf ${OUTPUT} *.o
```

mount folder to /app and execute make
```
$ docker run -v ~/hello:/app --rm samuelololol/docker-gentoo-xdistccd-rpi make -C /app
```
