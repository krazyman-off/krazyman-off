<!-- KrazyDev GitHub profile · artwork authored in assets/ (header & footer, light + dark) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-light.svg" alt="KrazyDev — KrazyMan_off (Sasha): Rust, systems engineering, cybersecurity, isolation and Minecraft infrastructure." width="100%">
</picture>

<p align="center">
  <a href="https://krazyman-off.github.io/krazydev-portfolio/">Portfolio</a> ·
  <a href="https://krazyman-off.github.io/krazydev-portfolio/projets.html">Projects</a> ·
  <a href="https://krazyman-off.github.io/krazydev-portfolio/skills.html">Stack</a> ·
  <a href="https://krazyman-off.github.io/krazydev-portfolio/servers.html">Game servers</a> ·
  <a href="https://krypton-rs.pages.dev">Krypton</a> ·
  <a href="https://discord.gg/45Dc3UZ726">Discord</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-Systems%20Engineering-CE6B35?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Python-Bots%20%26%20Automation-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Java%2017-Paper%20%2F%20Velocity-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Security-Isolation%20%26%20Anti--abuse-8B5CF6?style=flat-square&logo=shield&logoColor=white" alt="Security">
  <img src="https://img.shields.io/badge/Cryptography-AES%20%2F%20HMAC%20%2F%20PQC-0EA5E9?style=flat-square&logo=letsencrypt&logoColor=white" alt="Cryptography">
  <img src="https://img.shields.io/badge/Post--Quantum-ML--KEM%20%2F%20ML--DSA-0F766E?style=flat-square&logo=rust&logoColor=white" alt="Post-quantum cryptography">
</p>

I'm **KrazyMan_off** — **KrazyDev**, or just **Sasha**. For three years I've been shipping and then attacking my own systems: Rust services, Python bots, Java plugins, Windows sandboxes, post-quantum cryptography and the hosting that keeps all of it alive. I build software from the ground up, isolate it properly, and assume someone will try to break it on a Sunday at 4am.

What I care about: **real isolation over declared isolation**, cryptography that is justified primitive by primitive, and infrastructure that keeps serving while it is being flooded.&nbsp;♡

<p align="center">⌁ ─── ✦ ─── ⌁</p>

### 🧸 systems i've shipped ‧₊˚

<table>
<tr>
<td width="50%" valign="top">

🛡️ **Krazy Studio Bot — Krazy Ops** *(private)*<br>
The flagship: one Discord bot replacing six badly wired ones. Tickets V2 with panels, threads and HTML transcripts, anti-raid with join-flood and mass-ban detection, temp voice channels, 20-option polls, automod, per-channel logs, levels, economy and forensic snapshots. 12 cogs, two SQLite WAL databases so charts never lock production.

</td>
<td width="50%" valign="top">

