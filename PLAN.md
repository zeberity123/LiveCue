# LiveCue — 라이브 공연/합주용 웹 동기화 앱

## Context

Cubase(노트북 x86)의 트랜스포트/MIDI 신호를 받아서, 같은 Wi-Fi의 여러 기기(Chrome)에 실시간으로 DAW 제어 + 프롬프터 + 메트로놈을 동기화하는 웹앱.
이미 검증 완료: Node.js → MCU MIDI → Studio One 8 (Windows MIDI Services loopback, ARM64).

## 아키텍처

```
[노트북 x86]                         [태블릿/스마트폰 n대]
Cubase                                Chrome (192.168.x.x:3000)
  ↓ MIDI (loopMIDI)                     ↑ WebSocket
Node.js 서버 ──── Wi-Fi ────────────────┘
  ├─ easymidi (MIDI 수신)                 ↓ Web MIDI API
  ├─ WebSocket (ws)                   MCU Loopback → Studio One
  ├─ Express (정적 파일 + API)         + 프롬프터 UI
  └─ 곡 데이터 (JSON 파일)            + 비주얼 메트로놈
```

## 기술 스택

| 레이어 | 선택 | 이유 |
|--------|------|------|
| 서버 런타임 | Node.js | 이미 설치됨, MIDI 호환 |
| MIDI 수신 | easymidi | 검증 완료 |
| WebSocket | ws | 경량, 네이티브 |
| HTTP 서버 | Express | 정적 파일 + REST API |
| 프론트엔드 | Vanilla JS + CSS | 의존성 최소화, 빠른 로딩 |
| MIDI 출력 (클라이언트) | Web MIDI API | 브라우저 네이티브 |
| 데이터 저장 | JSON 파일 (프로젝트 폴더 내) | DB 불필요, 폴더째 복사하면 다른 PC에서 바로 실행 |

## Phase 1 — 코어 (MVP)

### 1-1. 서버 (`server/`)

**`server/index.js`** — 메인 엔트리
- Express 서버 (port 3000)
- WebSocket 서버 (같은 포트, HTTP upgrade)
- 시작 시 로컬 IP 출력 (QR코드 생성은 나중에)

**`server/midi-bridge.js`** — MIDI 수신 모듈
- loopMIDI 포트에서 Cubase의 MCU 메시지 수신
- 파싱:
  - Transport: play/stop/record/rewind/ffwd (MCU note)
  - MIDI Clock (0xF8): tick 카운트 → beat/bar 계산
  - Song Position Pointer (0xF2): 마디 점프 감지
  - MTC Quarter Frame (0xF1): 타임코드 → 마디 변환
- beat/bar 상태를 주기적으로 브로드캐스트 (매 beat마다)
- 이벤트 이미터 패턴으로 서버에 전달

**`server/sync-manager.js`** — 동기화 관리
- WebSocket 클라이언트 목록 관리
- MIDI 이벤트 → 모든 클라이언트에 브로드캐스트
- 메시지 포맷: `{ type: "transport", action: "play", timestamp: ... }`
- 클라이언트 연결/해제 추적

**`server/song-manager.js`** — 곡 데이터 관리
- JSON 파일 CRUD (곡 목록, 가사, 코드, 세트리스트)
- REST API: GET/POST/PUT/DELETE `/api/songs`, `/api/setlists`

### 1-2. 클라이언트 (`public/`)

**`public/index.html`** — 메인 페이지 (역할 선택)
- 마스터 (노트북) vs 클라이언트 (연주자) 모드 선택
- 접속 상태 표시

**`public/js/ws-client.js`** — WebSocket 클라이언트
- 서버 연결, 자동 재연결
- 메시지 수신 → 이벤트 디스패치

**`public/js/midi-out.js`** — Web MIDI 출력
- MCU Loopback 포트로 transport 명령 전송
- 포트 선택 UI

**`public/js/transport.js`** — 트랜스포트 UI
- Play/Stop/Record 상태 표시
- 수동 조작 버튼 (마스터 모드)
- 타임코드 표시

**`public/js/metronome.js`** — 비주얼 메트로놈
- MIDI clock 기반 BPM 계산
- 시각적 펄스 (큰 원형 플래시)
- 박자 카운터 (1-2-3-4)

## Phase 2 — 프롬프터

**`public/js/prompter.js`** — 프롬프터 엔진
- 가사 + 코드 동시 표시 (마디 단위 정렬)
- **현재 마디 하이라이트**: 서버에서 `{ type:"beat", bar:N }` 수신 → 해당 마디 코드/가사 강조
- 다음 섹션 미리보기 (현재 섹션 아래에 다음 섹션 흐리게 표시)
- 섹션 전환 시 자동 스크롤
- 폰트 크기 조절
- 다크모드 (무대용, OLED 친화)

**`public/js/setlist.js`** — 세트리스트 관리
- 곡 순서 표시, 현재 곡 하이라이트
- 곡 전환 시 프롬프터 자동 로딩
- 진행률 표시 (3/12곡)

**`public/editor.html`** — 곡 데이터 편집기
- 곡 추가/수정/삭제
- 가사 + 코드 입력 (섹션별: Intro, Verse, Chorus 등)
- 세트리스트 편집 (드래그 정렬)
- JSON 파일로 저장

### 마디 싱크 시스템

**Cubase에서 현재 위치를 받는 2가지 경로:**

