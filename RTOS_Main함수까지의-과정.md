# Purpose

1. 어셈블리어(Assembly), 링커스크립트(Linker Script)가 RTOS 프로젝트에서 하는 역할 파악
2. Register, Exception, ELF의 의미 파악   
3. Makefile의 역할 파악   
   
# Step 1. 리셋 벡터
### 리셋 벡터란?

- arm 아키텍쳐 보드 전원 인가 후 처음 읽어들이는 부분(vector)
- 보통 메모리의 맨 처음 주소 (ex: 0x00000000)
- "맨 처음 주소를 읽어들인다" == "리셋벡터에 있는 명령을 실행"   

```assembly
.text
	.code 32
	.global vector_start
	.global vector_end

	vector_start:
		MOV R0, R1 

	vector_end:
		.space 1024, 1
.end
```
> **/boot/Entry.S**   
.text : .end가 나올 때까지 모든 코드가 text 섹션, 보통 code가 들어감  
.code A: 명령어 크기 A비트(ex: code 32 -> 명령어 크기 32비트)   
.global: 외부 파일에서 읽을 수 있게 해줌(c의 extern 역할) -> vector_start, vector_end 외부파일에서 읽을 수 있음   
MOV A, B: B값을 A값에 넣음. (A=B;)   
.space A, B: 현 위치부터 A바이트를 B값으로 채움(ex: space 1024, 1 -> 1024바이트를 1로 채움)


**위 code에서 .space 1024, 0을 .space 1024, 1로 바꾸어 실행을 때 실제 메모리에서는?**
```assembly
메모리 주소
0000 0000      MOV R0, R1에 해당하는 기계어 (코드 한줄마다 32비트<4바이트> 차지함)
0000 0004      00000000
...
0000 0400      00000000
```
-> 0000 0004 (=0x00000004<16진수>) 부터 0000 04000(=0x00000400) 까지 0으로 채워져 있어야 함


# Step 2. 링커스크립트
### Qemu란? 
- Guest운영체제가 가상화를 통해 하드웨어 자원에 대한 접근을 할 수 있게 도와주는 프로그램
### ELF 파일이란?
- 전원인가 후 자동으로 실행되는 파일 형식(Executable and Linkable Format)
- 오브젝트 파일들을 하나로 묶은 최종 바이너리 파일
- elf는 header와 section으로 나뉘어 있음
- header: 매직넘버, abi의 버전 및 종류, elf 포맷 버전, 심벌 테이블 오프셋 등.. 정보들
- section: 각 메모리 위치 정보 포함, 여러 정보들을 저장(ex: .bss: 초기화되지 않은 전역변수 정보)

### 링커스크립트란?
- elf형식의 파일들을 하나로 합칠 때 링커가 동작할 방법을 알려주는 파일
- 확장자: .ld

```c
ENTRY(vector_start)
SECTIONS
{
	. = 0x0;

	.text :
	{
		*(vector_start)
		*(.text .rodata)
	}

	.data :
	{
		*(.data)
	}
	.bss :
	{
		*(.bss)
	}
}
```
> ENTRY(A): 시작 위치의 심벌을 지정.(ex: ENTRY(vector_start) -> vector_start를 시작위치로)   
> SECTIONS{}: 해당 블록이 섹션 배치 설정 정보를 가지고 있음.
> .-0x0: 첫 번째 섹션이 메모리 주소 0x00000000에 위치   
> *(vector_start):.text 섹션의 맨 처음에 저장되므로 0x00000000에 위치


# Step 4. Compile & Link

```bash
$ arm-none-eabi-as -march=armv7-a -mcpu=cortex-a8 -o Entry.o ./Entry.S
$ arm-none-eabi-objcopy -O binary Entry.o Entry.bin
$ hexdump Entry.bin
```
> Entry.S 파일을 컴파일

```bash
$ arm-none-eabi-ld -n -T ./ios.ld -nostdlib -o ios.axf boot/Entry.o
$ arm-none-eabi-objdump -D ios.axf
```
> Entry.o(컴파일한 파일)을 링커로 실행파일 생성


# Step 5. Makefile 
### Makefile이란?
![makefile](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F9d76c0ba-d660-4bd2-837d-36a41184f26a%2FUntitled.png?table=block&id=ddc49eb8-0994-4711-a26f-adac5c3ec2d0&width=1640&userId=972842fb-bd14-40a2-b1b1-ca8537a54909&cache=v2)
- 컴파일과 링킹 과정 등 빌드과정의 자동화를 도와주는 파일
- ex) arm-none-eabi-as로 컴파일하고 arm-none-eabi-ld로 링킹하는 과정을 makefile을 통해서 빌드 자동화

```makefile
ARCH = armv7-a
MCPU = cortex-a8

CC = arm-none-eabi-gcc
AS = arm-none-eabi-as
LD = arm-none-eabi-ld
OC = arm-none-eabi-objcopy

LINKER_SCRIPT = ./ios.ld

ASM_SRCS = $(wildcard boot/*.S)
ASM_OBJS = $(patsubst boot/%.S, build/%.o, $(ASM_SRCS))

ios = build/ios.axf
ios_bin = build/ios.bin

.PHONY: all clean run debug gdb kill

all: $(ios)

clean:
	@rm -rf build

run: $(ios)
	qemu-system-arm -M realview-pb-a8 -kernel $(ios)

debug: $(ios)
	qemu-system-arm -M realview-pb-a8 -kernel $(ios) -S -gdb tcp::1234,ipv4

gdb:
	gdb-multiarch

kill:
	kill -9 `ps aux | grep 'qemu' | awk 'NR==1{print $$2}'`

$(ios) : $(ASM_OBJS) $(LINKER_SCRIPT)
	$(LD) -n -T $(LINKER_SCRIPT) -o $(ios) $(ASM_OBJS)
	$(OC) -O binary $(ios) $(ios_bin)

build/%.o: boot/%.S
	mkdir -p $(shell dirname $@)
	$(AS) -march=$(ARCH) -mcpu=$(MCPU) -g -o $@ $<
```
> **/Makefile**

다음 명령어로 빌드와 실행을 간단하게 할 수 있음
```bash
# 빌드
make all
# QEMU 실행
make run
# QEMU 디버깅 실행
make debug
# 빌드 파일 삭제
make clean
# QEMU 강제 종료
make kill
```
# Step 4. 메모리 구조  
# Step 5. Exception Table
# Step 6. Main