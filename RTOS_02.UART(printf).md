# Purpose
1. 데이터 시트를 보고 필요한 정보 search
2. UART 의미 및 역할 파악
3. 입출력 함수 제어
<br/>
<br/>

# Step 1. 데이터시트
### 데이터시트란?

- 컴퓨터, 컴퓨터 구성 요소 또는 소프트웨어 프로그램과 같은 제품에 대한 세부 정보를 제공하는 문서
- 제조사에서 만든 부품 manual(Hardware에 관한 정보)같은 개념
- ex) RealViewPB 보드는 PL011이라는 UART하드웨어
![UART_DataSheet](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fbec864e3-fd9d-4555-a6ed-51b596bcbf0f%2FUntitled.png?table=block&id=1e0595d7-faac-40d8-80eb-5a9f2ab5dce8&width=2400&userId=972842fb-bd14-40a2-b1b1-ca8537a54909&cache=v2)
> PL011의 레퍼런스를 보면 문자 입출력을 위한 레지스터들의 제어 방법이 나와 있음   
<br/>

![Control Register, UARTCR](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F102d1170-54e1-4b75-bff3-78871a250caf%2FUntitled.png?table=block&id=b2d78480-befa-48ff-b966-e36a1d18562a&width=2920&userId=972842fb-bd14-40a2-b1b1-ca8537a54909&cache=v2)
> 위 내용을 c언어 구조체로 추상화 -> PL011의 하드웨어 레지스터 구성   
> **/hal/rvpb/Uart.h**:  [https://gist.github.com/SKrns/8d191f03719b644d91d51bea0394f418](https://gist.github.com/SKrns/8d191f03719b644d91d51bea0394f418)
<br/>

> **/hal/rvpb/Regs.c**
```c
#include "stdint.h"
#include "Uart.h"

volatile PL011_t* Uart = (PL011_t*)UART_BASE_ADDRESS0;
```
> Uart: UART 하드웨어를 제어할 수 있는 변수 선언
<br/>
<br/>

# Step2. UART 공용 인터페이스 구현
# Step3. Hello World

# Step4. UART로 입력


# Step5. printf 함수 구현


