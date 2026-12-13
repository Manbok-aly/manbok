---
title: "Raspi ARM64 / x86-64 환경 함수 호출비교"
category: blog
date: 2026-12-12
summary: C언어 함수호출 비교
cover: ../images/ # 선택, 목록 카드 썸네일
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

CPU안에있는 작고 빠른 저장공간, 칸 하나당 64bit를 차지.
ARM 64는 31개의 칸을 가지며 `x0 ~ X30`이라고 불린다.

## GDB로 기계어 읽기

> gdb ./call

디버거로 진입하여 함수들을 어셈블리어로 확인해봅니다.

### main 함수 확인

>disassemble main





