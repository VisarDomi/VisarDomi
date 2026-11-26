# Visar Domi

Software engineer in Tirana, Albania (UTC+1). Backend, web, iPhone and Linux hosting.

Two years at CData Software (2020–2022), first in support, then as a developer on its data connectors. Since then I have built and run my own systems. Open to remote work, as a contractor or an employee: visardomi4@gmail.com

## What I built

- **[video-platform](https://github.com/VisarDomi/video-platform)**: records live streams, repairs and converts each recording, and keeps a verified copy on a video host. It runs every day on one PC. A local copy is deleted only after the host accepted the upload and the file still matches its SHA-256; an original is never deleted. A test program with its write rules lost no saved data in 160 random power cuts of a virtual machine; with ordinary writes it lost data in 17 of 30 ([results](https://github.com/VisarDomi/video-platform/blob/main/deploy/vm/README.md)).
- **[trader](https://github.com/VisarDomi/trader)**: tests trading strategies on live market prices with virtual and demo money. A strategy counts only when its t-statistic beats every random strategy on the same market ([policy](https://github.com/VisarDomi/trader/blob/main/apps/backend/src/engine/policy.ts)). One strategy trades a real account through a separate, locked-down service ([executor](https://github.com/VisarDomi/trader/blob/main/apps/backend/src/real/executor.ts)). A per-run cost table cut one query from 15.7 s to 19.5 ms, and the longest API stall from 22.9 s to 0.15 s ([measurements](https://github.com/VisarDomi/trader/blob/main/apps/backend/PERFORMANCE.md)).
- **[manga-reader](https://github.com/VisarDomi/manga-reader)**: native iPhone reader apps for seven sites, from one Swift codebase. One request gate per site, with limits set from measurement. An HTTP 429 cuts the site's limit by a quarter, and the app waits out the full Retry-After ([gate](https://github.com/VisarDomi/manga-reader/blob/main/apps/ios/Core/Sources/MangaSources/Site.swift)).
- **[position-opener](https://github.com/VisarDomi/position-opener)**: a trading web app for the iPhone, in SvelteKit, with live WebSocket prices. [Private demo](https://demo.position-opener.veron3.space) on a demo account, by link on request.
- **[ios-tools](https://github.com/VisarDomi/ios-tools)**: NativeKit, my Swift package of 11 modules with no third-party packages, shared by all my iPhone apps ([NativeKit](https://github.com/VisarDomi/ios-tools/blob/master/native/README.md)). Also the one-command build, sign and install queue.
- **[hetzner-infra](https://github.com/VisarDomi/hetzner-infra)**: my hosting setup. A Hetzner server runs most of my sites and sends the rest to my home PC, which also builds the deploys. A push to `main` goes live with no manual step. The deploy watcher's idle CPU use fell from 3.96% to 0.016% of one core ([measurement](https://github.com/VisarDomi/hetzner-infra/blob/main/deploy/reports/2026-10-21-watcher-cpu.json)).

## Upstream

- [CleanSlate #178](https://github.com/ck2plus/CleanSlate/pull/178), a Crusader Kings II mod: fixed wrong comparisons in seven files. Merged.
- [FSearch #636](https://github.com/cboxdoerfer/fsearch/pull/636), a Linux file search app: a "Compare" action for two selected files. Open.
- llama.cpp server: per-request video frame rate ([c868491e](https://github.com/VisarDomi/llama.cpp/commit/c868491e901548cbc8485865f37ac1b3b9ffd306)) and video input by file path ([7ace165e](https://github.com/VisarDomi/llama.cpp/commit/7ace165e3368b58ef3b8cd713065fba166c988d2)). video-platform runs on this fork.
