---
title: "[코드트리] 2차원 바람 - 테두리 회전은 모서리를 먼저 빼 두고, 평균은 복사본에서 읽는다"
date: 2026-12-07 12:30:00 +0900
categories: [알고리즘 연습, 구현]
tags: [java, codetree, simulation, 2d-array, rotation, average, deep-copy]
---

- 문제 링크: 코드트리 2차원 바람
- 파일 경로: `src/main/java/coding_test/구현/CT_2차원바람.java`
- 난이도: Medium, 90XP (정답률 72%, 평균 180분)
- 제한: 2 ≤ N, M ≤ 100, 0 ≤ Q ≤ 100, 값 0~9, Time Limit 2000ms, Memory Limit 128MiB

## 문제 설명

N × M 행렬에 Q번 바람이 분다. 바람 한 번은 직사각형 영역 (r1, c1) ~ (r2, c2)에 두 가지를 한다.

1. 직사각형의 **테두리**를 시계 방향으로 한 칸 회전한다.
2. 직사각형 안의 각 칸을 **자기 자신 + 상하좌우 이웃**의 평균(소수점 버림)으로 바꾼다. 이웃은 직사각형 밖이어도 격자 안이면 포함하고, 평균은 **동시에** 계산한다.

```
4 6 1
4 5 2 5 6 6
2 1 6 1 0 5      → 4 5 2 5 6 6
5 2 2 1 6 5        2 3 2 2 3 3
4 5 2 8 8 6        5 3 3 4 3 4
2 2 4 6            4 4 5 5 6 5
```

## 시행착오

"내가 맞는 방법으로 가고 있는가"를 먼저 물어보고 시작했다. 맞았다. 바람 한 번 = 회전 → 복사 → 평균의 세 단계다. 그다음 막힌 곳은 모두 구현 세부였다.

1. **인덱스가 섞였다.** 질의는 `(r1, c1, r2, c2)` 순서인데 `queries[i][1]`(= c1)을 행 자리에 썼다. `startRow`, `startCol`, `endRow`, `endCol` 변수 네 개로 풀어 쓰자 해결됐다.
2. **테두리 회전을 변 네 개로 나눴다.** 처음 보는 패턴이라 구조를 수도코드로 받았다. 왼쪽 위 모서리 값을 `temp`에 빼 두고, 변마다 한 칸씩 밀고, 마지막 칸을 `temp`로 채운다. 각 변은 값이 움직이는 방향의 **반대쪽 끝**부터 읽어야 한다.
3. **오른쪽 변 범위가 한 칸 넓었다.** `j > startRow - 1`이면 `j = startRow`에서 직사각형 바깥 위 행을 읽고, 방금 위 변에서 채운 모서리를 덮어썼다. `startRow = 0`이면 `-1` 인덱스 에러도 난다. `j > startRow + 1`로 고쳤다.
4. **왼쪽 변의 방향과 `temp` 위치가 틀렸다.** 시계 방향에서 왼쪽 변은 **위로** 올라간다. 반복문은 위에서부터 `j++`로 돌고 `endRow - 2`까지만 돈다. 왼쪽 아래 모서리의 원래 값은 왼쪽 위 모서리가 아니라 **왼쪽 아래 모서리 바로 위 칸**(`endRow - 1`)으로 간다. 왼쪽 위 모서리는 위 변 반복문이 이미 옮겼다.
5. **평균을 한 칸씩 바꾸면 안 된다.** 한 칸을 바꾸면 옆 칸이 이미 바뀐 값을 읽는다. 회전이 끝난 상태를 복사해 두고, 복사본에서 읽어 원본에 쓴다.
6. **`building.clone()`은 2차원 배열에서 얕은 복사다.** 바깥 배열만 새로 만들고 행(`int[]`)은 같은 객체라서 원본을 바꾸면 복사본도 바뀐다. 행마다 값을 하나씩 옮겨 복사했다. 안쪽 `for`의 증감이 `i++`로 되어 있는 오타도 있었다(`j++`).
7. **복사와 평균은 질의마다 해야 한다.** 질의 `for` 밖에 두면 마지막 질의만 처리된다. 순서는 **회전 → 복사 → 평균**이다. 회전 전에 복사하면 옛날 값으로 평균을 낸다.
8. **경계 칸마다 `if`를 나누지 않는다.** `dx = {-1, 1, 0, 0}`, `dy = {0, 0, -1, 1}`로 상하좌우를 돌면서 격자 안인 이웃만 더하고 `count++`한다. 평균에는 자기 자신도 들어가서 `sum`은 자기 값, `count`는 1에서 시작한다.

## 최종 코드

