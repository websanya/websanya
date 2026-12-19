## Alexander Goncharov

Deputy CTO at Usetech, Forward Deployed Engineer.

I have been designing and shipping software across backend, frontend, and infrastructure, and leading engineering teams for over 15 years. My day job covers system architecture, production code, client negotiations, technical pre-sales, and practical AI-assisted delivery. Most of that work comes down to knowing where agents save time, where a human has to check the output, and how to agree on acceptance criteria before writing code.

Most of my enterprise work lives in private corporate repositories. GitHub is where I keep personal tools and open-source projects.

## Open source

Everything below is grouped the same way as my project hub at [websanya.github.io](https://websanya.github.io/). My personal site is [websanya.ru](https://websanya.ru/).

### muOS handhelds

- [NeoRetro for muOS](https://websanya.github.io/muos-neoretro/). Dark and Light theme pair for muOS (MustardOS) 2606.0 Andromeda. Ships separate native layouts for five handheld resolutions (640x480 to 1280x720), a horizontal Explore carousel, opaque in-game HUD overlays, and an optional Companion pack installed without SSH. [Source](https://github.com/websanya/muos-neoretro)
- [muos-observer](https://websanya.github.io/muos-observer/). Self-hosted playtime and battery tracker for muOS Andromeda handhelds, written in Go with SQLite. Renders 1080x1350 summary cards, syncs RetroAchievements, measures overnight sleep drain, and exports metrics to Prometheus, Grafana, Zabbix, and Loki without microSD writes. [Source](https://github.com/websanya/muos-observer)
- [muos-theme-lint](https://github.com/websanya/muos-theme-lint). Checks muOS theme configs and tests SVG icons for PlutoSVG glyph compatibility. Runs as a Python CLI and a GitHub Action with zero runtime dependencies.
- [muos-device-lab](https://github.com/websanya/muos-device-lab). Remote E2E QA harness for muOS handhelds over SSH on Python 3.12+ with no third-party packages. Injects input via evemu-event and grabs screenshots via screen.sh (verified on Anbernic RG40XX H).

### macOS and system tools

- [throne-sentinel](https://websanya.github.io/throne-sentinel/). Fail-closed firewall guard for Throne headless on macOS (PF), Windows (WFP), and Linux (nftables). Cuts external traffic if the tunnel drops. Includes a tray controller, localhost Battle-Card UI, CLI, and SHA-256 verified updater in Rust without Electron. [Source](https://github.com/websanya/throne-sentinel)
- [homebrew-tap](https://github.com/websanya/homebrew-tap). My Homebrew tap for macOS CLI and menu-bar tools. Currently distributes throne-sentinel (brew install websanya/tap/throne-sentinel).
- [backup-proof](https://websanya.github.io/backup-proof/). Python 3.12+ CLI with no external dependencies. Checks Restic snapshot age, verifies required files inside the latest backup, and catches local config drift. Writes JSON, Prometheus textfile metrics, and no-redirect Healthchecks pings. [Source](https://github.com/websanya/backup-proof)
- [fleet-vpn-telemetry](https://websanya.github.io/fleet-vpn-telemetry/). Collects per-client VPN telemetry across WireGuard, AmneziaWG, Xray/VLESS, and TrustTunnel on Python 3.12+ with zero dependencies. Splits direct and relay traffic paths and writes JSON, Zabbix LLD, and Prometheus textfile metrics. [Source](https://github.com/websanya/fleet-vpn-telemetry)
- [grafana-dashboard-linter](https://websanya.github.io/grafana-dashboard-linter/). Static linter for Grafana dashboard JSON on Python 3.12+ with no dependencies (CLI, GitHub Action, and pre-commit hook). Flags broken /d/<uid> links, gridPos overlaps, bad datasources, Light/Dark contrast issues, and optional 390px mobile rules in SARIF 2.1.0. [Source](https://github.com/websanya/grafana-dashboard-linter)

### AI agents and bots

- [drawio-diagrams](https://websanya.github.io/drawio-diagrams/). Agent skill that builds editable .drawio diagrams (C4 architecture, UML sequence, ER from SQL DDL, DFD, workflows, and slides). Routes orthogonal edges without crossings, checks WCAG 1.4.11 contrast, writes native Electron XML with --export-only, and works around the macOS Launch Services crash. Listed in Agentic Awesome Skills. [Source](https://github.com/websanya/drawio-diagrams)
- [slovobot-pro](https://websanya.github.io/slovobot-pro/). Telegram group bot in Rust backed by PostgreSQL 19 (45 commands across seven modules). Tracks chat analytics and reputation, renders quote stickers on CPU, runs daily awards and challenges, and includes per-user privacy controls. [Source](https://github.com/websanya/slovobot-pro)
- [Ironscribe](https://websanya.github.io/ironscribe/). Self-hosted AI Dungeon Master bot in Rust for async D&D 5e campaigns in Telegram groups. Rolls deterministic CSPRNG dice, enforces turn windows with /pause and /resume, stores state in SQLite or PostgreSQL 19, imports Foundry and D&D Beyond sheets, and renders 2D PNG battlemaps. [Source](https://github.com/websanya/ironscribe)
- [station-suite](https://websanya.github.io/station-suite/). Rust services for custom Yandex Station Midi and Lite 2 speakers. Pairs a hardware LED and telemetry daemon (ambient weather and European AQI) with a 10-tool MCP server for RSS digests, Open-Meteo forecasts, and an optional two-way Telegram pager. [Source](https://github.com/websanya/station-suite)
- [tonearm](https://websanya.github.io/tonearm/). Headless Apple Music daemon in Rust that drives official MusicKit JS v3 inside headless Chrome over CDP. Streams live MP3 over HTTP/Icecast (/live.mp3) and exposes a semantic REST/SSE API, a built-in /mcp server, and a ~100 ms /v1/voice webhook. [Source](https://github.com/websanya/tonearm)
- [tg-mtproto-rss](https://websanya.github.io/tg-mtproto-rss/). Read-only Telegram MTProto-to-RSS 2.0 bridge in Rust built on grammers. Exposes public and private channels over loopback HTTP with an encrypted session file, per-channel TTL cache, and Prometheus metrics. [Source](https://github.com/websanya/tg-mtproto-rss)
- [tg-raw](https://github.com/websanya/tg-raw). Zero-unsafe Rust crate that adds Telegram Bot API 9.2 to 10.5 methods on top of teloxide 0.17 over a shared reqwest client. Covers colored and disabled buttons, ephemeral messages, sendMessageDraft streaming, and chat member tags.

## Talks and community

- Regular speaker at FrontendConf, TechLeadConf, and KnowledgeConf. The [TeamLeadConf 2026 talk](https://teamleadconf.ru/moscow/2026/abstracts/11237577) covers moving from TechLead to FDE.
- Co-host of the [uwebdesign](https://uwebdesign.ru/) engineering podcast since 2014, with more than 260 episodes including [#263 on AI-assisted podcast editing](https://uwebdesign.ru/podcast-263-claude-code-denial/).

## After hours

Gaming streams on [uwdgames](https://www.youtube.com/@uwdgames), electric guitar, and fan video projects.
