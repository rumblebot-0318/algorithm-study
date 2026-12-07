# 프로그래머스 Lv.2 42626. 더 맵게

- 문제: [더 맵게](https://school.programmers.co.kr/learn/courses/30/lessons/42626)
- 유형: 힙(Heap), 우선순위 큐
- 핵심: 가장 작은 두 값을 꺼내 섞은 뒤, 새 값을 다시 힙에 넣는다.

## 핵심 흐름

```text
최솟값이 K 이상이면 종료
아니면 최솟값 두 개를 poll
→ first + 2 × second 계산
→ 새 값을 offer
→ 다시 최솟값부터 확인
```

한 번의 연산마다 **두 값만** 섞고, 결과를 즉시 큐에 다시 넣는다. 따라서 다음 연산에서 새 값이 가장 작다면 바로 다시 선택된다. `PriorityQueue`는 전체를 매번 정렬해 두는 게 아니라, `peek()`/`poll()`에서 최솟값을 꺼낼 수 있도록 힙을 유지한다.

## 왜 `long`인가?

두 번째 값에 2를 곱한 뒤 첫 번째 값을 더하므로, `int` 범위를 넘을 수 있다. 큐 원소뿐 아니라 중간 연산도 `long`으로 해야 한다.

```java
PriorityQueue<Long> pq = new PriorityQueue<>();
long first = pq.poll();
long second = pq.poll();
long mixed = first + second * 2L;
```

`2L`이 곱셈부터 `long` 연산이 되게 한다. `(long) value`로 입력을 큐에 넣어 `PriorityQueue<Long>`에 저장한다.

## 손 추적

입력: `[1, 2, 3, 9, 10, 12]`, `K = 7`

| 연산 | 꺼내는 두 값 | 새 값 | 연산 뒤 최솟값 |
|---:|---:|---:|---:|
| 1 | `1, 2` | `1 + 2×2 = 5` | `3` |
| 2 | `3, 5` | `3 + 5×2 = 13` | `9` |

이제 최솟값 `9 >= K`이므로 종료하고 `2`를 반환한다.

## 제출 코드

```java
import java.util.PriorityQueue;

class Solution {
    public int solution(int[] scoville, int K) {
        PriorityQueue<Long> pq = new PriorityQueue<>();

        for (int value : scoville) {
            pq.offer((long) value);
        }

        int count = 0;

        while (pq.size() >= 2 && pq.peek() < K) {
            long first = pq.poll();
            long second = pq.poll();

            long mixed = first + second * 2L;
            pq.offer(mixed);
            count++;
        }

        return !pq.isEmpty() && pq.peek() >= K ? count : -1;
    }
}
```

## 불변식과 복잡도

- `pq`에는 아직 처리되지 않은 모든 음식의 스코빌 지수가 들어 있다.
- `pq.peek()`는 현재 최솟값이다.
- 매 반복에서 최소 두 개를 꺼내 한 번만 섞고, 결과를 다시 넣는다.
- 최솟값이 기준 미만인데 음식이 하나뿐이면 더 섞을 수 없으므로 `-1`이다.
- 시간복잡도: `O(N log N)` (최대 `N-1`회 힙 연산)
- 공간복잡도: `O(N)`
