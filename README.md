# 🏢 연주님 비서실

클레이 미니어처 오피스로 보는 연주님의 비서실 대시보드입니다.
피클(지휘실) · 뮤즈(조사실) · 클로드(대본실) · 깃허브(발행실) 네 방을 누르면
각 비서의 역할과 오늘 처리한 일이 카드로 나옵니다.

- **라이브**: https://cliche0801.github.io/yeonjoo-office/
- **저장소**: https://github.com/cliche0801/yeonjoo-office

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면 전체(HTML + CSS + JS). 데이터는 직접 담지 않습니다. |
| `status.json` | **대시보드의 모든 내용.** 이 파일만 고치면 화면이 바뀝니다. |
| `assets/` | 클레이 오피스 맵과 캐릭터 이미지, 아이콘 |
| `.nojekyll` | GitHub Pages에서 Jekyll 빌드를 건너뛰게 합니다. |

`index.html`은 열릴 때마다 `fetch('./status.json?t=' + Date.now())`로 데이터를
새로 받아 그리기 때문에, `status.json`을 커밋·푸시하면(보통 1분 안에)
새로고침만 해도 최신 내용이 보입니다.

## 갱신 방법 — 작업을 마칠 때마다

1. `status.json`을 연다.
2. 바뀐 부분만 고친다 (아래 표 참고).
3. `meta.updatedLabel`에 갱신 시각을 적는다. 예: `"11월 29일 (일) 오후 2시 10분"`.
4. 커밋 & 푸시.

```bash
git add status.json
git commit -m "chore: status.json 갱신 (11-29 오후)"
git push
```

## status.json 구조

### `meta` — 머리말과 문구

| 키 | 설명 |
| --- | --- |
| `title` / `subtitle` | 상단 제목과 그 아래 이름 (`연주님 비서실` / `연주님 전용`) |
| `liveLabel` | 오른쪽 위 알약 문구 (`실시간 연결`) |
| `badge` / `heroTitle` / `heroDesc` | 오피스 맵 위 히어로 카드의 배지·제목·설명 |
| `roomsLabel` / `agentsLabel` | `방 4개 가동` / `ON 4명` 칩 |
| `summaryHint` | “오늘의 한눈에 요약” 오른쪽 작은 글씨 |
| `updatedLabel` | 화면 아래 갱신 시각 (사람이 읽는 형식) |
| `note` | 갱신 시각 뒤에 붙는 한 줄 |

### `summary` — 오늘의 한눈에 요약 (4칸)

```json
{ "value": "1편", "label": "오늘 자동 발행" }
```

### `zones` — 오피스 맵의 방 4개

| 키 | 설명 |
| --- | --- |
| `id` | `pickle` · `muse` · `claude` · `github` (고정) |
| `room` / `name` / `emoji` | `지휘실` / `피클` / `🥒` |
| `avatar` | 캐릭터 이미지 경로 (`assets/pickle.jpg`) |
| `status` / `tone` | 상태 문구와 색 (`on` 가동 중 · `done` 준비 완료 · `idle` 대기) |
| `hotspot` | 지도 위 위치(%). `x`는 왼쪽부터, `y`는 위부터 |
| `role` / `summary` | 한 줄 역할과 소개 문단 |
| `now[]` | “지금 하는 일” 목록 (문자열 배열) |
| `stats[]` | 작은 숫자 카드 `{label, value}` |
| `recent[]` | “최근 처리 내역” `{time, text}` |

`hotspot`을 옮기면 캐릭터가 지도에서 움직입니다. 예: `{"x": 51, "y": 30}`.

### `meetings[]` — 회의실 (협업 결정사항)

```json
{ "tag": "역할 분업", "tone": "", "date": "11-23 확정",
  "title": "AI 5인 분업", "body": "설명..." }
```

`tone`은 빈 값(갈색) · `blue` · `green` · `amber`.

### `routines[]` — 작업실 (하루 루틴)

```json
{ "time": "07:30", "title": "티스토리 1회차 발행",
  "detail": "#170 자동저장 완료, 캡챠 대기", "state": "wait" }
```

`state`는 `done`(완료, 초록) · `wait`(대기, 주황) · `soon`(예정, 회색).
`workHint`는 작업실 제목 오른쪽 문구입니다.

### `channels[]` — 비서현황 (채널별 발행·성과)

```json
{ "emoji": "🌐", "name": "NextFlow AI", "sub": "영문 · 매일 자동",
  "rows": [{ "k": "발행 글", "v": "16편" }],
  "link": { "href": "https://nextflowaihub.blogspot.com", "label": "블로그 열기" } }
```

`link`는 없어도 됩니다. `channelHint`는 제목 오른쪽 문구입니다.

### `limits` — AI한도

| 키 | 설명 |
| --- | --- |
| `hint` | 제목 오른쪽 문구 (`매일 04:00 리셋`) |
| `cards[]` | 원칙 카드 `{tag, tone, title, body}` |
| `columns[]` | 분담 표의 머리글 (`["에이전트", "맡는 일", "사용량"]`) |
| `agents[]` | `{emoji, name, role, account}` |

### `notes[]` — 메모 (확인·대기 안건)

```json
{ "emoji": "🔎", "mark": "blue", "title": "서치콘솔 재확인",
  "tag": "중요", "tone": "amber", "body": "설명", "meta": "12-02 09:04" }
```

`mark`는 아이콘 배경색(`""` · `red` · `blue`), `tone`은 태그 색입니다.
`notesHint`는 제목 오른쪽 문구입니다.

## 새 방이나 카드 늘리기

- **채널 카드 추가**: `channels` 배열에 항목을 하나 더 넣으면 자동으로 그려집니다.
- **루틴 추가**: `routines`에 `{time, title, detail, state}`를 넣고 시간 순으로 정렬하면 됩니다.
- **방 추가**: `zones`에 항목을 추가하고 `hotspot`을 지도 위 원하는 곳에 두면
  지도 마커와 방 버튼이 함께 생깁니다. (지도 이미지는 `assets/office.jpg`)

## 로컬에서 보기

```bash
python3 -m http.server 8000
# http://localhost:8000
```

`index.html`을 파일로 바로 열면 `fetch`가 막혀 데이터가 보이지 않습니다.
반드시 위처럼 서버로 열어 주세요.

## ⚠️ 이 저장소는 공개(public)입니다

개인정보는 넣지 않습니다. 특히 아래 항목은 `status.json`에도, 코드에도 쓰지 않습니다.

- 자택 상세 주소·단지명·동·호수, 실시간 위치
- 가족 실명·나이·연락처
- 본업 직장명·부서·직급
- 계좌·카드·인증번호, API 키·토큰·비밀번호
- 미공개 계약 조건, 실제 수익·정산 세부 내역

채널명, 루틴과 작업 현황, 협업 결정사항, 공개된 발행 수와 조회수 요약까지만 담습니다.
`<meta name="robots" content="noindex, nofollow">`로 검색 노출도 막아 두었습니다.
