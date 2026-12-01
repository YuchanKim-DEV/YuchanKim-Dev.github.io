---
title: "[코드트리] N개 중에 M개 뽑기 - 고름/안 고름 재귀, return과 순서가 핵심"
date: 2026-12-01 10:30:00 +0900
categories: [알고리즘 연습, 재귀]
tags: [java, codetree, recursion, backtracking, combination]
---

- 문제 링크: 코드트리 N개 중에 M개 뽑기
- 파일 경로: `src/main/java/coding_test/재귀/CT_N개중M개뽑기.java`
- 난이도: Easy, 40XP (정답률 86%, 평균 20분)
- 제한: 1 ≤ M ≤ N ≤ 10, Time Limit 1000ms, Memory Limit 64MiB

## 문제 설명

1 이상 N 이하의 정수 중 M개를 골라 만들 수 있는 **모든 조합**을 사전순으로, 한 줄에 하나씩 출력한다. 한 조합 안에서는 오름차순이다.

```
4 3
→ 1 2 3
  1 2 4
  1 3 4
  2 3 4
```

## 시행착오

접근은 "수 1부터 N까지 **고를까, 말까**를 정하고, 끝까지 정했을 때 고른 개수가 M이면 출력"하는 재귀였다. 고른 수는 `answer` 리스트에 `1`(고름) / `0`(안 고름)으로 기록한다. 이 구조는 맞았고, 틀린 곳은 여섯 군데였다.

1. **출력 방법.** `answer`의 값은 수가 아니라 "그 수를 골랐나"이다. `answer[i]`가 `1`이면 수 `i + 1`을 출력한다. (칸은 0부터, 수는 1부터)
2. **시작을 `choose(0, 0)`으로 했다.** 수 0까지 고를지 말지를 정하게 돼서 `answer`가 한 칸 길어지고 개수가 어긋난다. `choose(1, 0)`으로 시작한다. (끝 조건이 `currNum == n + 1`이니까 시작은 1)
3. **`return`이 `if (cnt == m)` 안에 있었다.** 그러면 `currNum == n + 1`인데 `cnt != m`일 때 `return`을 못 만나고 `n + 2`, `n + 3`, ...으로 끝없이 재귀해서 **메모리 초과**가 났다. `return`은 `currNum == n + 1` 블록 안, `cnt` 검사 `if` 바깥에 둔다.
4. **"고름"을 "안 고름"보다 먼저 실행해야 사전순이다.** "안 고름"을 먼저 하면 `2 3`, `1 3`, `1 2` 순서로 나온다.
5. **순서를 바꿀 때 `cnt + 1`이 따라오지 않았다.** `1`을 넣는 쪽에서 `cnt`가 올라가야 하는데, 값(`1`/`0`)만 바꾸고 `cnt`는 그대로 둬서 반대로 셌다.
6. **`System.out.println()`이 `for`문 안**에 있어서 칸마다 줄이 바뀌었다. 한 조합 출력이 끝난 뒤(`for` 바깥)에 한 번만 호출한다.

## 최종 코드

```java
static void choose(int currNum, int cnt, int n, int m, ArrayList<Integer> answer) {
    if (currNum == n + 1) {
        if (cnt == m) printAnswer(answer);
        return;                                   // cnt와 상관없이 여기서 끝
    }
    answer.add(1);                                // 고름을 먼저
    choose(currNum + 1, cnt + 1, n, m, answer);
    answer.remove(answer.size() - 1);

    answer.add(0);                                // 안 고름
    choose(currNum + 1, cnt, n, m, answer);
    answer.remove(answer.size() - 1);
}

static void printAnswer(ArrayList<Integer> answer) {
    for (int i = 0; i < answer.size(); i++)
        if (answer.get(i) == 1) System.out.print((i + 1) + " ");
    System.out.println();                         // 한 조합이 끝난 뒤
}
// 시작: choose(1, 0, n, m, new ArrayList<>());
```

