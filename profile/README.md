🇰🇷 [한국어](README.ko.md)

<p align="center">
  <a href="https://broodwar.live">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img alt="broodwar.live: competitive Brood War, in one place" src="assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<div align="center">

**Open-source tools and research for StarCraft: Brood War competitive play.**<br>
Built by fans, for fans.

</div>

<table align="center">
  <tr>
    <td><a href="https://github.com/broodwar-live/broodwar.live"><img src="assets/tile-site.png" alt="The website: players, tournaments, build orders and Elo rankings" width="260"></a></td>
    <td><a href="https://github.com/broodwar-live/bw-engine"><img src="assets/tile-engine.png" alt="The replay parser: build orders and APM from .rep files" width="260"></a></td>
    <td><a href="https://github.com/broodwar-live/api.broodwar.live"><img src="assets/tile-api.png" alt="The API: matches, ratings and head-to-head records as JSON" width="260"></a></td>
  </tr>
</table>

---

## What is broodwar.live?

The unified home for the BW competitive community — think [basketball-reference.com](https://www.basketball-reference.com) for Brood War:

- **Player profiles** — career stats, Elo history, head-to-head records
- **Replay analysis** — open a `.rep` in your browser and get build orders, APM over time and openings; the file stays on your device
- **Build order database** — structured and searchable, for every matchup
- **Balance analytics** — matchup winrates by map and year
- **Rankings** — Elo ratings from recorded tournament games, separate for the Korean and international scenes
- **Tournaments** — brackets, results, and history from ASL, BSL, and community events

<p align="center">
  <a href="https://broodwar.live/rankings/"><img src="assets/rankings.png" alt="Elo rankings of active Korean players on broodwar.live" width="720"></a>
</p>

## Repositories

### Core

| Repository | Description | Stack |
|---|---|---|
| [broodwar.live](https://github.com/broodwar-live/broodwar.live) | The website: players, tournaments, build orders, rankings, replay analysis and a wiki | Zola, Tailwind CSS |
| [api.broodwar.live](https://github.com/broodwar-live/api.broodwar.live) | JSON API: matches, Elo ratings, head-to-head records and replays | Elixir, Phoenix, SQLite |
| [bw-engine](https://github.com/broodwar-live/bw-engine) | Replay parser, with an experimental and frozen game simulation | Rust, WebAssembly, Rustler |

### AI & Research

| Repository | Description | Stack |
|---|---|---|
| [alphacraft](https://github.com/broodwar-live/alphacraft) | Machine learning agent for competitive BW, at an early stage and not trained yet | Python, PyTorch, C++, BWAPI |
| [openbw](https://github.com/broodwar-live/openbw) | Fork of OpenBW — free, open-source, headless Brood War engine for training at scale | C++ |

### Assets & Design

| Repository | Description | Stack |
|---|---|---|
| [assets-pipeline](https://github.com/broodwar-live/assets-pipeline) | BW asset extraction tool — CASC/MPQ → GRP → animated APNG | Rust |
| [brand](https://github.com/broodwar-live/brand) | Brand assets — wordmark, square mark, favicon, color palette, typography | — |

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Web | Zola, Tailwind CSS | Static site on Cloudflare Pages |
| API | Elixir / Phoenix | JSON API |
| Database | SQLite (via Ecto) | Single file, deployed with the API |
| Parser | Rust | Replay parsing, game simulation |
| Browser | WebAssembly | Client-side replay parsing and rendering |
| NIF | Rustler | Elixir ↔ Rust bridge for server-side parsing |
| ML | Python / PyTorch | Agent training and evaluation |
| Engine | C++ (OpenBW) | Headless BW simulation for ML training |
| Jobs | Oban | Background data ingestion and processing |

## Architecture

```
        broodwar.live  (Zola static site, Cloudflare Pages)
          │                         │
          │ fetch()                 │ replay-wasm, in the browser
          ▼                         │
        api.broodwar.live           │
        (Phoenix, SQLite)           │
          │ replay-core via Rustler │
          ▼                         ▼
        bw-engine  (Rust replay parser)

alphacraft (early research) is meant to train on openbw. assets-pipeline extracts sprites
from your own copy of the game.
```

## Legal Disclaimer

This project is not affiliated with, endorsed by, or associated with Blizzard Entertainment, Inc. or Microsoft Corporation. "StarCraft" and "Brood War" are registered trademarks of Blizzard Entertainment, Inc. This is a free, open-source, non-commercial community project built by fans for fans.