⛏️ **[Krazy MC](https://krazyman-off.github.io/krazydev-portfolio/servers.html)**<br>
A Minecraft Java 1.21.10 server in beta: SMP with clans and hot/cold survival mechanics, minigames (BedWars in development), protected zones and seasonal maps. Every connection passes through a Rust proxy fully isolated from the backends, with a home-grown anti-cheat that was stress-tested instead of trusted.

</td>
</tr>
<tr>
<td width="50%" valign="top">

☁️ **[Kryum](https://kryum.pages.dev)**<br>
Discord bot hosting done properly: one server per Discord account, Python 3.11–3.13 or Node.js 20–24, deployed as a ZIP or file by file. Each server runs in its own Windows AppContainer with a dedicated SID, a Job Object for CPU/RAM/disk and ACLs limited to its folder. Free weekly renewal, no card required.

</td>
<td width="50%" valign="top">

📡 **[Krazy Scope](https://krazy-scope.pages.dev)**<br>
One console for Discord bots, shards and websites: live heartbeats, latency, guild counts, TLS certificate checks, incidents, alert roles and DM notifications. Uptime aggregated over 24h, 7, 30 and 90 days, plus public status pages. If it goes down, you know before your users do.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🦀 **Krazy NetWork Paquets**<br>
A Rust TUI packet monitor for Windows, built on Npcap and ratatui at 60 FPS. Hand-written OSI parsing from Ethernet to DNS, a 30k packet ring buffer, live protocol filters, and fingerprint detection for MAC, HWID, GUID, bearer tokens, API keys, JWTs and base64 blobs. Elevation is enforced by the embedded manifest.

</td>
<td width="50%" valign="top">

🧩 **[KM-Plugins](https://github.com/krazyman-off/KM-Plugins)**<br>
A coherent Minecraft suite instead of twenty incompatible plugins: authentication, permissions, anti-bot, anti-cheat, moderation, survival, performance and security auditing. Paper, Folia, Purpur, Pufferfish, Spigot and Leaf backends, Velocity, BungeeCord and Waterfall proxies. Every module talks to the others, and every one is free.

</td>
</tr>
</table>

> My answer to a minor inconvenience is apparently to build an entire service about it.

### 🛰️ krypton-rs — post-quantum cryptography, measured ‧₊˚

<table>
<tr>
<td width="50%" valign="top">

🔐 **KRYPTON engine**<br>
A Rust cryptography library (`krypton-rs`, library `krypton`, proprietary license, `publish = false`) built on the SOVEREIGN-* suite: a 1024-bit ARX permutation (16 words, 24 rounds, constants derived from π), a 512-bit-capacity sponge with 256/512-bit hash and XOF, a duplex AEAD with a 256-bit tag, a memory-hard KDF, a password-encrypted keystore (`SOVIKEYS1`), key-file mode and the `SOVIDATA` v2 container shared by Rust, CLI and Python.

</td>
<td width="50%" valign="top">

🛰️ **Post-quantum layer**<br>
ML-KEM-1024 (FIPS 203, category 5) and the hybrid `SOVIKEM2` — X25519 + ML-KEM-1024 combined through HKDF-SHA256, with low-order point rejection. Stateless ML-DSA-65 and ML-DSA-87 (FIPS 204) signatures are recommended over the stateful Winternitz + Merkle scheme. Public-key envelopes via `SOVIKEM1` / `SOVIKEY1`. Argon2id (RFC 9106) is the default KDF; RSA exists only behind `rsa-compat` and never on the default path.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🧰 **Four interfaces, one format**<br>
Rust high-level API (`encrypt_file`, `decrypt_file`, `hash_bytes`, `sign`, `verify`), C ABI (`krypton.dll` / `libkrypton.so` / `libkrypton.dylib` plus `include/krypton.h`), Python bindings (`ctypes` wrapper and high-level facade), and the `krypton` CLI covering files, keys, keystore, hashing, AEAD, KEM, RSA and signatures.

</td>
<td width="50%" valign="top">

📦 **[krypton-rs on PyPI](https://pypi.org/project/krypton-rs/)**<br>
v0.8.7 (2026-12-18), Python ≥ 3.10: `krypton install` / `uninstall` / `update`, a versioned install guard rail, encrypted embedded VM host payload (`KVMX1`), memory hardening (VirtualLock / mlock, dump exclusion, zeroization) and a password-free local flow built on ChaCha20-Poly1305, ML-KEM-768 and HMAC-SHA3-256, with ML-DSA-65 optional.

</td>
</tr>
<tr>
<td width="50%" valign="top">

⚡ **Service & site**<br>
A Cloudflare Pages Function (`/krypton-api`) executes the Rust library as WebAssembly — a 32,531-byte `krypton.wasm` whose SHA-256 is verified against the deploy, covered by 35 offline tests. [krypton-rs.pages.dev](https://krypton-rs.pages.dev) ships strict CSP, HSTS, COOP/CORP and `X-Frame-Options: DENY`.

</td>
<td width="50%" valign="top">

🧱 **Krypton VM (P5)**<br>
`kvm-core`: ISA, assembler, bounded interpreter, AEAD blocks, per-build handler variants, bounded compiled-block cache — no executable pages and no JIT. `kvm-format`: license `KLIC1`, package `KPKG1`, module `KMOD1`, revocation `KREV1`. `kvm-host`: native host with state sealed by TPM 2.0 or DPAPI. `kvm-factory` assembles `.kasm` and watermarks builds.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🧪 **Evidence, not marketing**<br>
212 Rust tests by default (217 with `rsa-compat`, 219 with `vetted-aead`, 166 without defaults), 284 Python tests, 39/39 adversarial scripts green (fuzzing, bounds, FFI, keystore races, rollback forgery, Winternitz forgery, nonce reuse, hostile archives), NIST SP 800-22 at 109/110 (99.1 %), avalanche 50.00 % over 10⁶ trials, diffusion complete at 4 rounds — and 44 defects found and fixed along the way, logged in `docs/ERRATA.md` and the audit reports.

</td>
<td width="50%" valign="top">

⚠️ **Honest limits**<br>
It is a research prototype: not independently audited, not FIPS / ANSSI / CC certified, with no formal IND-CCA2 or EUF-CMA proof. Real data should use audited primitives — AES-GCM or ChaCha20-Poly1305, SHA-3, Argon2id, ML-KEM, ML-DSA. RSA is not post-quantum. The stateful signature needs an external anchor. The site says it first: *« incassable » ne peut être promis par personne* — and this README says it too.

</td>
</tr>
</table>

> Not audited, not certified — measured, documented, and honest about exactly where the guarantees stop.

### 🧩 the km-plugins suite ‧₊˚

<table>
<tr>
<td width="50%" valign="top">

🛡️ **KM-AC / KMAC** — *anti-cheat, proxy-first*<br>
138 checks over a GrimAC-derived core with an advanced prediction engine, deployed as `KMACV` on Velocity plus a Paper/Folia backend. Packet-level analysis via PacketEvents 2.0, coverage from 1.8 to 26.2 clients, progressive setbacks and decaying violation advantage.

</td>
<td width="50%" valign="top">

🧪 **KM-RiotOps** — *security & resilience engine*<br>
Finds weaknesses before an attacker does. Risk-graph reasoning (command → permission → state → amplification), specialised agents running in parallel, controlled fuzzing with CPU/RAM budgets and emergency stop, reports in console, JSON and HTML.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🤖 **KM-AntiBots** — *anti-bot on a raw IP*<br>
Replaces Cloudflare where there is no domain to hide behind. Inspects the native Minecraft handshake, scores 1 (human) to 99 (bot) from VPN, hosting and country signals, then applies a 5-second challenge with a 30-minute pass and persistent lists.

</td>
<td width="50%" valign="top">

🔑 **KM-Login** — *authentication that resists brute force*<br>
Premium and offline auth with Mojang session verification, anti brute-force, persistent sessions and a modular loader. It also detects VPNs and duplicate accounts for the network, and ships a working Velocity 1.1.0-DEV build.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🎚️ **KM-Perms** — *one permission model for the whole network*<br>
Grades defined once, inherited everywhere: proxy and backends read the same source, and those grades surface inside KM-TAB without a second config.

</td>
<td width="50%" valign="top">

⚖️ **KM-Moderations** — *sanctions that follow the player*<br>
Warn, mute, kick, ban and tempban announced across every server of the network, with a bridge available for Paper, Folia, Leaf, Pufferfish, Purpur and Spigot.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🚧 **KM-Maintenance** — *smart multi-server maintenance*<br>
Puts a network into maintenance without locking out staff, with per-server messages and a proxy-side gate that keeps the queue clean.

</td>
<td width="50%" valign="top">

📋 **KM-TAB** — *tablist that stays readable*<br>
Header, footer and player list driven by the same grades as KM-Perms, with live updates and no flicker when the network is busy.

</td>
</tr>
<tr>
<td width="50%" valign="top">

⚡ **KrazyMan Perf** — *performance work, measured*<br>
Server-side tuning aimed at tick time and memory churn: fewer allocations on hot paths, evidence before optimisation, no placebo flags.

</td>
<td width="50%" valign="top">

💬 **KM-MOTD** — *the first frame players see*<br>
MOTD rendering with gradients and live counters, built for Bukkit and Velocity so the proxy and the backend never disagree.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🌱 **KM-Survival** — *survival mechanics with depth*<br>
Clans, protection and custom gameplay systems for the SMP, including the hot and cold handling that runs on Krazy MC.

</td>
<td width="50%" valign="top">

🧬 **KM-Urix** — *prototype*<br>
An experimental module kept in the suite while it is being designed. Downloads stay disabled until it earns its place.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🔧 **KM-Bootloader** — *the piece nobody sees*<br>
A small loader that prepares the runtime before the modules start, so updates and module swaps do not require a manual rebuild of the server.

</td>
<td width="50%" valign="top">

📦 **Builds & downloads**<br>
Every stable and DEV jar, per proxy version (Velocity 3.0.1 → 3.4.0) and per server flavour (Paper 1.26.2 and friends), is published from the portfolio. Free, no paywall, no account.

</td>
</tr>
</table>

### 🔐 security & isolation, proven ‧₊˚

<table>
<tr>
<td width="50%" valign="top">

🧂 **Kryum console cryptography**<br>
Every console line is encrypted before it reaches the database: AES-256-CBC with a random 16-byte IV per line, HMAC-SHA256 in encrypt-then-MAC, and two independent subkeys derived with HKDF-SHA256 so encryption and integrity never share key material. The MAC is verified before any decryption, so padding oracles have nothing to observe.

</td>
<td width="50%" valign="top">

🧱 **Windows isolation that fails closed**<br>
Each Kryum server gets an AppContainer with its own SID, a Job Object enforcing 25% of a core, 256 MiB of RAM and 32 MiB/s of I/O, and ACLs scoped to its directory. Loopback is blocked, so the control channel is unreachable. If the sandbox fails to initialise, the server does not start — there is no fallback.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🔐 **KRAZYCRYPT**<br>
Local hybrid encryption tooling: per-file random AES-256 + HMAC-SHA256 keys wrapped in RSA-2048-OAEP, with HMAC and SHA-256 verification on decrypt. It documents its own limits honestly — OAEP-SHA1 for the envelope, and a private key in a chat is a compromised key.

</td>
<td width="50%" valign="top">

🔭 **Post-quantum cryptography**<br>
Studying what actually changes when the adversary has a quantum computer: key exchange and signatures first, and which classical primitives still hold once they do. The rule stays the same — justify each primitive, document the trade-off, never call it "better" without a threat model.

</td>
</tr>
<tr>
<td width="50%" valign="top">

🕸️ **Anti-DDoS at the edge of the game**<br>
A Rust proxy sits in front of Krazy MC so the real infrastructure is never exposed. Connections are logged for abuse patterns, forged premium identities are rejected, duplicate accounts are banned at the proxy, and VPNs are caught by KM-Login before they reach a minigame.

</td>
<td width="50%" valign="top">

🧨 **Abuse prevention by default**<br>
Rate limiting, connection-level anti-flood, Turnstile or local proof-of-work captchas, VPN and hosting refusal, and per-account quotas. Protection is enforced by the node, not just displayed by the website.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### 🌷 building now ‧₊˚

- 🦀 **KM-Motor Games** — a 100% Rust Minecraft proxy and custom engine. Packet-level work: modern forwarding, config-phase packet mapping, per-version registry data and a three-tier plugin chain with microsecond budgets.
- 🟥 **Spirit Battlegrounds** — a Roblox battlegrounds game: combat and ability systems, server-authoritative sessions, anti-cheat on the server side.
- 🐺 **Black Watchdog — BRM5** — a branding and esports project around Blackhawk Rescue Mission 5.
- 🧠 **KrazyMan AI** — local model experiments, CPU backends and resource limits, Rust-first.
- 🛰️ **Krypton — independent review** — engine audited internally (44 defects fixed); audit and cryptanalysis packages are ready for an external cryptanalyst. Structural cryptanalysis of the permutation beyond reduced-round Z3 variants is still open.
- 🪨 **Krazy MC Bedrock** — Bedrock compatibility with minigames rebalanced so controller players are not advantaged or punished.

</td>
<td width="50%" valign="top">

### ✨ now playing ‧₊˚

<!-- START:ACTIVITY -->
- 🧱 Latest releases: **Krypton 0.8.7** on PyPI (2026-12-18), **KM-RiotOps 2.0.0-DEV** with its Velocity telemetry probe, **KM-Login 1.1.0-DEV**, **KM-AntiBots 1.0.0-DEV**.
- 🛰️ Live right now: **Kryum** (Discord bot hosting), **Krazy Scope** (uptime and incidents), **krypton-rs.pages.dev** (Krypton docs and WASM service), **Krazy MC** (Java 1.21.10, beta).
- 🧪 Currently breaking: my own anti-cheat and my own permutation, on purpose, with fuzzing budgets.
<!-- END:ACTIVITY -->

</td>
</tr>
</table>

### 🧠 my toolbox ‧₊˚

- 🦀 **Systems** — Rust, C, C++, Tokio, Axum, Tower, tracing, custom binary protocol parsing.
- 🐍 **Backend & bots** — Python 3.13, discord.py 2.7, aiohttp, asyncio, task supervision.
- ☕ **Minecraft** — Java 17, Paper, Folia, Purpur, Pufferfish, Spigot, Leaf, Velocity, BungeeCord, Waterfall, PacketEvents, Maven, Gradle.
- 🌐 **Web** — JavaScript, TypeScript, HTML, CSS, vanilla canvas, Vite, Cloudflare Pages and Workers.
- 🗄️ **Data** — SQLite in WAL mode, SQL, dual-database designs, Matplotlib for reports.
- 🔐 **Cryptography** — AES-256-CBC and GCM, HMAC-SHA256, HKDF, Argon2id, XChaCha20-Poly1305, RSA-OAEP, ML-KEM-1024, hybrid X25519 + ML-KEM (`SOVIKEM2`), ML-DSA-65/87, duplex AEAD, sponge and ARX permutation design, constant-time code, encrypt-then-MAC, key separation.
- 🧱 **Isolation & infra** — Windows AppContainer, Job Objects, ACLs, Docker, Cloudflare, GitHub Actions, HSTS and CSP hardening.
- 🛠️ **Security tooling** — Burp, Nmap, Wireshark, Npcap, threat modelling, rate limiting, forensic snapshots.

### 🌿 outside the terminal ‧₊˚

Minecraft and Roblox, packet captures at 2am, local AI, infrastructure diagrams, UI experiments, anime, and the quiet satisfaction of watching a stress test finally fail where it should.

<details>
<summary>📊 stats &amp; by the numbers</summary>

**By the numbers** — public GitHub cards only see public repositories, so here is the rest:

| Metric | Value |
|---|---|
| Shipping since | 2023 — 2026 (3 years) |
| Flagship bot | Krazy Studio Bot / Krazy Ops — 12 cogs, 60k+ lines, 2 SQLite WAL databases |
| Minecraft suite | 12 KM-Plugins modules + KM-Bootloader |
| Krypton engine | 212 Rust tests · 284 Python tests · 39/39 adversarial scripts · 44 defects found and fixed |
| Krypton quality study | NIST SP 800-22: 109/110 (99.1 %) · avalanche 50.00 % over 10⁶ trials |
| Published package | `krypton-rs` 0.8.7 on PyPI (2026-12-18) |
| Live on the web | Portfolio · Kryum · Krazy Scope · krypton-rs.pages.dev |

**Public GitHub cards** — third-party service; Rust, Python and Java work lives mostly in private repositories, so these numbers under-report the real work:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api?username=krazyman-off&amp;show_icons=true&amp;theme=dark&amp;bg_color=0d0d11&amp;title_color=ef4444&amp;text_color=e4e4e7&amp;icon_color=ef4444&amp;border_color=26262d&amp;hide_border=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-eight-theta.vercel.app/api?username=krazyman-off&amp;show_icons=true&amp;theme=default&amp;bg_color=ffffff&amp;title_color=b91c1c&amp;text_color=18181b&amp;icon_color=b91c1c&amp;border_color=e4e4e7&amp;hide_border=true">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api?username=krazyman-off&amp;show_icons=true&amp;hide_border=true" alt="KrazyMan_off GitHub statistics (third-party service, public repositories only)">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=krazyman-off&amp;layout=compact&amp;langs_count=6&amp;theme=dark&amp;bg_color=0d0d11&amp;title_color=ef4444&amp;text_color=e4e4e7&amp;border_color=26262d&amp;hide_border=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=krazyman-off&amp;layout=compact&amp;langs_count=6&amp;theme=default&amp;bg_color=ffffff&amp;title_color=b91c1c&amp;text_color=18181b&amp;border_color=e4e4e7&amp;hide_border=true">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=krazyman-off&amp;layout=compact&amp;hide_border=true" alt="KrazyMan_off top languages on public repositories (third-party service)">
</picture>
</details>

<p align="center">
  <a href="https://krazyman-off.github.io/krazydev-portfolio/">Portfolio</a> ·
  <a href="https://krazyman-off.github.io/krazydev-portfolio/projets.html">All projects</a> ·
  <a href="https://discord.gg/45Dc3UZ726">Discord community</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
  <img src="./assets/footer-dark.svg" alt="KrazyDev — Build it. Break it. Prove it holds." width="100%">
</picture>
