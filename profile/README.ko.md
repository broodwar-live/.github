🇺🇸 [English](README.md)

<p align="center">
  <a href="https://broodwar.live">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img alt="broodwar.live: 브루드 워 경쟁전의 모든 것을 한곳에" src="assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<div align="center">

**StarCraft: Brood War 경쟁전을 위한 오픈소스 도구 및 연구 프로젝트.**<br>
팬이 만들고, 팬을 위해.

</div>

<table align="center">
  <tr>
    <td><a href="https://github.com/broodwar-live/broodwar.live"><img src="assets/tile-site.png" alt="웹사이트: 선수, 대회, 빌드 오더, Elo 랭킹" width="260"></a></td>
    <td><a href="https://github.com/broodwar-live/bw-engine"><img src="assets/tile-engine.png" alt="리플레이 파서: .rep 파일의 빌드 오더와 APM" width="260"></a></td>
    <td><a href="https://github.com/broodwar-live/api.broodwar.live"><img src="assets/tile-api.png" alt="API: 경기, 레이팅, 상대 전적 JSON" width="260"></a></td>
  </tr>
</table>

---

## broodwar.live란?

BW 경쟁 커뮤니티를 위한 통합 플랫폼 — Brood War 판 [basketball-reference.com](https://www.basketball-reference.com):

- **선수 프로필** — 커리어 통계, Elo 히스토리, 상대 전적
- **리플레이 분석** — 브라우저에서 `.rep` 파일을 열면 빌드 오더, 시간대별 APM, 오프닝 제공 (파일은 업로드되지 않음)
- **빌드 오더 데이터베이스** — 체계적이고 검색 가능하며, 모든 종족전 포함
- **밸런스 분석** — 맵, 연도별 종족전 승률
- **랭킹** — 기록된 대회 경기로 계산한 Elo 레이팅, 한국과 해외 구분
- **토너먼트** — ASL, BSL 및 커뮤니티 대회의 대진표, 결과, 기록

<p align="center">
  <a href="https://broodwar.live/ko/rankings/"><img src="assets/rankings.png" alt="broodwar.live의 한국 현역 선수 Elo 랭킹" width="720"></a>
</p>

## 저장소

### 코어

| 저장소 | 설명 | 기술 스택 |
|---|---|---|
| [broodwar.live](https://github.com/broodwar-live/broodwar.live) | 웹사이트: 선수, 대회, 빌드 오더, 랭킹, 리플레이 분석, 위키 | Zola, Tailwind CSS |
| [api.broodwar.live](https://github.com/broodwar-live/api.broodwar.live) | JSON API: 경기, Elo 레이팅, 상대 전적, 리플레이 | Elixir, Phoenix, SQLite |
| [bw-engine](https://github.com/broodwar-live/bw-engine) | 리플레이 파서 (게임 시뮬레이션은 실험적이며 동결됨) | Rust, WebAssembly, Rustler |

### AI 및 연구

| 저장소 | 설명 | 기술 스택 |
|---|---|---|
| [alphacraft](https://github.com/broodwar-live/alphacraft) | 경쟁 수준 BW를 위한 머신러닝 에이전트 (초기 단계, 아직 학습 전) | Python, PyTorch, C++, BWAPI |
| [openbw](https://github.com/broodwar-live/openbw) | OpenBW 포크 — 대규모 학습을 위한 무료 오픈소스 헤드리스 Brood War 엔진 | C++ |

### 에셋 및 디자인

| 저장소 | 설명 | 기술 스택 |
|---|---|---|
| [assets-pipeline](https://github.com/broodwar-live/assets-pipeline) | BW 에셋 추출 도구 — CASC/MPQ → GRP → 애니메이션 APNG | Rust |
| [brand](https://github.com/broodwar-live/brand) | 브랜드 에셋 — 워드마크, 정사각형 마크, 파비콘, 색상 팔레트, 타이포그래피 | — |

## 기술 스택

| 계층 | 기술 | 용도 |
|------|------|------|
| 웹 | Zola, Tailwind CSS | Cloudflare Pages의 정적 사이트 |
| API | Elixir / Phoenix | JSON API |
| 데이터베이스 | SQLite (Ecto 사용) | 단일 파일, API와 함께 배포 |
| 파서 | Rust | 리플레이 파싱, 게임 시뮬레이션 |
| 브라우저 | WebAssembly | 클라이언트 측 리플레이 파싱 및 렌더링 |
| NIF | Rustler | 서버 측 파싱을 위한 Elixir ↔ Rust 브릿지 |
| ML | Python / PyTorch | 에이전트 훈련 및 평가 |
| 엔진 | C++ (OpenBW) | ML 훈련을 위한 헤드리스 BW 시뮬레이션 |
| 작업 | Oban | 백그라운드 데이터 수집 및 처리 |

## 아키텍처

```
        broodwar.live  (Zola static site, Cloudflare Pages)
          │                         │
          │ fetch()                 │ replay-wasm, 브라우저
          ▼                         │
        api.broodwar.live           │
        (Phoenix, SQLite)           │
          │ replay-core via Rustler │
          ▼                         ▼
        bw-engine  (Rust replay parser)

alphacraft(초기 연구)는 openbw로 학습할 예정입니다. assets-pipeline은 사용자가 가진
게임 사본에서 스프라이트를 추출합니다.
```

## 법적 고지

이 프로젝트는 Blizzard Entertainment, Inc. 또는 Microsoft Corporation과 제휴, 보증, 또는 관련이 없습니다. "StarCraft" 및 "Brood War"는 Blizzard Entertainment, Inc.의 등록 상표입니다. 이 프로젝트는 무료 오픈소스 비상업적 커뮤니티 프로젝트이며 팬이 만들고 팬을 위해 만들었습니다.