1. **MIDI Clock + Song Position Pointer (SPP)**
   - MIDI Clock: 24 PPQN tick → 비주얼 메트로놈 구동 + BPM 계산
   - SPP (0xF2): 재생 시작/이동 시 현재 위치 (16분음표 단위) 전송
   - `마디 번호 = SPP값 / (16분음표 per 마디)` → 프롬프터 위치 자동 이동
   - Cubase 설정: Transport → Project Synchronization → MIDI Clock Out 활성화

2. **MTC (MIDI Timecode)**
   - Cubase에서 MTC 출력 활성화
   - HH:MM:SS:FF → BPM 기반으로 마디 번호 변환
   - BPM 변경이 잦은 곡에서는 변환 테이블 필요

**서버 처리 흐름:**
```
Cubase → loopMIDI → Node.js (midi-bridge.js)
  ├─ MIDI Clock tick → beat 카운터 → { type:"beat", bar:12, beat:3 }
  ├─ SPP 수신 → 마디 점프 → { type:"position", bar:25 }
  └─ MTC 수신 → 시간→마디 변환 → { type:"position", bar:25 }
       ↓ WebSocket broadcast
  클라이언트: bar 번호로 prompter 자동 스크롤
```

### 곡 데이터 구조 (마디 단위 싱크)

```json
// data/songs/my-song.json
{
  "id": "my-song",
  "title": "노래 제목",
  "artist": "아티스트",
  "bpm": 120,
  "timeSignature": "4/4",
  "key": "C",
  "sections": [
    {
      "name": "Intro",
      "startBar": 1,
      "bars": 4,
      "chords": [
        { "bar": 1, "chord": "C" },
        { "bar": 2, "chord": "Am" },
        { "bar": 3, "chord": "F" },
        { "bar": 4, "chord": "G" }
      ],
      "lyrics": []
    },
    {
      "name": "Verse 1",
      "startBar": 5,
      "bars": 8,
      "chords": [
        { "bar": 5, "chord": "C" },
        { "bar": 6, "chord": "Am" },
        { "bar": 7, "chord": "F" },
        { "bar": 8, "chord": "G" },
        { "bar": 9, "chord": "C" },
        { "bar": 10, "chord": "Am" },
        { "bar": 11, "chord": "Dm" },
        { "bar": 12, "chord": "G" }
      ],
      "lyrics": [
        { "bar": 5, "text": "첫 번째 가사 라인" },
        { "bar": 7, "text": "두 번째 가사 라인" },
        { "bar": 9, "text": "세 번째 가사 라인" },
        { "bar": 11, "text": "네 번째 가사 라인" }
      ]
    }
  ]
}

// data/setlists/gig-2026-04-05.json
{
  "id": "gig-2026-04-05",
  "name": "4/5 공연",
  "songs": ["my-song", "another-song", "encore"]
}
```

**핵심: 모든 코드와 가사에 `bar` 번호가 있어서 현재 마디와 매칭됨.**
프롬프터는 현재 bar를 받으면 해당 섹션 + 코드 + 가사를 하이라이트.

## Phase 3 — 고도화

- QR코드로 접속 URL 공유
- 클라이언트별 레이아웃 커스텀 (드러머는 메트로놈 크게, 보컬은 가사 크게)
- PWA (오프라인, 홈화면 추가)
- BPM 변경 맵 지원 (곡 중간 템포 변경 시 MTC→마디 변환 정확도)
- 곡 편집기에서 Cubase 프로젝트 마디와 미리보기 동기화

## 파일 구조

```
livecue/
├── server/
│   ├── index.js            # Express + WebSocket 서버
│   ├── midi-bridge.js      # MIDI 수신 → 이벤트
│   ├── sync-manager.js     # WS 브로드캐스트
│   └── song-manager.js     # 곡/세트리스트 CRUD
├── public/
│   ├── index.html          # 메인 (역할 선택)
│   ├── performer.html      # 연주자 뷰
│   ├── editor.html         # 곡 편집기
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── ws-client.js    # WebSocket 클라이언트
│       ├── midi-out.js     # Web MIDI 출력
│       ├── transport.js    # 트랜스포트 UI
│       ├── metronome.js    # 비주얼 메트로놈
│       ├── prompter.js     # 프롬프터
│       └── setlist.js      # 세트리스트
├── data/
│   ├── songs/              # 곡별 JSON
│   └── setlists/           # 세트리스트 JSON
├── package.json
├── start.bat              # 더블클릭으로 서버 시작 (npm install + node server)
└── README.md
```

## 구현 순서

| 단계 | 내용 | 예상 |
|------|------|------|
| **Phase 1-1** | 서버 + MIDI 브릿지 + WebSocket + Web MIDI 출력 | 핵심 |
| **Phase 1-2** | 트랜스포트 UI + 비주얼 메트로놈 | 핵심 |
| **Phase 2-1** | 곡 데이터 구조 + REST API | 프롬프터 기반 |
| **Phase 2-2** | 프롬프터 UI + 세트리스트 | 공연용 |
| **Phase 2-3** | 곡 편집기 (웹 UI) | 편의 |
| **Phase 3** | 마커 연동, QR, PWA 등 | 확장 |

## 검증 방법

1. **Phase 1 완료 후**: 노트북에서 서버 실행 → 태블릿 Chrome 접속 → Cubase Play → Studio One 재생 확인
2. **메트로놈**: Cubase MIDI clock 전송 → 브라우저에서 BPM 정확히 표시되는지
3. **프롬프터**: 곡 데이터 로딩 → 가사/코드 표시 → 섹션 이동 동작
4. **다중 클라이언트**: 2대 이상 동시 접속 시 동기화 지연 체크
