# ehanmire.github.io

공개 작업물을 올리는 GitHub Pages 사이트입니다. 주소: https://ehanmire.github.io/publish/

## 구조

- `publish/index.html`: 작업물 목록
- `publish/<작업 이름>/index.html`: 작업물 한 개 (주소: `/publish/<작업 이름>/`)

| 폴더 | 내용 | 원본 |
|---|---|---|
| `publish/perimeter-compute-analysis/` | Perimeter Compute 분석 | 저장소 ehanmire/perimeter-compute-analysis |
| `publish/f-router-record/` | f-router RouterArena 리더보드 기록 | 비공개 프로젝트 llm-router2 의 records/routerarena/ (대기 PR 순위 예상 부분은 뺀 공개본) |
| `publish/f-router-routing/` | f-router-v2 라우팅 설명서 | 같은 곳 |
| `publish/gpu-grid-power-sim/` | GPU 데이터센터 전력 스윙 시뮬레이터 | 비공개 저장소 ehanmire/gpu-grid-power-sim 의 Python 계산 코어를 JavaScript 로 옮김 |
| `publish/sakana-fugu-summary/` | Sakana Fugu Max v2 / Sakana Code 글 요약 | Threads choi.openai 연재 글 캡처를 요약 |

## 새 작업물 올리기

1. `publish/<작업 이름>/index.html` 로 넣는다. 한 파일로 된 정적 HTML 이 좋다.
2. `publish/index.html` 목록에 카드 한 장을 더한다.
3. 커밋하고 push 하면 1~2분 뒤 반영된다.

이 저장소에 올린 것은 모두 공개입니다. 비공개로 둘 것은 넣지 않습니다.
