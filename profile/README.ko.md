🇺🇸 [English](README.md)

# broodwar.live

StarCraft: Brood War 경쟁전을 위한 오픈소스 도구 및 연구 프로젝트. 팬이 만들고, 팬을 위해 만들었습니다.

## 프로젝트

| 저장소 | 설명 |
|---|---|
| [broodwar.live](https://github.com/broodwar-live/broodwar.live) | 커뮤니티 플랫폼 — 선수 통계, 경기 기록, 실시간 스트리밍, 밸런스 분석 |
| [bw-engine](https://github.com/broodwar-live/bw-engine) | Rust 리플레이(.rep) 파서, WASM 및 Elixir NIF 바인딩 포함 |
| [alphacraft](https://github.com/broodwar-live/alphacraft) | 경쟁 수준의 BW 플레이가 가능하도록 훈련된 머신러닝 에이전트 |
| [assets-pipeline](https://github.com/broodwar-live/assets-pipeline) | BW 에셋 추출 — CASC/MPQ에서 GRP를 거쳐 애니메이션 APNG로 변환 |
| [openbw](https://github.com/broodwar-live/openbw) | OpenBW 포크 — 무료 오픈소스 Brood War 엔진 |

## broodwar.live란?

BW 경쟁 커뮤니티를 위한 통합 플랫폼 — Brood War 판 basketball-reference.com:

- **선수 프로필** — 커리어 통계, Elo 히스토리, 상대 전적
- **리플레이 분석** — .rep 파일을 업로드하면 빌드 오더, APM 곡선, 유닛 구성 타임라인 제공
- **빌드 오더 데이터베이스** — 체계적이고 검색 가능하며, 프로 리플레이 근거 기반
- **밸런스 분석** — 맵, 시대, 실력대별 종족 매치업 승률
- **실시간 트래킹** — 한국 스트리밍, ASL/BSL 일정

## 기술 스택

- **Elixir/Phoenix** — 웹 앱, API, 실시간 기능 (LiveView)
- **Rust** — 리플레이 파싱 (WASM + NIF 대상의 코어 크레이트), 성능이 중요한 연산
- **Python/PyTorch** — ML 에이전트 훈련 및 평가
- **SQLite** — Ecto를 통한 주 데이터베이스

## 법적 고지

이 프로젝트는 Blizzard Entertainment, Inc. 또는 Microsoft Corporation과 제휴, 보증 또는 관련이 없습니다. "StarCraft" 및 "Brood War"는 Blizzard Entertainment, Inc.의 등록 상표입니다.
