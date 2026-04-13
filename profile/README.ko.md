🇺🇸 [English](README.md)

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/broodwar-live/brand/main/wordmark/broodwar-live-light.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/broodwar-live/brand/main/wordmark/broodwar-live-dark.png">
  <img alt="broodwar.live" src="https://raw.githubusercontent.com/broodwar-live/brand/main/wordmark/broodwar-live-light.png" width="480">
</picture>

<br><br>

**StarCraft: Brood War 경쟁전을 위한 오픈소스 도구 및 연구 프로젝트.**<br>
팬이 만들고, 팬을 위해.

</div>

---

## broodwar.live란?

BW 경쟁 커뮤니티를 위한 통합 플랫폼 — Brood War 판 [basketball-reference.com](https://www.basketball-reference.com):

- **선수 프로필** — 커리어 통계, Elo 히스토리, 상대 전적
- **리플레이 분석** — `.rep` 파일을 업로드하면 빌드 오더, APM 곡선, 유닛 구성 타임라인 제공
- **빌드 오더 데이터베이스** — 체계적이고 검색 가능하며, 프로 리플레이 근거 기반
- **밸런스 분석** — 맵, 시대, 실력대별 종족 매치업 승률
- **실시간 트래킹** — 한국 스트리밍, ASL/BSL 일정
- **토너먼트** — ASL, BSL 및 커뮤니티 대회의 대진표, 결과, 기록

## 저장소

### 코어

| 저장소 | 설명 | 기술 스택 |
|---|---|---|
| [broodwar.live](https://github.com/broodwar-live/broodwar.live) | 커뮤니티 플랫폼 — 선수 통계, 경기 기록, 리플레이 분석, 실시간 스트리밍, 밸런스 분석 | Elixir, Phoenix, LiveView, SQLite |
| [bw-engine](https://github.com/broodwar-live/bw-engine) | 리플레이 파서 및 웹을 위한 선택적 게임 엔진 재구현 | Rust, WebAssembly, Rustler |

### AI 및 연구

| 저장소 | 설명 | 기술 스택 |
|---|---|---|
| [alphacraft](https://github.com/broodwar-live/alphacraft) | 경쟁 수준 BW를 위한 머신러닝 에이전트 — 모방 학습 + 강화학습 셀프플레이 | Python, PyTorch, C++, BWAPI |
| [openbw](https://github.com/broodwar-live/openbw) | OpenBW 포크 — 대규모 학습을 위한 무료 오픈소스 헤드리스 Brood War 엔진 | C++ |

### 에셋 및 디자인

| 저장소 | 설명 | 기술 스택 |
|---|---|---|
| [assets-pipeline](https://github.com/broodwar-live/assets-pipeline) | BW 에셋 추출 도구 — CASC/MPQ → GRP → 애니메이션 APNG/AVIF | Rust |
| [assets](https://github.com/broodwar-live/assets) | 빌드된 유닛 스프라이트 (42개 유닛 × 4가지 변형) 및 167개 와이어프레임 아이콘 | AVIF, APNG |
| [brand](https://github.com/broodwar-live/brand) | 브랜드 에셋 — 워드마크, 정사각형 마크, 파비콘, 색상 팔레트, 타이포그래피 | — |

### 인프라

| 저장소 | 설명 |
|---|---|
| [.claude](https://github.com/broodwar-live/.claude) | 공유 Claude Code 컨텍스트 — 프로젝트 지침, 아키텍처 문서, 코딩 규칙 |
| [.github](https://github.com/broodwar-live/.github) | GitHub 조직 프로필 및 공유 커뮤니티 파일 |

## 기술 스택

| 계층 | 기술 | 용도 |
|------|------|------|
| 웹 | Elixir / Phoenix / LiveView | 앱, API, 실시간 UI |
| 데이터베이스 | SQLite (Ecto 사용) | 단일 파일, 앱과 함께 배포 |
| 파서 | Rust | 리플레이 파싱, 게임 시뮬레이션 |
| 브라우저 | WebAssembly | 클라이언트 측 리플레이 파싱 및 렌더링 |
| NIF | Rustler | 서버 측 파싱을 위한 Elixir ↔ Rust 브릿지 |
| ML | Python / PyTorch | 에이전트 훈련 및 평가 |
| 엔진 | C++ (OpenBW) | ML 훈련을 위한 헤드리스 BW 시뮬레이션 |
| 작업 | Oban | 백그라운드 데이터 수집 및 처리 |

## 아키텍처

```
                    ┌──────────────────────────────────┐
                    │         broodwar.live             │
                    │    Elixir/Phoenix + LiveView      │
                    │   선수 통계, 리플레이, 빌드 오더   │
                    └───────────┬──────────────────────┘
                                │
                   ┌────────────┼────────────┐
                   │            │            │
              Rust NIF      JSON API     LiveView
              (서버)        (공개)       (브라우저)
                   │            │            │
                   └────────────┼────────────┘
                                │
                    ┌───────────▼───────────┐
                    │       bw-engine       │
                    │  replay-core (파싱)   │
                    │  bw-engine (시뮬레이션)│
                    │  replay-wasm (WASM)   │
                    │  replay-nif (NIF)     │
                    └───────────┬───────────┘
                                │
               ┌────────────────┼────────────────┐
               │                │                │
     assets-pipeline         openbw         alphacraft
     (스프라이트 추출)      (BW 엔진)      (ML 에이전트)
```

## 법적 고지

이 프로젝트는 Blizzard Entertainment, Inc. 또는 Microsoft Corporation과 제휴, 보증, 또는 관련이 없습니다. "StarCraft" 및 "Brood War"는 Blizzard Entertainment, Inc.의 등록 상표입니다. 이 프로젝트는 무료 오픈소스 비상업적 커뮤니티 프로젝트이며 팬이 만들고 팬을 위해 만들었습니다.
