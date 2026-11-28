---
title: "Change Logs"
description: "Review all release updates, bug fixes, and features added to Razor."
icon: "clock"
"og:image": "/Public/img/razor-banner.png"
"twitter:image": "/Public/img/razor-banner.png"
---

All notable changes to the **Razor** project will be documented in this file to keep you informed of our continuous improvements.

---

## v3.0.1 (Latest)

<Note>
  **Released: November 2026**  
  Major security and feature update introducing the high-end Vanity URL Guard system, standalone GitHub social notification engine, smart music autoplay with Lavalink enhancements, applications wizard redesign, and comprehensive stability hardening across tickets, voice, and AI systems.
</Note>

### ✦ Added
- **Vanity URL Guard System (`/vanityguard`)** — High-end security engine tracking real-time Discord audit logs to instantly roll back stolen or modified server vanity URLs via REST API. Features configurable punishments (`STRIP_ROLES`, `BAN`, `KICK`, `TIMEOUT`, `NONE`), audit channel alerts, trusted role whitelisting, and emergency Server Owner direct messages.
- **GitHub Social Notification Engine (`/github`)** — Standalone multi-repository tracking engine (`/github setup`, `remove`, `list`, `test`) with 60-second batched polling, automatic commit and release announcements, API deduplication, and GitHub rate-limit header monitoring.
- **Smart Music Autoplay & Recommendations** — Dynamic multi-source recommendation engine (Spotify, Last.fm, Deezer, and YouTube Mix) with intelligent loop/episode filtering and artist cooldowns. Automatically queues new tracks when the current queue ends, complete with dynamic progress bars and sleep timer cleanup on player destruction.
- **Application System Role Wizard** — Interactive "Role Buttons 1–5" setup wizard for `/setup-apply` with role-named review buttons, "Role Options" legend, decision logs, and full Owner/Admin review override access.
- **Anti-Scam Category Whitelisting (`/anti-scam whitelist-category`)** — Ability to whitelist entire channel categories to bypass image automod scanning.
- **Owner Command Suite Additions (`/owner`)** — Added `/owner blacklist list & check`, `/owner guild leave & invite`, `/owner send-changelogs`, and modernized guild/context command registration.

### ◈ Changed
- **Menu-Apply Live Panel Synchronization** — Added `applyChannelId`, `panelMessageId`, `embedText`, and 25-option duplicate validation to application schemas so redeploying setup immediately updates existing live panels without broken state.
- **Gemini Vision Scanner Tuning** — Updated Gemini Vision fallback chain and tightened detection confidence threshold to $\ge 0.90$ for heightened precision against crypto scam and phishing images.
- **Enhanced Auto-Delete Engine** — Auto-delete now safely cleans up bot messages and embeds in addition to user messages, while strictly preserving pinned messages.
- **AI Chatbot Token & Performance Upgrades** — Upgraded Gemini 3.x thinking token budget (`maxOutputTokens: 2048`), added 20-second request timeouts, automatic retryable error model fallback chain, `GEMINI_MODEL` environment override, and default presets (`gemini-3.8-flash`).
- **Modernized Canvas Cards & Visuals** — Completely redesigned `/bot` latency card with glass tiles and progress bars; refreshed `/invite` and `/leaderboard` cards with cached background rendering and localized number formatting.
- **Ticket Staff Permission Overhaul** — Implemented universal staff checks (`Server Owner`, `Administrator`, `ManageChannels`, or configured Handler role), preserved `ReadMessageHistory` on close while muting `SendMessages`, prevented public roles from gaining `ViewChannel` on ticket closure, and restored `AttachFiles`/`EmbedLinks` on reopen/unlock/add.

### ✔ Fixed
- **AI Ticket Triage & Summaries** — Upgraded ticket AI to `gemini-3.1-flash-lite` with a resilient multi-model fallback chain, `GEMINI_MODEL` override, and fast heuristic backup.
- **Music Multi-Server & Collector Scoping** — Scoped now-playing button collectors strictly to matching `guildId` and message ID to prevent cross-server interactions; refined DJ/Admin checks and filter UI.
- **Spotify Search Fallback** — Upgraded `/music play` to fall back seamlessly to default YouTube/SoundCloud search if Spotify metadata lookup fails or returns empty.
- **Join-to-Create Permissions** — Added `Speak` and `UseVAD` permission overwrites on trust, unblock, and announce-off actions, plus full channel management permissions on room claim and transfer.
- **Welcome Embed Configuration** — Unlocked embed customization buttons for existing setups and switched to partial `$set` updates to prevent overwriting untouched configurations.
- **Owner Security & Network Hardening** — Removed hardcoded Discord ID bypass in `/owner premium` (now strictly verified against `process.env.DEVELOPER_ID`); configured dual Cloudflare/Google DNS (`1.1.1.1`, `8.8.8.8`) with `ipv4first` in `load.js` and `index.js` for rock-solid Discord and MongoDB Atlas DNS resolution; fixed `/owner restart` status TypeError.

