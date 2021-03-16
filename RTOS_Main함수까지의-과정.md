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

> 1번째 줄의 ENTRY는 시작 위치의 심벌을 지정합니다. 즉, vector_start 파일의 맨 앞으로 위치합니다.
> 2번째 줄의 SECTIONS은 블록이 섹션 배치 설정 정보를 가지고 있는 것이라고 알려주는 것입니다.
> 4번째 줄의 .-0x0은 첫 번째 섹션이 메모리 주소 0x00000000에 위치한다는 것을 알려줍니다.
> 8번째 줄의  *(vector_start)은 가장 먼저 위치한 .text 섹션의 맨 처음에 저장되므로 0x00000000에 위치하게 됩니다.


# Step 3. MakeFile 
# Step 4. 메모리 구조  
# Step 5. Exception Table
# Step 6. Main