---
title: 블로그를 시작합니다
date: 2026-12-14 16:00:00 +0900
categories: [Blog, Notice]
tags: [blog, jekyll]
math: true
---

GitHub Pages와 Jekyll Chirpy 테마로 블로그를 열었습니다.
앞으로 공부한 내용과 논문 리뷰를 이곳에 정리할 예정입니다.

## 수식 테스트

글 머리(front matter)에 `math: true`를 넣으면 LaTeX 수식을 쓸 수 있습니다.

인라인 수식: $$ c = m^e \bmod n $$

블록 수식:

$$
\mathcal{L}(\theta) = -\sum_{i=1}^{N} y_i \log \hat{y}_i
$$

## 코드 블록 테스트

```c
#include <stdio.h>

int main(void) {
    printf("Hello, blog!\n");
    return 0;
}
```
