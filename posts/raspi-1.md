---
title: "Raspi ARM64 / x86-64 아키텍쳐별 환경 함수 호출비교"
category: blog
date: 2026-12-12
summary: C언어로 함수호출 비교
cover: # 선택, 목록 카드 썸네일
draft: false # 선택, true면 사이트에 올라가지 않음
---

## 환경

| | ARM64 | x86-64 |
|---|---|---|
| 기기 | Raspberry Pi 3 Model B+ | 데스크톱 PC (WSL) |
| OS | Raspberry Pi OS Lite 64-bit (Debian 13) | Ubuntu (WSL) |

## 테스트 코드
```c
#include <stdio.h>//call.c

int add(int a, int b) 
{
    return a + b;
}

int main(void)
{
    int r = add(3, 4);
    printf("%d\n", r);
    return 0;
}
```
예시는 위와 같이 간단하게 적고 컴파일하였다.

```
gcc -O0 -g -o call call.c 
```
Raspi에서 컴파일을 할때는 add호출을 유지하기위해 `-O0`으로 최적화를 끕니다.

## 간단한 개념정리

### 기계어/어셈블리어

컴파일러로 만든 `call`이라는 파일은 C언어로 만든 `call.c`라는 파일을
컴퓨터가 읽을수있게 기계어로 변환한것입니다.

기계어 한덩이를 `mov`,`add`같은걸로 표기할수있는법이 있는데
이를 어셈블리어라고 합니다

#### [ex]
- `x30` 링크 레지스터 : 함수 리턴주소를 담는칸
- `x29` 프레임포인터 : 현재 함수가 쓰는 스택 구역 기준점
- `sp` 스택 포인터 : 스택의 가장 상단의 있는 위치를 가리킴

### 스택

메모리안에서 함수들이 임시로 쓰는 작업공간, 함수가 시작되면 사용칸만큼 빌려주고 반납.<br>
스택값은 주소가 작아지는 방향으로 자란다!

자리를 빌린다 -> `sp`값 ++ / 돌려준다 -> `sp`값 --

### 레지스터

CPU안에있는 작고 빠른 저장공간, 칸 하나당 `64bit`를 차지.
ARM 64는 `31개`의 칸을 가지며 `x0 ~ X30`이라고 불린다.



# ARM64

> gdb ./call

디버거로 진입하여 함수들을 어셈블리어로 확인해봅니다.

## main 함수 확인

>disassemble main

기계어를 어셈블리어 헝태로 main 함수를 확인하여봅니다

![disassemble)](../images/raspi/main_1.png)

`주소` `main시작점에서의 거리(byte)` `명령의이름` `명령에 넘기는값`
으로 해석합니다

ARM64에서는 명령이 4바이트 길이여서 거리가 4단위인 모습이 보입니다

### 해석

```
<+0>:  stp  x29, x30, [sp, #-32]!
```
`sp`를 32만큼 내려서 자리를 빌리고 `x29` `x30`을 저장.

```
<+8>:  mov  w1, #0x4
<+12>: mov  w0, #0x3
```
add (3,4)의 3을 `w0`에 4를 `w1`에 저장,
ARM64에서 첫번째 인자는 `x0`, 두번째에 `x1`을 넣습니다.

때문에 add는 `w0`, `w1`만 보이면 인자를 찾을 수 있습니다

```
<+16>: bl   0x7a8 <add>
<+20>: str  w0, [sp, #28]
```
`bl`의 역할
- 바로 다음줄 주소 `<+20>`을 `x30`에 적기
- add로 바로 점프

add 종료시 `x30`을 보고 `<+20>`으로 돌아옵니다. <br>
그 줄의 `str w0, [sp, #28]`은 `add`가 `w0`에 담아 돌려준 `7`을 r자리에 저장함.

```
<+44>: ldp  x29, x30, [sp], #32
<+48>: ret
```
스택에 맡겨둔 `x29` `x30`을 다시 꺼내고 `sp`를 32 올려 빌린자리를 되돌려줌. <br>
`ret`이 `x30`에 든 주소로 점프하며 main 함수 종료.

## add함수 확인

>disassemble add

![disassemble)](../images/raspi/add_1.png)

동일한 방법으로 어셈블리어를 확인하였습니다<br>
`주소` `main시작점에서의 거리(byte)` `명령의이름` `명령에 넘기는값`