```java
// 바람 1번: 회전 → 복사 → 평균
// 회전: 모서리를 temp에 먼저 빼 두고 변마다 민다
int temp_firstRightCorner = building[startRow][endCol];
for (int j = endCol; j > startCol; j--)            // 위 변 →
    building[startRow][j] = building[startRow][j - 1];

int temp_endRightCorner = building[endRow][endCol];
for (int j = endRow; j > startRow + 1; j--)        // 오른쪽 변 ↓
    building[j][endCol] = building[j - 1][endCol];
building[startRow + 1][endCol] = temp_firstRightCorner;

int temp_endLeftCorner = building[endRow][startCol];
for (int j = startCol; j < endCol - 1; j++)        // 아래 변 ←
    building[endRow][j] = building[endRow][j + 1];
building[endRow][endCol - 1] = temp_endRightCorner;

for (int j = startRow; j < endRow - 1; j++)        // 왼쪽 변 ↑
    building[j][startCol] = building[j + 1][startCol];
building[endRow - 1][startCol] = temp_endLeftCorner;

// 복사 (회전이 끝난 뒤, 행마다 값 복사)
int[][] cloneArr = new int[n][m];
for (int j = 0; j < n; j++)
    for (int k = 0; k < m; k++)
        cloneArr[j][k] = building[j][k];

// 평균: 복사본에서 읽고 원본에 쓴다
for (int r = startRow; r <= endRow; r++) {
    for (int c = startCol; c <= endCol; c++) {
        int sum = cloneArr[r][c];                  // 자기 자신 포함
        int count = 1;
        for (int k = 0; k < 4; k++) {
            int nr = r + dx[k], nc = c + dy[k];
            if (0 <= nr && nr < n && 0 <= nc && nc < m) {
                sum += cloneArr[nr][nc];
                count++;
            }
        }
        building[r][c] = sum / count;
    }
}
```

## 추적표: 2 × 2 전체 영역 (바람 `1 1 2 2`)

| 단계 | 행렬 | 설명 |
|---|---|---|
| 시작 | 1 2 / 3 4 | |
| 회전 | 3 1 / 4 2 | 시계 방향: 1→오른쪽 위, 2→오른쪽 아래, 4→왼쪽 아래, 3→왼쪽 위 |
| 복사 | (같은 값의 복사본) | 평균은 이 복사본에서 읽는다 |
| (0,0) 평균 | 3 + 1(오른쪽) + 4(아래) = 8 ÷ 3 = 2 | 이웃 2개 + 자기 = 3으로 나눔 |
| (0,1) 평균 | 1 + 3(왼쪽) + 2(아래) = 6 ÷ 3 = 2 | |
| (1,0) 평균 | 4 + 3(위) + 2(오른쪽) = 9 ÷ 3 = 3 | |
| (1,1) 평균 | 2 + 1(위) + 4(왼쪽) = 7 ÷ 3 = 2 | |
| 결과 | 2 2 / 3 2 | |

## 오늘 배운 내용

- **직사각형 테두리 회전 = 모서리 값 먼저 저장 → 변마다 한 칸 밀기 → 마지막 칸 채우기.** 각 변은 값이 움직이는 방향의 반대쪽 끝부터 읽는다.
- **동시에 일어나는 갱신은 "이전 상태 복사본"에서 읽고 원본에 쓴다.**
- **`clone()`은 2차원 배열에서 얕은 복사다.** 행마다 따로 복사한다.
- **`dx`/`dy` 배열로 상하좌우를 돌고 격자 안인지만 확인하면 경계 케이스를 나누지 않아도 된다.** 격자 문제에서 계속 쓰는 패턴이다.
- 어렵게 느껴진 건 알고리즘이 아니라 **번호 계산**이었다. 그림으로 `startRow`, `endRow`에 숫자를 넣어 보면 범위가 바로 정해진다.
- 시간 복잡도는 바람 한 번에 복사 O(N × M) + 평균 O(영역 × 5)라서 Q = 100이어도 약 200만 번이다.

## 오답노트

- 질의 인덱스 `[0]~[3]` 순서 혼동 → 변수 네 개로 풀어 쓰기.
- 오른쪽 변 반복문 범위가 한 칸 넓음(`j > startRow - 1`) → `j > startRow + 1`.
- 왼쪽 변: 방향(아래로 내려감)과 `temp` 위치(왼쪽 위 모서리) → 위로 올라가고 `endRow - 1`.
- `building.clone()` 얕은 복사 → 행마다 값 복사.
- `j++`를 `i++`로 쓴 오타 → 무한 반복.
- 복사와 평균 계산이 질의 `for` 밖 → 질의마다.

## AI라면 어떻게 풀었을까

테두리 칸의 좌표를 시계 방향 순서로 한 줄로 세우면, 변마다 반복문을 쓰지 않고 1차원 밀기로 끝난다.

```java
List<int[]> cells = new ArrayList<>();
for (int c = c1; c <= c2; c++)     cells.add(new int[] { r1, c });   // 위 변 →
for (int r = r1 + 1; r <= r2; r++) cells.add(new int[] { r, c2 });   // 오른쪽 변 ↓
for (int c = c2 - 1; c >= c1; c--) cells.add(new int[] { r2, c });   // 아래 변 ←
for (int r = r2 - 1; r > r1; r--)  cells.add(new int[] { r, c1 });   // 왼쪽 변 ↑

int[] lastCell = cells.get(cells.size() - 1);
int last = a[lastCell[0]][lastCell[1]];
for (int k = cells.size() - 1; k >= 1; k--) {
    int[] to = cells.get(k), from = cells.get(k - 1);
    a[to[0]][to[1]] = a[from[0]][from[1]];
}
a[cells.get(0)[0]][cells.get(0)[1]] = last;
```

좌표를 한 줄로 세우면 "한 칸씩 뒤로 밀고 마지막 값을 맨 앞에 넣기"가 되어, 앞서 푼 컨베이어 벨트와 같은 모양이다. 유찬 님 방식은 변마다 직접 반복문을 쓰고 모서리 값을 `temp`로 먼저 빼 둔 방식이다. 핵심은 같다. 값을 덮어쓰기 전에 먼저 저장하는 것이고, 평균은 복사본에서 읽는 것이다.