## 추적표: N = 3, M = 2 (고름 먼저)

`answer`가 완성되는 순서와 결과다.

| 순서 | answer (수 1, 2, 3) | cnt | 출력 |
|---|---|---|---|
| 1 | [1, 1, 1] | 3 | (3 ≠ 2, 출력 안 함) |
| 2 | [1, 1, 0] | 2 | **1 2** |
| 3 | [1, 0, 1] | 2 | **1 3** |
| 4 | [1, 0, 0] | 1 | |
| 5 | [0, 1, 1] | 2 | **2 3** |
| 6 | [0, 1, 0] | 1 | |
| 7 | [0, 0, 1] | 1 | |
| 8 | [0, 0, 0] | 0 | |

"고름"을 먼저 하면 `1`이 맨 앞에 들어간 경우가 먼저 나와서 사전순이 된다.

## 오늘 배운 내용

- **재귀로 조합 만들기: 각 수마다 "고른다 / 안 고른다" 두 갈래로 나눈다.** 끝까지 정했을 때 고른 개수가 M이면 하나의 조합이다. 가능한 경우는 2^N가지인데 N ≤ 10이라 1,024가지면 충분하다.
- **끝 조건에서는 반드시 `return`한다.** 조건을 만족하는 경우에만 `return`하면 만족하지 않는 경우가 끝없이 재귀한다. 메모리 초과(StackOverflow)가 나면 먼저 끝 조건의 `return`을 의심한다.
- **추가한 것은 돌아오면서 지운다(`remove`).** 같은 `answer`를 여러 가지에서 재사용하기 때문이다.
- **사전순은 "작은 쪽을 먼저 탐색"하는 순서로 정해진다.** 이 문제에서는 "고름"이 작은 수가 앞에 들어가는 경우라서 먼저 실행한다.
- **값과 개수는 함께 움직인다.** `1`을 넣는 가지에서만 `cnt`가 올라간다. 두 덩어리의 순서를 바꿀 때 값과 `cnt`를 같이 확인한다.

## 오답노트

- 시작 `choose(0, 0)` → `choose(1, 0)`.
- `return`이 `if (cnt == m)` 안 → 바깥으로 (메모리 초과의 원인).
- "안 고름"을 먼저 → "고름"을 먼저 (사전순).
- 순서를 바꾸다 `cnt + 1`을 `0` 쪽에 남김 → `1`을 넣는 쪽에서 올림.
- `println`을 `for`문 안에 → 바깥에.
- 이번 풀이는 **수도코드를 받은 뒤** 직접 Java로 옮겨서 통과했다. 새 패턴이라 구조를 먼저 보고, 응용(K개 중 N번 뽑기)에서 혼자 바꿔 쓰는 연습이 필요하다.

## AI라면 어떻게 풀었을까

"각 수를 고를까 말까"를 0/1로 기록하는 대신, "다음 칸에 들어갈 수"를 직접 골라 넣는다.

```java
void pick(int start, List<Integer> picked) {
    if (picked.size() == m) {            // M개를 골랐다
        print(picked);
        return;
    }
    for (int v = start; v <= n; v++) {   // 지금보다 큰 수만 -> 오름차순이 자동
        picked.add(v);
        pick(v + 1, picked);             // 다음 칸은 v보다 큰 수부터
        picked.remove(picked.size() - 1);
    }
}
// 시작: pick(1, new ArrayList<>());
```

작은 수부터 `for`로 돌기 때문에 사전순이 저절로 되고, 고름/안 고름 순서를 신경 쓸 필요가 없다. 끝 조건이 "M개를 골랐다"라서 처음부터 M개짜리만 만들고, 조합 개수만큼만 돈다. 유찬 님 방식은 2^N가지를 전부 만든 뒤 M개짜리만 출력한다. 두 방식 모두 끝 조건에서 반드시 `return`하는 것과 `remove`로 되돌리는 것이 핵심이다.