```
<+0>:  sub  sp, sp, #0x10
```
sp에서 16을 빼서 스택에 16바이트를 빌리는 과정
main프레임안에 add프레임이 생기는 지점


```
<+20>: add  w0, w1, w0
```
실제 연산부분, `3+4=7`을 `w0`에 저장.
main 함수는 돌아와서 `w0`값만 보면 바로 알수있다

```
<+28>: ret
```
`x30`에 든 주소로 `main`의 `bl add` 바로 다음줄로 돌아가는 줄.<br>
main처럼 스택에서 꺼내는 과정없이 레지스터값을 그대로 사용!


## ARM64 메모리값 확인

메모리값을 확인하기 위해 add에 중단점을 걸고 실행해서 레지스터,스택,코드를 확인해봅니다

```
break add
run
```

---

`결과값 정리`

![리턴값정리)](../images/raspi/리턴값전체정.png)



![리턴값2)](../images/raspi/리턴값.png)

_**위에값 화면 읽는법**_

`레지스터 이름` `16진수값` `사람기 보기 쉬운값` <br>
`읽은칸의 주소` `그칸에 들어있던 값` <br>


- `info registers x0 x1 x30` : 레지스터값을 확인(x0,x1,x30)
3과 4 그리고 `x30`에서는 `0x55555507dc`가 들어가있는데 끝자리가 7dc인데 이는 `main`에서 `bl add` 다음줄의 주소, 즉 `add`가 끝나면 복귀주소임을 확인가능

- `x/gx $x29+8` : `x29`기준 8바이트 읽는 명령어. `main`은 시작할때 `x29`위치에 예전 `x29`를, 그 8바이트 위에 자신 복귀주소(x30)을 저장해뒀기 때문에 `x29`에서 8만큼 위를 읽으면 `main`의 복귀주소가 보임!
여기서는 `0x7ff7e1225c`주소가 보이는데 이게 `main`의 복귀주소이고 스택에 저장되있는걸 확인가능!

- `x/2wx $sp+8` : 스택을 4바이트씩 2칸 읽는 명령어.
해당 글에서 4와 3이 확인가능한데 `add`가 인자 `b`와 `a`를 스택에 저장한 부분이다

## 정리

![리턴값그림)](../images/raspi/디버거.png)



# x86-64(WSL)

해당 환경은 Windows에서  WSL(Ubuntu)환경에서 재현하였다.

## 환경 

![wls환경)](../images/raspi/wls환경.png)

```
gdb -q ./call //gdb로 열고 어셈블리어로 읽기

set disassembly-flavor intel //어셈블리어 intel 표기법으로 변환
```

## main 함수확인

```
disassemble main
```
_main함수는 run으로 메모리에 올린뒤에 찍혀서 실제 메모리 주소가 보입니다._



![wls환경)](../images/raspi/wlsmain.png)

intel 표기는 `결과 들어갈곳` `가져올값` 으로 해석합니다.

[ex]

- `rsp` : 스택이 어디까지 쌓였는가
- `rbp` : 지금 함수가 쓰는 스택 공간의 기준점
- `edi` , `esi` : 첫번쨰, 두번째 인자를 담는 칸 (x86-64의 호출 규약)
- `eax` : 반환값을 담는 칸

```
<+4>: push rbp
<+5>: mov  rbp, rsp
<+8>: sub  rsp, 0x10
```


```
<+12>: mov esi, 0x4
<+17>: mov edi, 0x3
```

```
<+22>: call 0x555555555149 <add>
<+27>: mov  DWORD PTR [rbp-0x4], eax
```

```
<+55>: mov eax, 0x0
<+60>: leave
<+61>: ret
```



## add 함수 확인

```
disassemble add
```
add는 실행전에 찍어서 파일 위치만 나왔습니다

![wls환경)](../images/raspi/wlsadd.png)


```
<+4>: push rbp / <+5>: mov rbp, rsp
```

```
<+20>: add eax, edx
```

```
<+22>: pop rbp
<+23>: ret
```



## x86-64 메모리값 확인

```
break add
run
```

![wls환경)](../images/raspi/wlsbreak.png)


```
info registers rdi rsi
p/x $rbp
x/2gx $rbp
x/gx $rbp+8
x/2wx $rbp-8
```

![wls환경)](../images/raspi/wlsmemory.png)














