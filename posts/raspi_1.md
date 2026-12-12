---
title: "Raspi ARM64 환경 함수 호출비교"
category: blog
date: 2026-12-12
summary: C언어 함수호출 비교
cover: ../images/raspi.png # 선택, 목록 카드 썸네일
draft: false # 선택, true면 사이트에 올라가지 않음
---

## 환경

### 사양 

| | ARM64 | x86-64 |
|---|---|---|
| 기기 | Raspberry Pi 3 Model B+ | 데스크톱 PC (WSL) |
| OS | Raspberry Pi OS Lite 64-bit (Debian 13) | Ubuntu (WSL) |

## 테스트 코드
```c
#include <stdio.h>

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
위와 같이 간단하게 적어보았다. <br>
인자를 받는 함수를 만든다음 출력하는데


