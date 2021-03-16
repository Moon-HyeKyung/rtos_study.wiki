# Purpose

1. Makefile의 역할 파악
2. 어셈블리어(Assembly), 링커스크립트(Linker Script)가 RTOS 프로젝트에서 하는 역할 파악
3. Register, Exception, ELF의 의미 파악   
   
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
.text : .end가 나올 때까지 모든 코드가 text 섹션


# Step 2. 링커스크립트
# Step 3. MakeFile 
# Step 4. 메모리 구조  
# Step 5. Exception Table
# Step 6. Main