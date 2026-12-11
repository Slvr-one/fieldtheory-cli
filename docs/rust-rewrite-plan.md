# `xmarks` — Rust Rewrite of Field Theory X Bookmarks & Atlas Integration Plan

**Status:** Decisions locked; ready for Phase 0 repo scaffold (`Slvr-one/xmarks`)
**Target repo & binary:** Fresh personal repo `Slvr-one/xmarks`, binary name `xmarks` (keep `Slvr-one/fieldtheory-cli` untouched as TypeScript reference)
**Upstream reference:** [`afar1/fieldtheory-cli`](https://github.com/afar1/fieldtheory-cli) `v1.3.22` (MIT; last functional commit `2026-06-15`, last repo commit `2026-09-05`)
**Live local store:** `~/.fieldtheory/bookmarks/` (`bookmarks.db` = 1,246 rows / 436 article bodies / 308 classifications; `bookmarks.jsonl` = 916 records; `media/` = 1,290+ assets)

---

## 1. Why Rewrite (and What Gets Deleted)

The TypeScript repo is **19,773 LOC**, of which **~14,500 LOC** is unused Field Theory desktop-app surface (Library, Commands, Scratchpad, Ideas/Possible/Adjacent wizard, Codex context, LLM wiki compiler). The actual X-bookmarks engine is **~5,200 LOC across 7 files** with 4 trivial runtime dependencies (`commander`, `dotenv`, `sql.js-fts5`, `undici`):

| TS module | LOC | Role |
|---|---:|---|
| `src/graphql-bookmarks.ts` | 2,073 | GraphQL bookmark sync, `--gaps` article/note_tweet backfill, folders |
| `src/bookmarks-db.ts` | 1,238 | SQLite + FTS5 via WASM `sql.js-fts5` |
| `src/bookmark-media.ts` | 528 | Post media & avatar downloader + `media-manifest.json` |
| `src/chrome-cookies.ts` | 511 | Chromium cookie DB + macOS Keychain AES-128-CBC decryption |
| `src/bookmarks.ts` | 298 | JSONL cache read/write |
| `src/bookmark-enrich.ts` | 290 | External article/link fetch + `t.co` expansion |
| `src/firefox-cookies.ts` | 285 | Firefox `profiles.ini` + `cookies.sqlite` reader |

### Concrete defects in `ft 1.3.22` observed on this machine

1. **Split-brain persistence (`bookmarks.jsonl` vs `bookmarks.db`):**
   - `article_title`, `article_text` (436 backfilled X Articles), and `primary_domain`/`domains`/`primary_category`/`categories` (308 Atlas classifications) live **only** in `bookmarks.db`. Any rebuild from `bookmarks.jsonl` wipes them.
   - Conversely, `sortIndex` (X's bookmark-timeline cursor — the only save-order signal since `bookmarkedAt` is null under GraphQL) lives **only** in `bookmarks.jsonl` (`bookmarks.db` has no `sort_index` column). Navada's `make_batches.py` has to join both files at runtime.
   - `bookmarks.db` currently has **1,246 rows** vs **916 records** in `bookmarks.jsonl` because the two stores drift over incremental runs and un-bookmarks.
2. **WASM SQLite (`sql.js-fts5`) + Node/fnm overhead:** loads the full SQLite DB into JS memory and rewrites the entire file per write, on top of Node startup latency.
3. **Broken browser & profile discovery:**
   - Chromium backend defaults to `Default` (`dist/config.js:34`), failing on **Dia** (profiles live under `Profile 1..5`; `.x.com` cookies are in `Profile 2` and `Profile 3`).
   - `detectBrowser()` scans `chrome → chromium → brave → ... → dia`, picking Brave before Dia even when Brave isn't used for X.
   - `firefox-cookies.ts` uses `existsSync(profiles.ini)`, which swallows macOS TCC `EPERM` (`com.apple.macl`) as `false` and prints the misleading `"Firefox profiles.ini not found"`.
4. **Hardcoded X GraphQL query IDs:** `Bookmarks`, `TweetResultByRestId`, `BookmarkFoldersSlice`, and `BookmarkFolderTimeline` hashes are hardcoded constants that break whenever X rotates its web bundle.
5. **No un-bookmark reconciliation:** `ft sync` is strictly additive; un-bookmarked posts remain in the DB and orphan assets accumulate in `media/` + `media-manifest.json`.
6. **External glue required for Atlas & agents:** SlvrPeak needs a separate Go exporter (`atlas-reference-export.go`) + manual QMD commands; agents have no read-only MCP tool surface over the local store.

---

## 2. Scope & Non-Goals

### In scope
- Fast, single-binary Rust CLI (native `rusqlite` bundled + FTS5, WAL mode).
- Full browser-session sync (`dia`, `firefox`, `chrome`, `brave`, `chromium`, `edge`, plus `--cookies`) with profile auto-discovery and clear macOS Keychain/TCC diagnostics (`doctor`).
- Incremental sync, full crawl, `--gaps` (X Articles, truncated `note_tweet`, quoted tweets), `--folders`, soft-tombstone `--prune`, and **opt-in** bounded media downloads (images + videos only when `--media` is passed on `sync`, or via `xmarks media fetch`).
- SQLite as single canonical store + lossless JSONL backup/restore + one-shot migration from existing `~/.fieldtheory/bookmarks/`.
- First-class integrations for **dotfiles**, **SlvrPeak Atlas (Markdown + QMD)**, **Navada Atlas (batches + durable classifications + media)**, and a **read-only MCP server**.

### Explicit non-goals (dropped permanently)
- Field Theory macOS desktop app integration (`app`, `open`, `panel`, `tab`, `reveal`, `current`).
- Library, Commands, Scratchpad, wiki links/backlinks (`ls`, `tree`, `cat`, `new`, `append`, `note`).
- Ideas / Possible / Adjacent 2×2 wizard, seeds, frames, nightly jobs.
- Inline LLM classification (`classify`, `classify-domains`, `wiki`, `ask`) — Atlas owns curation and classification; this tool stores and queries classifications cleanly without bundling an LLM runner.
- Write actions to X (posting, un-bookmarking, muting, blocking). Read-only against X always.

---

## 3. Target Architecture & Crate Layout

Single binary crate (with internal library module `src/lib.rs` for integration testing). Boring, standard crates only:

| Concern | Crate(s) | Notes |
|---|---|---|
| CLI | `clap` (derive) | Compatible subcommands & `--json` output |
| Storage + FTS5 | `rusqlite` (`bundled`, `functions`) | Native WAL SQLite + `fts5` + `json1`, zero runtime deps |
| HTTP / GraphQL | `reqwest` (`rustls-tls`, `json`, `gzip`, `brotli`) + `tokio` | Concurrent media downloads + rate-limit backoff |
| Serialization | `serde`, `serde_json` | Deterministic JSON / JSONL |
| Cookie crypto | `aes`, `cbc`, `pbkdf2`, `sha1`, `hmac` | Standard Chromium v10/v11 AES-128-CBC + DB v24 32-byte host-hash strip |
| macOS Keychain | `security-framework` (fallback `security` CLI) | Direct Keychain API with actionable error reporting |
| Config / env | `dotenvy` | Loads `~/.fieldtheory/bookmarks/.env.local` → `.env` → env → flags |
| MCP server | `rmcp` (or thin JSON-RPC 2.0 over stdio) | Read-only query tools against SQLite only |

### Module tree

```text
src/
├── main.rs                  # Entrypoint, exit codes, JSON/human output framing
├── cli.rs                   # clap command tree
├── config.rs                # Data dir resolution, .env.local/.env, FT_* env vars
├── doctor.rs                # Non-mutating browser/Keychain/TCC/DB health checks
├── cookies/
│   ├── mod.rs               # Unified cookie resolver (CLI -> env -> browser auto)
│   ├── browsers.rs          # Browser registry (dia, firefox, chrome, brave, ...)
│   ├── chromium.rs          # Local State profile scan + Cookies DB + AES decrypt
│   └── firefox.rs           # profiles.ini + WAL snapshot + cookies.sqlite + EPERM check
├── x/
│   ├── mod.rs
│   ├── query_ids.rs         # Bundled defaults + dynamic scrape/cache from X main.<hash>.js
│   ├── graphql.rs           # Bookmarks, TweetResultByRestId, Folders, syndication fallback
│   ├── parser.rs            # Timeline entry -> canonical Bookmark (incl. note_tweet & X Articles)
│   ├── sync.rs              # Incremental, --rebuild, --gaps, --folders, --prune
│   └── media.rs             # Bounded concurrent asset fetch + orphan detection
├── store/
│   ├── mod.rs
│   ├── schema.sql           # Canonical SQLite schema + FTS5 triggers + migrations
│   ├── db.rs                # Upserts, FTS5 search, filters, stats, classification writeback
│   ├── migrate_legacy.rs    # One-shot importer from legacy ft bookmarks.db + jsonl + manifest
│   └── backup.rs            # Lossless JSONL snapshot export & restore
├── export/
│   ├── mod.rs
│   ├── markdown.rs          # Deterministic <tweet-id>.md for SlvrPeak Atlas / QMD
│   └── batches.rs           # sort_index-ordered mining slices for Navada Atlas
└── mcp.rs                   # Read-only stdio MCP server (search/get/list/stats)
```

---

## 4. Canonical Storage Schema (Fixing Split-Brain)

Default root remains **`~/.fieldtheory/bookmarks/`** (overridable via `FT_DATA_DIR`), so existing dotfiles and scripts keep working.

### Key schema upgrades over `ft 1.3.22`

1. **`bookmarks` table** preserves existing column names (`id`, `tweet_id`, `url`, `text`, `author_handle`, `author_name`, `author_profile_image_url`, `posted_at`, `bookmarked_at`, `synced_at`, `conversation_id`, `in_reply_to_status_id`, `quoted_status_id`, `language`, engagement counts, `links_json`, `github_urls`, `quoted_tweet_json`, `article_title`, `article_text`, `article_site`, `enriched_at`, `primary_category`, `categories`, `primary_domain`, `domains`, `folder_ids`, `folder_names`) and adds:
   - `sort_index INTEGER` (indexed descending — restores save-recency order directly in SQLite).
   - `removed_at TEXT` (set by `--prune` when a full crawl confirms un-bookmarking; excluded from active queries by default unless `--include-removed` is passed, while preserving historical Atlas classifications).
   - `raw_json TEXT` (optional compressed/raw GraphQL payload for lossless re-parsing when X adds fields).
2. **`bookmarks_fts` (FTS5 with SQLite triggers):**
   - Indexes `text`, `article_title`, `article_text`, `author_handle`, `author_name`, `domains`, `folder_names` using `porter unicode61`.
   - Maintained automatically by `AFTER INSERT / UPDATE / DELETE` triggers — no manual `ft index` rebuilds that drop columns.
3. **`media_assets` table:**
   - Tracks `(tweet_id, source_url, is_profile_image, local_path, content_type, byte_size, status, fetched_at)` inside SQLite; can emit `media-manifest.json` on demand for backward compatibility.
4. **`sync_state` & `graphql_query_cache` tables:**
   - Replaces `bookmarks-meta.json`, `bookmarks-backfill-state.json`, and `gaps-failures.json` inside the same transactional DB.
5. **Lossless JSONL backup (`backup export` / `backup restore`):**
   - Emits every field — including `sort_index`, `article_title`, `article_text`, `categories`, `domains`, `folder_names`, `removed_at` — sorted deterministically by `tweet_id` for Git-friendly snapshots or disaster recovery.

---

## 5. Browser Session Extraction & Diagnostics

### Chromium family (Dia, Chrome, Brave, Edge, Chromium)
- **Profile auto-discovery:** Instead of hardcoding `Default`, read `<User Data>/Local State` (`profile.info_cache`), inspect candidate profile `Cookies` DBs for `.x.com` rows (`ct0`, `auth_token`), and:
  - Use explicit `--chrome-profile-directory` / `FT_CHROME_PROFILE_DIRECTORY` when set.
  - If unset and exactly one profile has `.x.com` cookies, pick it automatically.
  - If multiple profiles have `.x.com` cookies (as on this machine: Dia `Profile 2` = `Research`, `Profile 3` = `Personal`), print their display names and exit with a clear prompt to pick one.
- **macOS Keychain:** Query via `security-framework` (with `security find-generic-password` fallback). If denied in a non-interactive shell, print an exact remediation message pointing to an interactive terminal run or `--cookies`.
- **Safe read while browser is open:** Copy `Cookies` + `-wal` + `-shm` to a `0700` temp dir before opening read-only with `rusqlite`.

### Firefox
- Explicitly inspect `std::io::ErrorKind::PermissionDenied` (`EPERM`) when opening `~/Library/Application Support/Firefox/profiles.ini` or `cookies.sqlite`.
- On `EPERM`, report macOS TCC (`com.apple.macl`) directly and instruct granting Full Disk Access to the calling terminal app — never misreport as `"Firefox not installed"`.

### `xmarks doctor` (new read-only command)
- Checks resolved config (`.env.local` / `.env` / flags), detected browser + profiles containing `.x.com` cookies, Keychain / TCC readability, DB integrity + schema version, row counts (active, removed, with article body, classified), and cached GraphQL query IDs — without touching X.

---

## 6. X GraphQL Resilience

- Ship last-known-good query IDs as defaults, cached in `graphql_query_cache` with timestamps.
- On GraphQL `404` / `QueryId` mismatch:
  1. Fetch `https://x.com` HTML → extract `main.<hash>.js` bundle URL from `abs.twimg.com/responsive-web/client-web/`.
  2. Regex-extract `queryId` for `Bookmarks`, `TweetResultByRestId`, `BookmarkFoldersSlice`, and `BookmarkFolderTimeline`.
  3. Update `graphql_query_cache` and retry once.
- `--gaps` runs in one pass (or optionally as `--with-gaps` right after `sync`):
  - Expands truncated `note_tweet` bodies and X Article bodies (`x.com/i/article/…`) via `TweetResultByRestId`.
  - Records permanent failures (`deleted or does not exist`) with reason so subsequent `--gaps` runs don't retry dead IDs unless `--retry-failures` is passed.

---

## 7. Integration Contracts with Existing Workflows

### A. Dotfiles (`Slvr-one/dotfiles`)
- **Config compatibility:** Reads `~/.fieldtheory/bookmarks/.env` (already managed by `config/fieldtheory/bookmarks.env` → `FT_BROWSER=dia`, `FT_CHROME_PROFILE_DIRECTORY=Profile 3`) and `.env.local` overrides, accepting both `XMARKS_*` and legacy `FT_*` env vars (with `XMARKS_*` taking precedence).
- **Installation:** Replace `npm "fieldtheory"` in `Brewfile` with `cargo install --locked --path ... --root "$HOME"` in `install.sh` (matching `tools/infinity-run`) or a formula in a personal Homebrew tap.
- **Refresh cadence:** Manual on demand (no `launchd` LaunchAgent for now).

### B. SlvrPeak Atlas (`~/Workspace/SlvrPeak/Atlas` + QMD)
- **JSON parity with existing `scripts/atlas-reference-export.go`:**
  - `xmarks stats --json` exposes `{ "totalBookmarks": <u64>, ... }`.
  - `xmarks list --limit <N> --json` emits the exact JSON fields `atlas-reference-export.go` decodes: `tweetId`, `url`, `text`, `authorHandle`, `postedAt`, `bookmarkedAt`, `categories`, `domains`, `folderNames`, `links`, `githubUrls`, `articleTitle`, `articleText`, `articleSite`, `quotedTweet.{url,authorHandle,text}` (allowing `scripts/atlas-reference-export.go` to point at `xmarks` or be replaced).
- **Native replacement (`xmarks export markdown --out <dir>`):**
  - Emits the exact same `<tweet-id>.md` layout directly from SQLite (no intermediate `bookmarks.json` dump required), with incremental mtime/hash skipping so re-exports only rewrite changed bookmarks.
  - Works directly with the private QMD corpus at `~/Workspace/SlvrPeak/.artifacts/Atlas/reference-corpus-current/` (`qmd --index atlas-refs update`).

### C. Navada Atlas (`~/Workspace/Navada/Atlas/Docs/references/x-bookmarks/`)
- **Drop-in compatibility:**
  - Keeps `bookmarks.db` column names so existing `apply_to_ft.py` continues to work during transition.
  - `xmarks media path <tweet-id>` (plus optional `media-manifest.json` emission) preserves `media_for.py` behavior without profile-image noise.
- **Eliminates fragile Python glue:**
  - `xmarks classify import <classifications.jsonl>` reads Atlas's durable `classifications.jsonl` and upserts `primary_domain`, `domains`, `primary_category`, `categories` into SQLite cleanly (surviving all future syncs and FTS updates).
  - `xmarks export batches --exclude-classified <classifications.jsonl> --size 10 --out <dir>` slices directly from SQLite ordered by `sort_index DESC` with `article_title`/`article_text` already joined.

### D. Coding Agents (omp / Codex / Claude) — Read-Only MCP
- `xmarks mcp` runs a stateless **read-only stdio MCP server** against `bookmarks.db` (`SQLITE_OPEN_READ_ONLY`):
  - `search_bookmarks(query, domain?, folder?, limit?)` — FTS5 BM25 ranked search across post text + full X Article bodies.
  - `get_bookmark(tweet_id)` — full post, quoted post, full article body, links, GitHub URLs, local media paths, classifications.
  - `list_bookmarks(domain?, category?, folder?, author?, limit?, offset?)` — ordered by `sort_index DESC`.
  - `bookmark_stats()` — counts by domain, folder, article coverage, last sync timestamp.
- Never triggers network traffic, never mutates SQLite, labels returned tweet/article text as untrusted third-party data.

---

## 8. Phased Delivery Plan

Task Status Legend: `[ ]` Not started · `[~]` In progress · `[x]` Completed · `[!]` Blocked / Issue · `[-]` Deferred

### Phase 0 — Decisions & Scaffold
- [x] Confirm repo home (`Slvr-one/xmarks`), binary name (`xmarks`), media default (opt-in images + videos via `--media` / `xmarks media fetch`), and refresh cadence (manual, no `launchd`).
- [ ] Create fresh personal repo `Slvr-one/xmarks` (`~/Workspace/Personal/xmarks`), copy this plan into `docs/rust-rewrite-plan.md`, and keep `Slvr-one/fieldtheory-cli` untouched as TypeScript reference.
- [ ] Scaffold Cargo crate (`Cargo.toml`, `src/lib.rs`, `src/main.rs`, CI workflow with `cargo test`, `clippy`, `fmt`).
- [ ] Create an isolated test fixture cloned from `~/.fieldtheory/bookmarks/` under a temp/fixture path (never mutate live `~/.fieldtheory/bookmarks/` during development).

### Phase 1 — Storage, Legacy Migration & Read CLI
- [ ] Implement `store/schema.sql` + `store/db.rs` (bundled `rusqlite`, WAL, FTS5 with triggers, `sort_index`, `removed_at`, `media_assets`).
- [ ] Implement `store/migrate_legacy.rs` to merge existing `bookmarks.db` (436 articles + 308 classifications) + `bookmarks.jsonl` (`sortIndex`) + `media-manifest.json` losslessly into one verified DB, reconciling the 1,246-vs-916 row drift cleanly.
- [ ] Implement read commands (`status`, `stats`, `list`, `search`, `show`, `domains`, `categories`, `folders`, `path`) with exact `--json` parity for `atlas-reference-export.go`.
- [ ] Implement `backup export` / `backup restore` (lossless JSONL round-trip test).

### Phase 2 — Browser Session Extraction & `doctor`
- [ ] Implement `config.rs` (`.env.local` → `.env` → env → CLI flags; `FT_*` compatibility).
- [ ] Implement `cookies/chromium.rs` (`Local State` profile discovery, Keychain via `security-framework`, AES-128-CBC + DB v24 host-hash strip, WAL-safe temp snapshot).
- [ ] Implement `cookies/firefox.rs` (`profiles.ini`, WAL-safe temp snapshot, explicit `EPERM` TCC diagnostic).
- [ ] Implement `xmarks doctor` and verify against live Dia (`Profile 3`) and Firefox (`EPERM` diagnostic) without performing writes.

### Phase 3 — X GraphQL Sync, `--gaps`, Folders, Pruning & Media
- [ ] Implement `x/query_ids.rs` (defaults + `graphql_query_cache` + bundle scraper fallback).
- [ ] Implement `x/graphql.rs` + `x/parser.rs` with recorded fixture tests covering ordinary posts, `note_tweet`, quoted posts, X Articles, and folder slices.
- [ ] Implement `x/sync.rs` (incremental cursor stop, `--rebuild`, `--gaps`, `--folders`, soft-tombstone `--prune`, rate-limit backoff).
- [ ] Implement `x/media.rs` (opt-in images + videos via `xmarks sync --media` and `xmarks media fetch`; bounded concurrent downloads, `--skip-profile-images`, orphan reporting, `xmarks media path <tweet-id>`).

### Phase 4 — Atlas & Agent Integrations
- [ ] Implement `export/markdown.rs` (`xmarks export markdown --out <dir>`) verified byte-compatible with SlvrPeak's QMD collection layout.
- [ ] Implement `classify import` / `export` and `export batches` for Navada's `x-bookmarks/` workflow.
- [ ] Implement read-only `xmarks mcp` stdio server (`search_bookmarks`, `get_bookmark`, `list_bookmarks`, `bookmark_stats`) with integration tests.

### Phase 5 — Verification & Cutover
- [ ] Run side-by-side comparison on a copy of `~/.fieldtheory/bookmarks/`: verify 100% bookmark parity, all 436 article bodies preserved, all 308 classifications preserved, FTS5 search hits match/improve on `ft 1.3.22`, and `atlas-reference-export.go` + QMD consume output cleanly.
- [ ] Back up `~/.fieldtheory/bookmarks/` and cut over local binary (`cargo install --locked`).
- [ ] Update `Slvr-one/dotfiles` (`Brewfile` / `install.sh`; no `launchd` job) and update `atlas-ref-lookup` / Atlas docs (`scripts/atlas-reference-export.go`, `x-bookmarks/`) to point to `xmarks`.

---

## 9. Locked Decisions (2026-12-11)

1. **Repo home:** Fresh personal repo **`Slvr-one/xmarks`** (`~/Workspace/Personal/xmarks`); keep `Slvr-one/fieldtheory-cli` untouched as TypeScript reference.
2. **Binary name:** **`xmarks`** (new distinct binary; `ft` remains untouched during side-by-side testing until cutover).
3. **Media downloads:** **Opt-in** for post images and videos — `xmarks sync` skips media downloads by default; enable via `xmarks sync --media` or on demand via `xmarks media fetch` (profile images off by default unless requested).
4. **Refresh cadence:** **Manual on demand** — no `launchd` scheduled job for now.
