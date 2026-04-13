🇰🇷 [한국어](README.ko.md)

# broodwar.live

Open-source tools and research for StarCraft: Brood War competitive play. Built by fans, for fans.

## Projects

| Repository | Description |
|---|---|
| [broodwar.live](https://github.com/broodwar-live/broodwar.live) | Community platform — player stats, match history, live streams, balance analytics |
| [bw-engine](https://github.com/broodwar-live/bw-engine) | Rust replay (.rep) parser with WASM and Elixir NIF bindings |
| [alphacraft](https://github.com/broodwar-live/alphacraft) | Machine learning agent trained to play BW at a competitive level |
| [assets-pipeline](https://github.com/broodwar-live/assets-pipeline) | BW asset extraction — CASC/MPQ to GRP to animated APNG |
| [openbw](https://github.com/broodwar-live/openbw) | Fork of OpenBW — free, open-source Brood War engine |

## What is broodwar.live?

The unified home for the BW competitive community — think basketball-reference.com for Brood War:

- **Player profiles** — career stats, Elo history, head-to-head records
- **Replay analysis** — upload a .rep and get build orders, APM curves, army composition timelines
- **Build order database** — structured and searchable, backed by pro replay evidence
- **Balance analytics** — matchup winrates by map, era, and skill bracket
- **Live tracking** — Korean streams, ASL/BSL schedules

## Tech Stack

- **Elixir/Phoenix** — web app, API, real-time features (LiveView)
- **Rust** — replay parsing (core crate with WASM + NIF targets), performance-critical computation
- **Python/PyTorch** — ML agent training and evaluation
- **SQLite** — primary database via Ecto

## Legal Disclaimer

This project is not affiliated with, endorsed by, or associated with Blizzard Entertainment, Inc. or Microsoft Corporation. "StarCraft" and "Brood War" are registered trademarks of Blizzard Entertainment, Inc.
