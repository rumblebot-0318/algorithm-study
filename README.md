# Algorithm Study

삼성 SW 역량테스트/SWEA A형 대비 알고리즘 풀이 저장소입니다.

## GitHub Pages

풀이를 시각적으로 복습할 수 있는 인터랙티브 페이지를 함께 관리합니다.

- [인터랙티브 알고리즘 노트](https://rumblebot-0318.github.io/algorithm-study/)
- [알고리즘 유형 지도 — 인터랙티브 정의·시각화](https://rumblebot-0318.github.io/algorithm-study/algorithms.html)
- [17685 자동완성 — 접두어 비교 시각화](https://rumblebot-0318.github.io/algorithm-study/problems/17685.html)
- [30일 NeetCode + SWEA 워밍업 커리큘럼](https://rumblebot-0318.github.io/algorithm-study/curriculum.html)
- [커리큘럼 Markdown](./curriculum/30-day-neetcode-swea-warmup.md)

## 진행 문제

| 번호 | 문제 | 난이도 | 유형 | 풀이 | 인터랙티브 |
|---:|---|---|---|---|---|
| 1 | Two Sum | Easy | HashMap, 보수값 찾기 | [풀이](./NeetCode/Easy/1-two-sum/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/two-sum.html) |
| 11446 | 사탕 가방 | D3 | 파라메트릭 서치, 이분 탐색 | [풀이](./SWEA/D3/11446-사탕-가방/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/11446.html) |
| 1204 | 최빈수 구하기 | D2 | 카운팅 배열, 빈도수 계산 | [풀이](./SWEA/D2/1204-최빈수-구하기/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/1204.html) |
| 1954 | 달팽이 숫자 | D2 | 2차원 배열, 방향 전환, 구현 | [풀이](./SWEA/D2/1954-달팽이-숫자/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/1954.html) |
| 2001 | 파리 퇴치 | D2 | 2차원 배열, 완전탐색 | [풀이](./SWEA/D2/2001-파리-퇴치/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/2001.html) |
| 42586 | 기능개발 | Programmers Lv.2 | 구현, 배열, 배포 묶음 | [풀이](./Programmers/Lv2/42586-기능개발/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/42586.html) |
| 1844 | 게임 맵 최단거리 | Programmers Lv.2 | BFS, 최단거리, PriorityQueue | [풀이](./Programmers/Lv2/1844-게임-맵-최단거리/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/1844.html) |
| 42626 | 더 맵게 | Programmers Lv.2 | Heap, PriorityQueue, long | [풀이](./Programmers/Lv2/42626-더-맵게/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/42626.html) |
| 154540 | 무인도 여행 | Programmers Lv.2 | BFS 연결 요소, DFS 백트래킹 | [풀이](./Programmers/Lv2/154540-무인도-여행/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/154540.html) |
| 연습 | 문자 격자 `?` 채우기 | Brute Force | 조합 생성, 2D BFS, 연결성 판정 | [풀이](./Practice/BruteForce/grid-question-connectivity/README.md) | [페이지](https://rumblebot-0318.github.io/algorithm-study/problems/grid-question-connectivity.html) |

## 풀이 원칙

- Java 기준으로 작성
- 문제별 폴더에 `Solution.java`와 풀이 `README.md` 저장
- SWEA 제출 시 로컬 입력 파일 설정(`System.setIn`)은 제거
- 헷갈렸던 개념은 문제 README와 GitHub Pages에 같이 정리
