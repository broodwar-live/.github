🇰🇷 [한국어](README.ko.md)

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/broodwar-live/brand/main/wordmark/broodwar-live-light.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/broodwar-live/brand/main/wordmark/broodwar-live-dark.png">
  <img alt="broodwar.live" src="https://raw.githubusercontent.com/broodwar-live/brand/main/wordmark/broodwar-live-light.png" width="480">
</picture>

<br><br>

**Open-source tools and research for StarCraft: Brood War competitive play.**<br>
Built by fans, for fans.

</div>

---

## What is broodwar.live?

The unified home for the BW competitive community — think [basketball-reference.com](https://www.basketball-reference.com) for Brood War:

- **Player profiles** — career stats, Elo history, head-to-head records
- **Replay analysis** — upload a `.rep` and get build orders, APM curves, army composition timelines
- **Build order database** — structured and searchable, backed by pro replay evidence
- **Balance analytics** — matchup winrates by map, era, and skill bracket
- **Live tracking** — Korean streams, ASL/BSL schedules
- **Tournaments** — brackets, results, and history from ASL, BSL, and community events

## Repositories

### Core

| Repository | Description | Stack |
|---|---|---|
| [broodwar.live](https://github.com/broodwar-live/broodwar.live) | Community platform — player stats, match history, replay analysis, live streams, balance analytics | Elixir, Phoenix, LiveView, SQLite |
| [bw-engine](https://github.com/broodwar-live/bw-engine) | Replay parser and selective game engine reimplementation for the web | Rust, WebAssembly, Rustler |

### AI & Research

| Repository | Description | Stack |
|---|---|---|
| [alphacraft](https://github.com/broodwar-live/alphacraft) | Machine learning agent for competitive BW — imitation learning + RL self-play | Python, PyTorch, C++, BWAPI |
| [openbw](https://github.com/broodwar-live/openbw) | Fork of OpenBW — free, open-source, headless Brood War engine for training at scale | C++ |

### Assets & Design

| Repository | Description | Stack |
|---|---|---|
| [assets-pipeline](https://github.com/broodwar-live/assets-pipeline) | BW asset extraction tool — CASC/MPQ → GRP → animated APNG/AVIF | Rust |
| [assets](https://github.com/broodwar-live/assets) | Pre-built unit sprites (42 units × 4 variants) and 167 wireframe icons | AVIF, APNG |
| [brand](https://github.com/broodwar-live/brand) | Brand assets — wordmark, square mark, favicon, color palette, typography | — |

### Infrastructure

| Repository | Description |
|---|---|
| [.claude](https://github.com/broodwar-live/.claude) | Shared Claude Code context — project instructions, architecture docs, coding conventions |
| [.github](https://github.com/broodwar-live/.github) | GitHub org profile and shared community files |

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Web | Elixir / Phoenix / LiveView | App, API, real-time UI |
| Database | SQLite (via Ecto) | Single-file, deployed alongside app |
| Parser | Rust | Replay parsing, game simulation |
| Browser | WebAssembly | Client-side replay parsing and rendering |
| NIF | Rustler | Elixir ↔ Rust bridge for server-side parsing |
| ML | Python / PyTorch | Agent training and evaluation |
| Engine | C++ (OpenBW) | Headless BW simulation for ML training |
| Jobs | Oban | Background data ingestion and processing |

## Architecture

```
                    ┌──────────────────────────────────┐
                    │         broodwar.live             │
                    │    Elixir/Phoenix + LiveView      │
                    │    Player stats, replays, builds  │
                    └───────────┬──────────────────────┘
                                │
                   ┌────────────┼────────────┐
                   │            │            │
              Rust NIF      JSON API     LiveView
              (server)      (public)     (browser)
                   │            │            │
                   └────────────┼────────────┘
                                │
                    ┌───────────▼───────────┐
                    │       bw-engine       │
                    │  replay-core (parse)  │
                    │  bw-engine (simulate) │
                    │  replay-wasm (WASM)   │
                    │  replay-nif (NIF)     │
                    └───────────┬───────────┘
                                │
               ┌────────────────┼────────────────┐
               │                │                │
     assets-pipeline         openbw         alphacraft
     (sprite extraction)   (BW engine)    (ML agent)
```

## Legal Disclaimer

This project is not affiliated with, endorsed by, or associated with Blizzard Entertainment, Inc. or Microsoft Corporation. "StarCraft" and "Brood War" are registered trademarks of Blizzard Entertainment, Inc. This is a free, open-source, non-commercial community project built by fans for fans.
