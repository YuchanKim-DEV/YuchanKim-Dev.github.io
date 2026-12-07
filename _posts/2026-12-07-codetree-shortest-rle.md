---
title: "[코드트리] 최단 Run Length 인코딩 - 마지막 묶음은 반복문이 끝난 뒤에 따로 붙인다"
date: 2026-12-07 16:30:00 +0900
categories: [알고리즘 연습, 문자열]
tags: [java, codetree, string, brute-force, run-length-encoding, rotation]
---

- 문제 링크: 코드트리 최단 Run Length 인코딩
- 파일 경로: `src/main/java/coding_test/문자열/CT_최단RunLength인코딩.java`
- 난이도: Medium, 70XP (정답률 51%, 평균 62분)
- 제한: 1 ≤ |A| ≤ 10, Time Limit 1000ms, Memory Limit 64MiB

## 문제 설명

문자열 A를 오른쪽으로 k번 순환 shift(마지막 k개 문자를 앞에 붙임)한 뒤 Run-Length Encoding(연속된 문자와 개수로 압축)을 적용한다. k를 자유롭게 골라서 RLE 결과의 **최소 길이**를 구한다.

```
aaabbbbcaa → 6    (오른쪽으로 2번 shift하면 aaaaabbbbc → a5b4c1, 길이 6)
aaaaaaaaaa → 3    (a10, 개수가 두 자리여도 숫자 전체가 길이에 들어간다)
```

## 시행착오

접근은 처음부터 맞았다. |A|가 10 이하라서 shift를 전부 만들어 보고 RLE 길이의 최솟값을 구하는 완전탐색이다. 제출한 코드는 한 곳이 빠져 있었다.

1. **마지막 묶음을 `temp`에 붙이지 않았다.** `temp += c + "" + count`를 문자가 **바뀌는 순간**에만 실행했다. 마지막 문자 묶음은 그 뒤에 바뀔 일이 없어서 한 번도 붙지 않는다. 예제 2(`aaaaaaaaaa`)는 문자가 한 번도 안 바뀌어서 `temp`가 빈 문자열이고, 길이 0이 나왔다(정답 3). 안쪽 반복문이 끝난 뒤, `min`을 갱신하기 직전에 `temp += c + "" + count;` 한 줄을 추가해 통과했다.

맞게 쓴 부분도 짚어 둔다.

- **shift를 `substring` 두 개로 만들었다.** `A.substring(len - i) + A.substring(0, len - i)`가 오른쪽으로 `i`번 shift이다.
- **`i`를 `1`부터 `N`까지 돌았다.** `i = N`은 `k = 0`(원본)과 같아서 모든 shift가 빠짐없이 들어간다.
- **길이를 `temp.length()`로 쟀다.** 개수가 10이어서 두 자리(`a10`)가 되는 경우도 자연스럽게 처리된다.

## 최종 코드

```java
int min = Integer.MAX_VALUE;
for (int i = 1; i <= A.length(); i++) {
    String str = A.substring(A.length() - i) + A.substring(0, A.length() - i);
    char c = str.charAt(0);
    int count = 1;
    String temp = "";
    for (int j = 1; j < str.length(); j++) {
        if (c == str.charAt(j)) {
            count++;
        } else {
            temp += c + "" + count;      // 문자가 바뀔 때 직전 묶음을 붙인다
            count = 1;
            c = str.charAt(j);
        }
    }
    temp += c + "" + count;              // 마지막 묶음은 반복문 밖에서 따로
    min = Math.min(min, temp.length());
}
System.out.print(min);
```

## 추적표: `aaaaabbbbc` (aaabbbbcaa를 오른쪽으로 2번 shift한 문자열)

| j | str[j] | c와 비교 | count | temp |
|---|---|---|---|---|
| (시작) | a | | 1 (c = a) | "" |
| 1~4 | a | 같음 | 2, 3, 4, 5 | "" |
| 5 | b | 다름 | 1 (c = b) | "a5" |
| 6~8 | b | 같음 | 2, 3, 4 | "a5" |
| 9 | c | 다름 | 1 (c = c) | "a5b4" |
| (끝) | | 반복문 종료 | | `temp += "c1"` → "a5b4c1" (길이 6) |

반복문이 끝난 시점에는 `temp`가 `"a5b4"`이고 `c1`이 아직 안 붙어 있다. 그 한 줄이 빠진 것이 이번 오답이다.

## 오늘 배운 내용

- **"값이 바뀔 때 기록하는" 반복문은 마지막 묶음이 빠진다.** 바뀌는 순간이 오지 않으니 반복문이 끝난 뒤에 한 번 더 기록해야 한다. 행복한 수열의 개수(연속 구간), RLE, 연속 구간 세기 문제에서 같은 모양이 나온다.
- **오른쪽으로 `i`번 순환 shift는 `substring(len - i) + substring(0, len - i)`다.**
- 개수가 두 자리가 될 수 있는 문제는 **개수를 문자열로 붙이고 `length()`를 재는 방식**이 자릿수 걱정을 덜어 준다.
- 시간 복잡도는 shift N개 × 길이 N = O(N²)로, N ≤ 10이면 약 100번이다. 문자열 `+=`로 만들어도 충분하다.

## 오답노트

- 마지막 묶음을 반복문 밖에서 붙이지 않음 → 예제 2에서 0.
- 예제를 따라가 보면 바로 잡히는 실수였다. 제출 전에 **"모든 문자가 같을 때"** 를 한 번 따라가 보는 습관을 들이자. 반복문 안의 `else` 분기가 한 번도 안 도는 입력이다.

## AI라면 어떻게 풀었을까

문자열을 실제로 이어 붙이지 않고, 묶음이 끝날 때마다 길이만 더한다. 순환은 `a + a`를 만들어 두고 시작 위치만 바꾼다.

```java
String doubled = a + a;
for (int start = 0; start < n; start++) {            // 시작 글자 = shift 하나
    int len = 0, run = 1;
    for (int j = 1; j < n; j++) {
        if (doubled.charAt(start + j) == doubled.charAt(start + j - 1)) {
            run++;
        } else {
            len += 1 + String.valueOf(run).length(); // 문자 1개 + 개수의 자릿수
            run = 1;
        }
    }
    len += 1 + String.valueOf(run).length();         // 마지막 묶음
    min = Math.min(min, len);
}
```

`a + a`의 어느 위치에서든 길이 N을 잘라 내면 순환 shift 하나가 된다. 핵심은 같다. 모든 shift를 해 보고, 마지막 묶음을 반복문이 끝난 뒤에 따로 처리하는 것이다.
