## Alexander Goncharov

Deputy CTO at Usetech, Forward Deployed Engineer.

I have been designing and shipping software across backend, frontend, and infrastructure, and leading engineering teams for over 15 years. My day job covers system architecture, production code, client negotiations, technical pre-sales, and practical AI-assisted delivery. Most of that work comes down to knowing where agents save time, where a human has to check the output, and how to agree on acceptance criteria before writing code.

Most of my enterprise work lives in private corporate repositories. GitHub is where I keep personal tools and open-source projects.

## Open source

Everything below is grouped the same way as my project hub at [websanya.github.io](https://websanya.github.io/). My personal site is [websanya.ru](https://websanya.ru/).

### muOS handhelds

- [NeoRetro for muOS](https://websanya.github.io/muos-neoretro/). Dark and Light theme pair for muOS (MustardOS) 2606.0 Andromeda with separate native layouts across five handheld resolutions (640x480 to 1280x720), horizontal Explore carousel, opaque in-game HUD overlays, and an optional Companion pack installed without SSH. [Source](https://github.com/websanya/muos-neoretro)
- [muos-observer](https://websanya.github.io/muos-observer/). Self-hosted playtime tracker for muOS Andromeda handhelds, written in Go with SQLite. Renders shareable 1080x1350 summary cards, syncs RetroAchievements, and measures overnight battery drain in sleep mode. Exports to Prometheus, Grafana, Zabbix, and Loki without microSD writes. [Source](https://github.com/websanya/muos-observer)
- [muos-theme-lint](https://github.com/websanya/muos-theme-lint). Static validator and PlutoSVG glyph compatibility linter for muOS themes. Ships as a Python CLI and a GitHub Action with no runtime dependencies.
- [muos-device-lab](https://github.com/websanya/muos-device-lab). Dependency-free remote E2E QA harness on Python 3.12+ for muOS handhelds over SSH. Drives input via evemu-event and captures screens via screen.sh. Verified on Anbernic RG40XX H.

### macOS and system tools

- [throne-sentinel](https://websanya.github.io/throne-sentinel/). Fail-closed PF firewall guard for macOS that blocks network traffic on failure, with a menu-bar controller, localhost Battle-Card UI, CLI, and SHA-256 verified release updater for Throne headless. Written in Rust, no Electron. [Source](https://github.com/websanya/throne-sentinel)
- [homebrew-tap](https://github.com/websanya/homebrew-tap). Homebrew tap for my tools. For now it ships only throne-sentinel (brew install websanya/tap/throne-sentinel).
- [backup-proof](https://websanya.github.io/backup-proof/). Zero-dependency Python 3.12+ CLI that verifies Restic snapshot freshness, checks required files inside the latest snapshot, and flags local config drift. Outputs JSON, Prometheus textfile metrics, and no-redirect Healthchecks pings. [Source](https://github.com/websanya/backup-proof)
- [fleet-vpn-telemetry](https://websanya.github.io/fleet-vpn-telemetry/). Zero-dependency Python 3.12+ collector normalizing per-client VPN telemetry across WireGuard, AmneziaWG, Xray/VLESS, and TrustTunnel with direct/relay path separation, JSON, Zabbix LLD, and Prometheus textfile outputs. [Source](https://github.com/websanya/fleet-vpn-telemetry)
- [grafana-dashboard-linter](https://websanya.github.io/grafana-dashboard-linter/). Zero-dependency Python 3.12+ static linter, GitHub Action, and pre-commit hook for Grafana dashboard JSON files. Catches broken /d/<uid> links, gridPos overlaps, datasource issues, Light/Dark contrast hazards, and opt-in 390px mobile rules with SARIF 2.1.0 output. [Source](https://github.com/websanya/grafana-dashboard-linter)

### AI agents and bots

- [drawio-diagrams](https://websanya.github.io/drawio-diagrams/). Agent skill for building editable .drawio diagrams: architecture, DFD, UML sequence, workflow, and slide decks. Non-crossing orthogonal routing, native Electron XML, --export-only edit preservation, and a fix for the macOS Launch Services crash. Included in Agentic Awesome Skills. [Source](https://github.com/websanya/drawio-diagrams)
- [slovobot-pro](https://websanya.github.io/slovobot-pro/). Telegram group bot written in Rust on PostgreSQL 19. 45 commands across seven modules covering analytics, reputation, quote stickers rendered on CPU, daily awards, challenges, and privacy controls. [Source](https://github.com/websanya/slovobot-pro)
- [Ironscribe](https://websanya.github.io/ironscribe/). Self-hosted AI Dungeon Master bot in Rust for async D&D 5e games in Telegram chats. Deterministic CSPRNG dice, clear turn windows with /pause and /resume, SQLite or PostgreSQL 19 storage, Foundry and D&D Beyond JSON import, and 2D PNG battlemaps. [Source](https://github.com/websanya/ironscribe)
- [station-suite](https://websanya.github.io/station-suite/). Rust workspace for custom smart speakers: a hardware LED and telemetry daemon for Yandex Station Midi and Lite 2 with ambient weather and European AQI cycling, plus a 10-tool companion MCP server with RSS digests, Open-Meteo forecasts, and an optional two-way Telegram pager. [Source](https://github.com/websanya/station-suite)
- [tg-mtproto-rss](https://websanya.github.io/tg-mtproto-rss/). Read-only Telegram MTProto-to-RSS 2.0 bridge written in Rust on grammers. Serves public and private channels over loopback HTTP with an encrypted session file, per-channel TTL cache, and Prometheus metrics. [Source](https://github.com/websanya/tg-mtproto-rss)

## Talks and community

- Regular speaker at FrontendConf, TechLeadConf, and KnowledgeConf. The [TeamLeadConf 2026 talk](https://teamleadconf.ru/moscow/2026/abstracts/11237577) covers moving from TechLead to FDE.
- Co-host of the [uwebdesign](https://uwebdesign.ru/) engineering podcast since 2014, with more than 260 episodes including [#263 on AI-assisted podcast editing](https://uwebdesign.ru/podcast-263-claude-code-denial/).

## After hours

Gaming streams on [uwdgames](https://www.youtube.com/@uwdgames), electric guitar, and fan video projects.