<Info>
  **Audit Summary**: 0 Syntax Errors (All JS Files Checked) • 100% Discord.js v14 Ready • Production Build v3.0.1
</Info>

---

## v3.0.0 (Legacy)

<Note>
  **Released: September 29, 2026** — [BuiltByBit Update #284613](https://builtbybit.com/resources/razor-a-multipurpose-discord-bot.29648/update/284613/)  
  A major modernization release featuring zero deprecation warnings, 4 brand-new core community systems, hardened database concurrency, and automated rate-limit protections.
</Note>

### ✦ Added
- **Announcements Scheduler (`/schedule`)** — Set up one-time or recurring announcements (hourly, daily, weekly, monthly) with custom embeds, target channels, and live previews.
- **Automated Birthday Engine (`/birthday`)** — Automated birthday engine with age calculation, countdown lists, celebratory embeds, and auto 24-hour celebration roles.
- **Voice Metrics & Analytics (`/voicestats`)** — Comprehensive voice metrics (daily, weekly, monthly & all-time) with peak-hour ASCII charts and member leaderboards.
- **7-Day Server Summary (`/activity`)** — 7-day server summary tracking message volume trends, voice hours, net member growth, and top active channels.

### ◈ Changed
- **Atomic Economy Hardening** — Rewrote `coinflip`, `slots`, `blackjack`, `heist`, `rob`, `deposit`, and `give` using atomic MongoDB operations to eliminate coin duplication exploits.
- **Rate-Limit Safety (Anti-429 Protection)** — Added execution delay loops and private confirmation dialogs to mass-moderation commands (`/kickall`, `/mass-unban`).
- **Canvas Image Performance** — Added instant deferred replies on image manipulation commands to stop 3,000ms Discord interaction timeout crashes.
- **Modern Handles & Unified Styling** — Updated tag formatting to support modern Discord usernames and aligned all bot embeds to official Razor Red (`#fe394a`).

### ✔ Fixed
- **Discord.js v14 Deprecation Overhaul** — Updated 21 command modules to remove deprecated `{ fetchReply: true }` options and eliminate console warnings.
- **64-bit Permission Bitmask Logic** — Migrated 32-bit permission checks to 64-bit BigInt bitmasks (`perms & 0x8n`), fixing false denials for server administrators.
- **Data Persistence Bug** — Fixed nested mixed-schema mutations silently failing to save in MongoDB logging setups by utilizing atomic `$set` operations.
- **Memory Leak & Crash Guards** — Fixed Snipe cache memory leak with a 15-minute TTL cleaner, fixed null banner URL crash in utilities, and patched ticket panels against 0-category `RangeError` exceptions.

<Info>
  **Audit Summary**: 309 JS Files Audited • 0 Syntax Errors • 100% Discord.js v14 Ready • Production Build
</Info>

---

## v2.0.9 (Legacy)

<Note>
  Major feature update introducing AI Anti-Scam Automod (Gemini Vision), Unified Mod Case System, Temporary Roles, Component V2 upgrades, User Apps support, and zero-config Pollinations AI image generation.
</Note>

### ✦ Added
- **AI Anti-Scam Automod (`/anti-scam`)** — Gemini Vision-powered image automod system to detect crypto scam, phishing, and fake giveaway images with auto-ban/kick/timeout, logging, and role/channel whitelisting.
- **Unified Mod Case System (`/case`)** — Full moderation case management (`/case view`, `edit`, `history`, `delete`) with atomic auto-incrementing case IDs and automated logging integrated into `/warn`, `/ban`, `/kick`, `/timeout`, `/unban`, and `/untimeout`.
- **Temporary Roles System (`/temprole`)** — Automated temporary role assignment (`/temprole give`, `remove`, `list`) with 60-second background expiry cron, DM notifications, and role hierarchy safety checks.
- **Zero-Config AI Image Generator (`/imagine`)** — Built-in free AI image generation using Pollinations AI with NSFW safety filters and direct image attachments (no API key required).
- **User-Installable Slash Commands (User Apps)** — Support for User Apps on user-facing commands (`/userinfo`, `/bot`, `/help`, `/tools`, `/fun`, `/rank`, `/leaderboard`, `/serverinfo`).
- **Counting Channel Auto-Updater** — Automatic channel topic updater for counting channels with rate-limit queue management.

### ◈ Changed
- **Component V2 Migrations** — Migrated `Autorole`, `Auto-Responder`, and `Counting` setup flows to interactive Discord Component V2 UI containers.
- **Redesigned `/serverinfo`** — Interactive Component V2 button tabs (Overview, Channels & Roles, Features & Emojis, Banner link), modern Discord styling, and User Apps support.
- **Expanded AI Chatbot Knowledge Base** — Added real-time date/time, server stats, channel info, user identity, and full bot feature awareness, plus fixed persona identity.
- **Autorole Web Dashboard Improvements** — Updated autorole dashboard web page and API routes to support Rules Screening, Assignment Delay, Auto-Removal on Leave, and Log Channels.
- **GPU-Accelerated Dashboard Animations** — Added smooth page entry fade and slide-up animations with zero-flash sidebar rendering in `sidebar.js`.
- **Console Logging Overhaul** — Minimalist logging design with colored categories, status icons (✓, 🚀, ⏳, ⚠️, ❌), indented stack trace formatting, and startup summary table.
- **Updated Deprecated Options & Status Config** — Updated deprecated response options to `MessageFlags.Ephemeral` and added configurable bot status rotation in `config.js`.
- **Licensing Security Safeguards** — Enhanced licensing system security and internal verification safeguards.

### ✔ Fixed
- **Leaderboard Sorting** — Fixed leveling and voice leaderboard sorting by Level and Total XP.
- **Voice Rank Position** — Fixed position calculation in `/rank voice`.
- **Logging Panel Timeout** — Fixed timeout error and console log spam in logging system.
- **AI Chatbot Anti-Spam** — Fixed false positives in AI chatbot spam filter.

### ✖ Removed
- **Unused Image API Config** — Removed deprecated `imageGenAPI` (RSN Labs) configuration from `config.js`.

---

## v2.0.8 (Legacy)

<Note>
  This update introduces advanced billing integration via Stripe, a fully featured Developer Admin Control Panel, automated warn decays, server statistics counters, and improved stability through Discord.js sharding.
</Note>

### ✦ Added
- **Developer Admin Panel** — Comprehensive `/admin` control room detailing system diagnostics (RAM usage, WebSocket ping, uptime) and providing remote command reloading.
- **User & Server Blacklists** — Hard blacklist management dashboard to ban users or force the bot to exit specific servers immediately.
- **Dynamic Command & Feature Locking** — Toggles in the admin dashboard to lock specific bot slash commands or dashboard views behind premium subscription plans.
- **Global Broadcast System** — Broadcast custom warning, information, or alert embeds to guild owners or specific system/chat channels directly from the dashboard.
- **Stripe Payments Integration** — Native Stripe checkout sessions and webhooks to automatically generate and grant premium subscription keys to users.
- **Sharded Loader (`load.js`)** — Implemented Discord.js `ShardingManager` for loading the bot stably and preventing startup timeouts on larger setups.
- **Warn Decay Scheduler** — Daily automated warning decay cron job to automatically remove warnings after a configured expiration window.
- **Server Stats Cron** — Optimized background stats counter updating voice channel names representing human members, online status, bot counts, etc., every 5 minutes.

### ◈ Changed
- **Unified Uppercase Environment Variables** — Standardized all config parameters in `.env` to strict uppercase format (e.g. `CLIENT_ID`, `CLIENT_SECRET`, `BOT_TOKEN`, `MONGODB_URL`, `DEVELOPER_ID`, `LICENSE_KEY`).
- **MongoStore Session Storage** — Express dashboard session manager rewritten to store active login sessions in the MongoDB Cluster for cluster-safe persistence.

---

## v2.0.6 (Legacy)

<Note>
  This is a major update focusing on stability, modularity, and introducing new feature systems like the Economy Shop and Web Dashboard extensions.
</Note>

### ✦ Added
- **Logging Search**: Added `/logs search` subcommand to dynamically search through server log history with filters (user, action, category) and pagination.
- **Warn Auto-Punishment**: Enforce automatic timeout, kick, or ban actions when users reach configured warning thresholds.
- **Warn Config**: Detailed `/warnconfig` command added to configure thresholds and decay settings.
- **Role Menus**: Advanced role menus featuring button and dropdown modes accessible via `/reaction-role menu`.
- **Server Stats**: New `/serverstats` command for voice channel counters (members, bots, boosts).
- **Economy Shop**: Full economy system with admin-configurable items, interactive user inventories, and auto-role granting.
- **Enhanced Giveaways**: Added stringent requirements like required roles, enforced voice channels, and booster bonuses.
- **Member Growth Analytics**: Real tracking system with daily database recording and stunning dashboard visualization.
- **Web Dashboard Expansion**: New standalone pages for Join-Ping, Leave handling, and Reaction Roles configuration.

### ◈ Changed
- **Backend Modularity**: Split the monolithic `routes.js` into 19 feature-specific files for unmatched speed.
- **Utilities Structure**: Consolidated the `Utils` folder into `Utilities` for better project organization.
- **Optimized Cooldowns**: Centralized all cooldown logic into a single `CooldownManager` instance to prevent memory leaks.
- **API Security**: Implemented strict rate limiting and global input sanitization across the Dashboard API.

---

## v1.0.1 (Legacy)

<Tip>
  This update introduced our very first interaction structures.
</Tip>

### ✦ Added
- **Economy System Framework**: Initial foundation for currency.
- **Commands**: Rolled out the core economy suite: `/beg`, `/daily`, `/deposit`, `/economy`, `/leaderboard`, `/rank`, `/reset`, `/withdrawl`.

---

## v1.0.0 (Legacy)

- **Initial Release**: The grand launch of the Razor All-in-One Discord Bot.
