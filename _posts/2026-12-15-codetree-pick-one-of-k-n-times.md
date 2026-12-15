---
title: "[코드트리] K개 중에 1개를 N번 뽑기 - 백트래킹의 기본 틀: 고르고, 들어가고, 되돌린다"
date: 2026-12-15 11:35:00 +0900
categories: [알고리즘 연습, 백트래킹]
tags: [java, codetree, backtracking, recursion, permutation-with-repetition]
---

- 문제 링크: 코드트리 K개 중에 1개를 N번 뽑기
- 파일 경로: `src/main/java/coding_test/백트래킹/CT_K개중1개를N번뽑기.java`
- 난이도: Easy, 40XP (정답률 80%, 평균 20분)
- 제한: 1 ≤ K ≤ 4, 1 ≤ N ≤ 8, Time Limit 8000ms, Memory Limit 128MiB

## 문제 설명

1 이상 K 이하의 정수를 하나 고르는 일을 N번 반복해서 나올 수 있는 **모든 수열**을 사전순으로 출력한다. K=3, N=2이면 `1 1 / 1 2 / 1 3 / 2 1 / ... / 3 3`의 9개다.

```
K=2, N=2
첫째 칸 1 → 둘째 칸 1 → [1 1] 기록
          → 둘째 칸 2 → [1 2] 기록
첫째 칸 2 → 둘째 칸 1 → [2 1] 기록
          → 둘째 칸 2 → [2 2] 기록
```

## 시행착오

재귀·백트래킹을 이 사이클에서 처음 하는 문제였다. "어떻게 접근해야 할지 모르겠어"라고 해서 **수도코드를 바로 받았다**(멈추는 조건, 고르기, 재귀 호출, 되돌리기). 그걸 자바로 옮겼다. 고친 곳은 세 가지다.

1. **`main`에서 `choose`를 호출하지 않았다.** 시작은 `choose(1)`이다(멈추는 기준이 `n + 1`이라서 1부터 센다).
2. **수열마다 줄이 구분되지 않았다.** 처음에는 `result`에 숫자를 한 줄로 이어 넣어서 수열의 끝을 알 수 없었다. 맨 끝에서 바로 한 줄씩 출력하는 쪽으로 정했다.
3. **맨 끝에서 `chosen = new ArrayList<>();`로 비웠다.** 돌아가자마자 `chosen.remove(chosen.size() - 1)`이 실행되는데 리스트가 비어 있어 `remove(-1)`로 에러가 났다. 되돌리기는 for문 안의 `remove` 한 줄이 이미 다 해 준다. 그 줄을 지웠다.

## 최종 코드

```java
public static void choose(int currNum) {
    if (currNum == n + 1) {                         // n개를 다 골랐다 -> 출력하고 돌아간다
        for (int i = 0; i < chosen.size(); i++)
            System.out.print(chosen.get(i) + " ");
        System.out.println();
        return;
    }

    for (int i = 1; i <= k; i++) {                  // 1부터 k까지 순서대로 -> 사전순
        chosen.add(i);                              // 고른다
        choose(currNum + 1);                        // 다음 칸을 정하러 간다
        chosen.remove(chosen.size() - 1);           // 되돌린다 (백트래킹)
    }
}
// main: choose(1);
```

## 추적표: K = 2, N = 2

| 호출 | `chosen` | 하는 일 |
|---|---|---|
| choose(1) | `[]` | i=1 고름 |
| choose(2) | `[1]` | i=1 고름 |
| choose(3) | `[1,1]` | 3 = n+1 → 출력 `1 1`, return |
| choose(2) | `[1]` (remove 후) | i=2 고름 |
| choose(3) | `[1,2]` | 출력 `1 2`, return |
| choose(1) | `[]` (remove 후) | i=2 고름 |
| ... | `[2]` → `[2,1]`, `[2,2]` | 출력 `2 1`, `2 2` |

## 오늘 배운 내용

- **백트래킹의 기본 틀은 세 줄이다: 고른다(`add`) → 다음으로 간다(재귀) → 되돌린다(`remove`).** 되돌리기가 있어야 같은 자리에서 다음 숫자를 고를 수 있다.
- **멈추는 조건에서 기록하고 `return`한다.** 여기서 `chosen`을 따로 비우면 되돌리기와 충돌해서 에러가 난다. 되돌리기는 for문 안에서만 한다.
- **칸마다 1부터 K까지를 순서대로 시도하면 사전순이 저절로 나온다.**
- **for문 N개를 쓸 수 없을 때 재귀가 for문 하나를 함수 호출로 바꿔 준다.** N=2는 for 2개, N=8이면 for 8개가 필요한데 재귀는 같은 코드로 된다.
- 시간 복잡도: 수열 K^N개 × 길이 N = 65536 × 8 = 약 52만 번이다.

## 오답노트

- `main`에서 `choose(1)`을 빼먹음 → 시작 호출.
- `result`를 숫자 하나의 리스트로 만들어 수열 경계가 사라짐 → 끝에서 바로 한 줄 출력, 또는 수열 하나를 문자열로.
- 끝에서 `chosen = new ArrayList<>()` → 되돌리기와 충돌. 비우지 말고 for문 안의 `remove`에 맡기기.

## AI라면 어떻게 풀었을까

`chosen`을 리스트에 넣고 빼는 대신, 칸 번호로 배열에 쓴다.

```java
int[] chosen = new int[n];
void choose(int idx) {                  // idx = 지금 정할 칸 (0부터)
    if (idx == n) { print(chosen); return; }
    for (int v = 1; v <= k; v++) {
        chosen[idx] = v;                // 이 칸에 v를 쓴다
        choose(idx + 1);                // 다음 칸
    }                                   // 되돌리기가 필요 없다: 다음 for에서 같은 칸을 덮어쓴다
}
```

`remove` 줄이 필요 없고, `chosen`이 항상 길이 n이라 출력도 단순하다. 유찬 님 방식(add/remove)은 "고른 것을 쌓았다 빼는" 모양이라 이후 조합·순열처럼 "몇 개를 골랐는지"가 중요한 문제에서 더 일반적으로 쓰인다. 출력이 많을 때는 `StringBuilder`에 모아 한 번에 출력하면 빠르다.
