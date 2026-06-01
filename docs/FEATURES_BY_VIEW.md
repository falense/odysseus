# Odysseus — Feature Breakdown by View

A reference map of every user-facing view in the Odysseus self-hosted AI workspace,
with a feature list and a structural tree per view.

> **Tech:** FastAPI backend (`app.py`, `routes/*.py`, `src/*.py`) + vanilla-JS SPA
> frontend (`static/index.html`, `static/app.js`, `static/js/**`). Data is per-user
> and lives in `data/` (SQLite + ChromaDB + JSON).

---

## 0. Global shell & navigation paradigm

Odysseus is a single-page app. One persistent **Chat** workspace sits in the center;
every other "view" opens over it as a **modal or floating/snappable pane** launched
from two navigation surfaces:

- **Icon rail** (`#icon-rail`, far left): Search, New chat, Delete chat, then always-visible
  tool launchers — Calendar, Compare, Cookbook, Deep Research, Email, Gallery, Library,
  Brain (Memory), Notes, Tasks, Theme — and Settings pinned at the bottom.
- **Sidebar** (`#sidebar`): New Chat, Search, the **Chats** (sessions) list, **Email**,
  **Models**, and a **Tools** list mirroring the rail launchers, plus a user bar.

```
App Shell
├─ #icon-rail ............ quick launchers (search, new/delete chat, 11 tools, settings)
├─ #sidebar .............. New Chat · Search · Chats · Email · Models · Tools · User bar
├─ #chat-container ....... the main Chat view (always present)
└─ Overlay views (modal / pane), one active at a time:
   ├─ #memory-modal ...... Brain (Memories + Skills)
   ├─ #cookbook-modal .... Cookbook (model fit / download / serve)
   ├─ #settings-modal .... Settings (12 tabs)
   ├─ #theme-modal ....... Theme editor
   ├─ #custom-preset-modal Characters / presets / group chat
   ├─ Email library/reader panes
   ├─ Documents (multi-tab editor) + Document Library
   ├─ Gallery + canvas Image Editor
   ├─ Deep Research panel (+ synapse viz)
   ├─ Compare overlay (model grid + voting)
   ├─ Notes pane · Tasks pane · Calendar pane
   └─ Contacts
```

Cross-cutting: responsive/mobile (PWA, swipe gestures), per-user auth + privileges,
2FA, API tokens, incognito ("Nobody") mode, agent tool-use, web search, and an
agentic task scheduler that can drive most views automatically.

---

## 1. Chat view (`#chat-container`) — the core

### Features
- **Conversation surface:** streaming responses, message continuation/merge, auto-scroll
  with manual scroll-to-bottom, welcome/onboarding screen, per-message + per-session
  token-cost display.
- **Composer toolbar:**
  - Inline **model picker** (search + switch model mid-chat; "add endpoints").
  - **Agent ⇄ Chat mode** toggle (tools on/off).
  - Context-aware **send** button ("+ New" on welcome → "Send" in a session).
  - **Pinned tools bar** + overflow menu showing active toggles.
- **Tools & toggles:** attach files (images/PDF/video/text/code/audio), Documents/RAG
  picker, **web search**, **shell/bash**, **Deep Research**, **group chat**, character/preset,
  compare — each surfaces as a removable indicator chip.
- **Attachments:** drag-and-drop, attachment strip with thumbnails, inline **vision editor**
  (annotate/mask an image → re-analyze).
- **Slash commands:** `/setup`, `/memory`, `/skill`, `/web`, `/research`, `/compare`,
  `/group`, `/shell`, `/python`, `/incognito`, `/clear`, `/export`, `/list`, `/focus`,
  `/help`, plus user-defined `/<character>` activators.
- **Agent mode / tool use:** fenced tool blocks executed mid-stream (bash, python,
  web_search, trigger_research, create/edit_document, manage_memory/notes/tasks/calendar,
  list/read/send_email, ui_control…), multi-round loop, 60s/10K-char tool caps, live output.
- **Incognito "Nobody" mode:** no history, no memory recall.
- **Sessions sidebar:** session list with inline rename, folder/category tags, timestamps,
  star/important, streaming/researching live dot, unread counts; **sort** (last active /
  newest / by folder) + AI **Tidy**; drag-rearrange; **bulk** archive/delete; context menu
  (rename, delete, extract memories, move); **Chats Library** modal.
- **Models sidebar:** quick model select + "+ Chat", sort (A-Z / last used / most used) + rearrange.
- **Conversation search (Ctrl+K):** full-text across sessions, grouped results, highlight,
  jump-to-message, filters (date/role/session/model).
- **Top meta bar / export:** incognito indicator, session title + message count + cost,
  export dropdown (rename, copy chat, PDF, save to Documents).

### Reference tree
```
#chat-container
├─ .chat-top-bar
│  ├─ #incognito-indicator
│  ├─ .chat-meta-overlay (#current-meta · #current-meta-count · #session-cost-display)
│  └─ export-dropdown (#export-dl-btn → rename / copy / PDF / save-to-docs)
├─ #welcome-screen (welcome name/sub/tip · #incognito-btn · setup guide)
├─ #chat-history  (msg-user · msg-assistant · msg-tool · image bubbles · code blocks
│                   with copy/run + output · sources box · attachment cards)
├─ #attach-strip  (attachment cards: icon/name/size/preview · copy/download/remove)
├─ hidden toggles (#research-toggle · #rag-toggle · #incognito-toggle · #web-toggle
│                   · #bash-toggle · #group-toggle · #file-input)
├─ .chat-input-bar
│  ├─ .chat-input-top (#message-ghost · #message · model-picker-wrap → btn/menu/search/list)
│  ├─ #pinned-tools-bar (active indicators)
│  └─ .chat-input-bottom
│     ├─ left: overflow (#overflow-plus-btn → attach/doc/rag/preset/tts) · #web-toggle-btn
│     │        · #bash-toggle-btn · indicator chips (rag/research/group/character/compare)
│     └─ right: .mode-toggle (#mode-agent-btn / #mode-chat-btn) · .send-btn
├─ #scroll-bottom-btn
└─ #custom-preset-modal (tabs: Inject | Character | Group)
   ├─ Inject: prefix/suffix · #custom-temperature · #custom-max-tokens
   ├─ Character: template select · name · #custom-system-prompt · new/delete/reset
   └─ Group: #group-mode-btn · #group-participants · add

#sidebar  → New Chat · Search · #sessions-section (sort/bulk/list) · #email-section
            · #models-section · #tools-section (Brain/Calendar/Compare/Cookbook/Research/
            Gallery/Library/Notes/Tasks/Theme) · #sidebar-user-bar
#icon-rail → search · new · delete · | · dynamic(chats/docs) · 11 tool buttons · settings
```
*Backend:* `chat_routes.py` (`/api/chat`, `/api/chat_stream`), `session_routes.py`,
`search_routes.py`, `src/agent_loop.py`, `src/chat_helpers.py`.

---

## 2. Cookbook view (`#cookbook-modal`) — model fit / download / serve

Built on **llmfit**: scans hardware, scores model fit, downloads, and serves models
locally or on remote SSH boxes.

### Features
- **Hardware scan:** CPU/RAM/GPU (CUDA/ROCm/Metal) detection, remote scan over SSH,
  manual "what-if" override, per-component dismiss toggles, multi-GPU pool selection,
  cached state (6h TTL) with background refresh.
- **Fit & recommendations:** VRAM-aware scoring (perfect/good/marginal/too-tight),
  formats GGUF·FP8·AWQ·GPTQ·BF16/FP16·diffusion, quant filtering, throughput estimate,
  context-window estimate, HF trending discovery, sortable columns.
- **Download manager:** SSE live progress (%, MB/s, ETA), selective HF snapshot patterns,
  per-server queue + target dir, resume, custom offline model dirs, status states.
- **Serve:** backends **vLLM / SGLang / llama.cpp / Ollama / Diffusers**; tensor-parallel
  auto-sizing, context tuning, GPU-mem fraction, max-seqs, dtype, prefix caching, trust-remote-code,
  enforce-eager, unified memory (APU), MoE/expert-parallel, reasoning parser, speculative
  decoding; diffusers options (steps/size/offload/slicing); **live command preview** + copy;
  **save/load launch presets** (≤5/model, "confirmed working" badge); one-click launch.
- **Running:** task cards (running/queued/finished/stopped) with loading %, warm-up,
  tok/s + concurrency, background poll (~10s), stop/clear-GPU (pkill), retry.
- **Diagnosis & auto-fix:** matches 20+ failure patterns (OOM, TP mismatch, port conflict,
  gated model, missing deps…) → one-click remediation buttons.
- **Servers/SSH:** add/remove remote servers (host/port/env), per-server model dirs +
  download target, SSH keygen + public-key display, platform detection (Linux/Windows/Termux).
- **Dependencies:** per-target pip install/upgrade with status tracking.
- **Cache inspection:** auto-scan HF cache + custom dirs, size/file-count/incomplete flags,
  bulk select, "running" pill, click-to-serve.
- **Environment:** venv/conda activation per server, encrypted HF token, `CUDA_VISIBLE_DEVICES`.

### Reference tree
```
#cookbook-modal → .cookbook-body
├─ tabs (.cookbook-tab): Search | Running | Download | Serve | Dependencies | Settings
└─ panels (.cookbook-group):
   ├─ Search/"What Fits?": #hwfit-hw (HW chips + manual panel) · filters (server/usecase/
   │    search/quant/sort/GPU toggles) · #hwfit-list (rows → action panel: Download/Run/Configure)
   ├─ Running: #cookbook-tasks-list (task card: header/badge/progress/output → diagnosis box
   │    + controls stop/retry/log)
   ├─ Download: server/path select · model picker
   ├─ Serve: cached list (#hwfit-cached-list, search/sort/tags/bulk) → .hwfit-serve-panel
   │    (preset slots · backend/port/GPU rows · TP/ctx/mem/seqs/dtype · diffusers row ·
   │    checkboxes · model-optimizations · extra args · command preview+copy · launch)
   ├─ Dependencies: #cookbook-deps-list (per package: info/category/install or status)
   └─ Settings: server entries (name/host/port/env/path/dirs) · add server · HF token ·
        SSH key (text + generate) · local env
```
*Backend:* `cookbook_routes.py`, `cookbook_helpers.py`, `hwfit_routes.py`,
`model_routes.py`, `src/model_discovery.py`.

---

## 3. Email view + Contacts

IMAP/SMTP inbox with AI triage, per-account routing, CalDAV-aware calendar extraction.

### Features
- **Accounts/folders:** multi-account IMAP, smart folder detection (Inbox/Sent/Drafts/
  Archive/Spam/Trash), normalized names, connection pooling + list/read caches, active-account selector.
- **Visibility/filters:** All / Unread / Favorites / Undone / Reminders / Unanswered /
  Pending(30d) / Stale / by tag (urgent, reply-soon, spam, newsletter, marketing);
  sender filter; attachments-only; search; urgency-colored unread dots & badges.
- **Reading & threading:** reader modal, sanitized HTML render, Message-ID/References
  threading, quoted-text/signature folding, attachment list with download.
- **Compose/reply:** new / reply / reply-all / forward; markdown composer toolbar +
  optional WYSIWYG; attachments (drag-drop, temp staging, cleaned on send); per-account
  signature; replies/forwards open as **draft documents** with threading headers.
- **AI reply:** fast vs full mode, uses active model, cached per Message-ID, matches
  configured writing style.
- **AI triage (background poller, ~30 min):** auto-**summarize**, auto-**reply draft**,
  auto-**tag**, auto-**spam** (with one-click "not spam"), auto-**calendar extraction**
  (CalDAV-aware).
- **Reminders & scheduling:** "remind to reply" presets/custom → creates a due Note;
  scheduled-send backend (5-min poller) with retry.
- **Sync helpers:** new-arrival event baseline, background body **prefetch** to warm cache.
- **Security:** encrypted SMTP creds, ownership checks per request, HTML sanitization,
  attachment cleanup.
- **Contacts:** local JSON DB + CardDAV (Radicale) read, vCard parse (multi email/phone),
  search, add-from-compose, dedupe/normalize.

### Reference tree
```
#email-section (sidebar) → title (open library) · #email-compose-btn · #email-unread-dot
#email-lib-modal
├─ header: title + unread badge + stats · close
└─ body
   ├─ #email-lib-accounts (account pills · #email-lib-compose-btn)
   ├─ toolbar: #email-lib-folder · #email-lib-filter (incl. tag subgroup) ·
   │           #email-lib-select-btn · #email-lib-refresh-btn
   ├─ search row: #email-lib-search · #email-undone-btn · #email-reminder-btn · #email-attach-btn
   ├─ #email-lib-bulk (select-all · count · actions · delete · cancel)
   ├─ #email-lib-grid → .doclib-card[data-uid] (avatar/sender/date/dot/tags/done/menu/subject
   │     → expanded: body · headers · folded quotes · attachments · AI summary ·
   │       actions reply/reply-all/forward/AI/archive/delete/done · menu remind-to-reply)
   └─ #email-lib-fab (mobile)
Compose draft doc (language=email): To/Subject/Cc · threading headers (In-Reply-To/References/
   X-Source-*/X-Attachments) · "---" · AI reply + quoted original · markdown toolbar · send
Contacts: search · contact cards (name/emails/phones/edit/delete) · add · CardDAV sync
```
*Backend:* `email_routes.py`, `email_helpers.py`, `email_pollers.py`,
`contacts_routes.py`, `src/email_thread_parser.py`, `src/caldav_sync.py`.

---

## 4. Documents / Library view (multi-tab editor)

### Features
- **Multi-tab editor:** unlimited tabs/session, drag-reorder, inline title, language icon,
  version chip, context menu (rename/duplicate/archive/delete/export), localStorage persistence.
- **Editing:** markdown/HTML/CSV/JSON/YAML + 15+ code languages, highlight.js +
  KaTeX/Mermaid, language auto-detect, auto-title, undo/redo, word/char count, edit/preview toggle.
- **Rendering/run:** sandboxed HTML/SVG/XML iframe preview, CSV table view, **code runner**
  (Python/JS/bash/etc. with streamed output + cancel/timeout).
- **AI editing:** chunk-by-chunk diff accept/reject, inline suggestions.
- **Email compose** doc type (To/Cc/Bcc + autocomplete, account select, reply quoting).
- **PDF:** import + OCR, **AcroForm** detection → form-backed markdown, fill + export to PDF,
  page-by-page view, upload-ID dedupe.
- **Export:** PDF / DOCX / HTML / TXT / CSV.
- **Library modal:** tabs **Chats / Documents / Research / Archive**; search + sort +
  language filter, bulk select/delete, infinite scroll, trash/restore.
- **Versioning:** per-doc version history with summary labels + timeline.
- **Mobile/shortcuts:** swipe-dismiss, bottom-sheet, Ctrl+Z/Shift+Z/S, Esc.

### Reference tree
```
Document Panel (doc-editor-pane)
├─ tab bar (scroll arrows · doc-tab [version/lang/title/close] · menu · new)
├─ email composer header (to/cc/bcc/suggestions/send) [hidden unless email]
├─ editor actions (undo/redo · preview/run · stream indicator · version badge ·
│                   export-pdf · pdf-view · ai-edit toggle · language select)
├─ editor body (textarea + highlight · diff viewer [accept/reject] · CSV table ·
│               markdown preview · HTML/SVG iframe · PDF viewer · loading overlay)
└─ Document Library modal
   ├─ tabs: Chats | Documents | Research | Archive
   ├─ Documents: toolbar (sort/search/language) · grid · cards (title/meta/lang/menu)
   └─ bulk actions bar
PDF Form Export modal (per-page field inputs · cancel/download)
```
*Backend:* `document_routes.py`, `document_helpers.py`, `editor_draft_routes.py`,
`personal_routes.py`, `src/document_processor.py`, `src/pdf_forms.py`.

---

## 5. Gallery + Image Editor view

### Features (Gallery)
- Infinite-scroll grid; sort (recent/oldest/A-Z/shuffle); filter by tag/model/album/favorite;
  filename/prompt search; bulk upload (4-worker) + drag-drop folders → albums; SHA-256 dedupe;
  EXIF extraction; AI auto-tagging; albums (nested, bulk ops); detail panel (rename, album,
  favorite, download, delete, prev/next, face overlay, EXIF, tag editor).

### Features (Canvas Image Editor)
- Layer compositing (unlimited, drag-reorder, opacity, visibility, merge/flatten, masks),
  non-destructive undo/redo with **history panel**.
- Tools: brush, eraser, clone, lasso (feather/grow/invert), magic wand (tolerance/live),
  crop, move, text, transform (scale/rotate, handles + snap).
- **AI ops:** inpaint (mask + prompt + model, outpaint), remove-background (rembg),
  style transfer, harmonization.
- Adjustment layers: brightness/contrast, hue/sat, curves, levels, color balance, vibrance,
  sharpen, blur (gaussian/zoom/motion).
- Canvas: resize, zoom (fit/100%/slider), checkerboard, image menu (rotate/flip/autocrop),
  filter menu.
- Import (gallery/clipboard/file), save **editor drafts** (persisted layered sessions),
  export PNG to gallery / download / batch.
- Shortcuts (Z/1/B/E/C/L/W/R/M/T, Ctrl+Z/A, ?); touch/bottom-sheet.

### Reference tree
```
Gallery
├─ landing (upload tile · editor-drafts list · recent grid)
├─ browser: toolbar (sort/search/tag-filter/model/album/ai-tag) · #gallery-grid (items) ·
│            bulk bar · stats · albums tab (toolbar/grid/bulk)
└─ detail panel (image + prev/next · metadata/people/EXIF · download/edit/delete · tags)
Image Editor (ge-wrapper)
├─ topbar: undo/redo · history · zoom · canvas size · image menu · filter menu · shortcuts
│          · import · save menu (save/export-gallery/download)
├─ canvas (ge-canvas-wrapper: canvas · transform handles · selection ants)
├─ left toolbar: brush/eraser/clone/lasso/wand/crop/move/text/transform · AI(inpaint/rembg/
│                style) · flatten/merge
└─ right panel: layers (add/search/list: eye/name/opacity/fx/dup/mask/merge/delete) ·
                tool controls (per-tool sliders; inpaint prompt+model; rembg; style; FX) ·
                history panel
```
*Backend:* `gallery_routes.py`, `gallery_helpers.py`, `editor_draft_routes.py`;
front-end `static/js/editor/*.js`.

---

## 6. Deep Research view

Iterative multi-step research → synthesized **visual HTML report** (adapted from Tongyi DeepResearch).

### Features
- **Engine:** plan → query → search → extract → synthesize → stop, LLM-driven; auto-category
  (product/comparison/howto/factcheck/general); 2–20 rounds; time-bounded (60–1800s).
- **Search:** SearXNG/Brave/DuckDuckGo/Tavily/Serper with fallback chain, per-round query
  gen, dedupe.
- **Extraction:** goal-based JSON (rationale/evidence/summary), bounded concurrency,
  per-URL timeout, low-quality filtering, OG-image capture.
- **Synthesis & report:** windowed iterative merge with citations; self-contained HTML
  report (dark/light, hero, auto-TOC, inline images with reroll/hide, source list, print/share).
- **Panel:** job queue (queued/running/done/error/cancelled, persisted), **synapse**
  SVG visualization (query→sub-questions→sources, firing animation, timer), settings
  (rounds/provider/endpoint/model/category), library (search/sort/archive).
- **Lifecycle:** start/status/SSE stream/cancel/result/peek/report; **spinoff** to a new
  chat seeded with the report; chat-input "Deep Research" toggle drives the same engine.

### Reference tree
```
Launchers: #rail-research · #tool-research-btn · #research-toggle-btn (chat)
#research-pane (dynamic)
├─ settings form (max_rounds · provider · endpoint · model · category)
├─ query form (input · start)
├─ library tab (search · sort · archive)
└─ job cards (.research-job-card)
   ├─ synapse (#research-synapse-{id}: root → sub-questions → source leaves · timer)
   ├─ status badge (planning/searching/reading/analyzing/writing/complete)
   └─ actions (start/retry/cancel/remove · result preview/copy · view report · spinoff)
Visual report (HTML): hero · TOC sidebar · content (+injected figures) · sources · meta
```
*Backend:* `research_routes.py`, `src/deep_research.py`, `research_handler.py`,
`visual_report.py`, `goal_based_extractor.py`, `topic_analyzer.py`, `src/search/*`.

---

## 7. Compare view

Side-by-side multi-model testing with blind voting.

### Features
- Ephemeral per-model sessions (`[CMP]`), auto-cleaned unless saved.
- **Blind mode** (random L/R, reveal after vote), **parallel** (grid) vs **sequential** mode.
- Model selector modal (grouped by endpoint, up to 8, exclusions persisted).
- Shared prompt; one pre-search shared across panes.
- Per-pane: streamed markdown + citations, elapsed time, finish badge, copy/expand/preview/reroll.
- **Voting:** left/right/tie bar → reveal + confetti; recorded with ownership; **history**
  + **scoreboard** (win/tie/win-rate per model, CSV copy).

### Reference tree
```
Launchers: #rail-compare · #tool-compare-btn · #compare-indicator-btn (chat)
#compare-overlay
├─ header (title · close)
├─ controls (#compare-prompt-input · submit · #group-mode-btn parallel/sequential)
├─ #compare-search-results (shared context)
├─ #compare-grid → .compare-pane[data-model] (header: label/model/elapsed/finish/actions ·
│                   content stream · citations)
├─ #compare-vote-bar (left/tie/right)
└─ #compare-reveal-card
#compare-model-selector (endpoint groups · checkboxes · confirm/cancel)
#compare-scoreboard (model · wins · ties · win-rate)
```
*Backend:* `compare_routes.py` (`/api/compare/{start,record,history}`); shared web search
(`search_routes.py`, `src/search/*`).

---

## 8. Brain — Memory + Skills (`#memory-modal`)

ChromaDB + fastembed; vector + keyword retrieval; tabs **Memories / Skills / Add / Settings**.

### Features
- **Memories:** browse/search/category filter, sort (newest/oldest/A-Z/most-used), inline
  edit, pin, bulk delete, AI **Tidy** (dedupe/cleanup), import (txt/md/pdf/csv/json/…),
  export JSON, include-in-context toggle.
- **Skills:** reusable `/skill` procedures; sort (confidence/uses/A-Z/recent), filter
  (all/drafts/published/confidence thresholds), confidence visualization, publish/approve,
  **audit** (test all, auto-fix weak, flag failures), inline edit, bulk publish/audit/delete,
  source + verdict display, inject-in-context toggle.
- **Add:** quick add memory (+import) / add skill (title / when-to-use / how / tags).
- **Settings:** auto-extract memories, auto-extract skills, inject-skills max (0–12),
  auto-approve + confidence slider (50–100%).

### Reference tree
```
#memory-modal
├─ tabs: Memories | Skills | Add | Settings
├─ Memories panel: header toggle · toolbar (sort/select/tidy/search/category chips) ·
│                   bulk bar · #memory-list · suggestions
├─ Skills panel: header toggle · toolbar (sort/filter · select · audit-all · search) ·
│                audit panel · bulk bar (publish/audit/delete-nonpassing/delete) · #skills-list
├─ Add panel: add-memory (#new-memory-input · import) · add-skill (title/problem/solution/tags)
└─ Settings panel: auto-extract memories · auto-extract skills · inject max (#skill-max-input)
                   · auto-approve (#skill-confidence-slider)
```
*Backend:* `memory_routes.py`, `skills_routes.py`, `src/memory.py`,
`src/memory_vector.py`, `src/rag_manager.py`.

---

## 9. Notes view

Keep-style notes with reminders. Launched from `#rail-notes` as a floating pane.

### Features
- Note types: plain / checklist (per-item checkboxes) / goal (progress bar); custom colors
  or background image; labels/tags; pin; archive (+undo); due dates with repeat
  (daily/weekly/weekday/monthly); image attachment; debounced auto-save.
- **Reminders:** browser notifications, email, **ntfy.sh** push; recurring (cron-style)
  automation; optional LLM reminder synthesis; duplicate suppression; per-note glow.
- Grid/list views, sort, search; stack-based undo.

### Reference tree
```
Notes pane → header (title/close · new · view toggle · sort · search)
├─ Active notes grid → note card (color · pin · title · content · checklist/goal-progress
│                       · due pill · repeat · labels · image · menu · reminder glow)
├─ Archived notes
└─ quick actions (color picker · date/repeat picker · label manager · reminder form · undo)
```
*Backend:* `note_routes.py` (`/api/notes…`, reminder dispatch).

---

## 10. Tasks view (+ Assistant tabs)

Scheduled/event/webhook tasks the agent can run. Launched from `#rail-tasks`.

### Features
- **Task types:** LLM (prompt + model override), Action (built-in housekeeping), Research.
- **Triggers:** schedule (daily/weekly/monthly/once/**cron**), event (session/memory/doc/
  research/skill, every N), webhook (secret token).
- **Management:** bulk pause/resume/delete, run-now, chaining (`then_task_id`), clear-cache,
  per-task model/endpoint + notification channel, run history (status/tokens/result).
- **Activity tab:** timeline of all runs (status/elapsed/model/tokens, view full, reopen-in-chat).
- **Assistant tab:** check-in modal, timezone, model/endpoint/prompt, run-now.
- **Built-in housekeeping:** tidy sessions/docs/memory/research/skills; email summary/auto-reply/
  calendar-events/tags/boundaries; calendar classify.

### Reference tree
```
Tasks pane → header (new · list/activity/settings · pause-all/resume-all)
├─ Tasks list: search/filter · bulk bar · task cards (status/name/type/schedule/next-run/
│              last-result/model/notify/menu/drag) · task form (type · trigger · schedule/
│              cron · event+count · webhook token · prompt/action/research · overrides ·
│              output target · then-chain · notifications · save)
├─ Activity: timeline run entries (status/time/elapsed/model/tokens · view-full · reopen)
└─ Assistant settings: timezone · model/endpoint · system prompt · run-now
```
*Backend:* `task_routes.py`, `assistant_routes.py`, `src/task_scheduler.py`.

---

## 11. Calendar view

Local + CalDAV calendars. Launched from `#rail-calendar`.

### Features
- Calendar types: local (SQLite) + CalDAV (one-way pull, PROPFIND/REPORT, 90d back/365d
  forward, upsert by UID, deletion propagation, threaded sync).
- Views: **Month / Week (hourly, zoomable) / Agenda / Year / Search**; per-calendar colors +
  per-event override; all-day; **RRULE** recurring expansion; quick-add (natural language);
  drag-to-create; reminder-from-event (creates Note).
- Event fields: title/start/end/all-day/description/location/RRULE/color/calendar.
- **Import/export `.ics`**; calendar manager (visibility/color/rename/delete/export); undo/redo.

### Reference tree
```
Calendar pane → header (nav · view selector · today · zoom · search · new · sync · more · close)
├─ Month (weekday headers · day cells w/ events · day popover)
├─ Week (hourly grid · positioned event blocks · all-day row · drag-create)
├─ Agenda (chronological day-grouped list)
├─ Year (12 mini-months w/ event dots)
├─ Search (query → results)
├─ create/edit event modal (title/calendar/date/time/all-day/repeat/desc/location/color)
├─ calendar manager (local: visibility/color/name/export/delete + new · CalDAV: read-only rows)
└─ import/export (.ics) · CalDAV config (url/user/pass/test/sync)
```
*Backend:* `calendar_routes.py`, `src/caldav_sync.py`.

---

## 12. Settings (`#settings-modal`)

12 tabs across AI / Communications / UX / Account+Admin.

### Features
- **Add Models:** custom endpoints (API key, LLM/Image type, test).
- **AI Defaults:** default chat / utility / vision / research / agent (max tools) / teacher
  models, each with fallback chains.
- **Search:** provider (SearXNG/DuckDuckGo/Brave/Google PSE/Tavily/Serper), result count,
  API key/CX, fallback chain, test.
- **Integrations:** unified list (email, CalDAV, Miniflux, MCP servers, add).
- **Email:** accounts (IMAP/SMTP), signature, reply templates, urgent tagging, tidy tasks.
- **Reminders:** channel (browser/email/ntfy), LLM synthesis, frequency.
- **Appearance:** show/hide toggles for sidebar items, chat area, chat bar; strip-emoji,
  show-thinking, sensitive-blur.
- **Shortcuts:** customizable keybindings + chords, reset.
- **Account:** profile/avatar, password, **2FA** (+ backup codes), **API tokens**, logout.
- **Tools** *(admin)*: enable/disable built-in agent tools.
- **Users** *(admin)*: list/add users, per-user privileges, delete/make-admin, signup toggle.
- **System** *(admin)*: data **backup** export/import, **danger zone** wipes (chats/memory/
  skills/notes/tasks/documents/gallery/calendar).

### Reference tree
```
#settings-modal
├─ sidebar tabs: services(Add Models) · ai · search | integrations · email · reminders |
│                appearance · shortcuts | account | [admin] tools · users · system
└─ panels:
   ├─ ai: default/utility/vision/research/agent/teacher models + fallbacks
   ├─ search: provider picker · key/cx · count · fallback chain · test
   ├─ appearance: sidebar/chat-area/chat-bar visibility toggle groups
   ├─ account: profile · password · 2FA · #token-list · logout
   ├─ integrations: #unified-integrations-list (email/CalDAV/Miniflux/MCP/add)
   ├─ email / reminders: account + AI + channel cards
   ├─ tools (admin): built-in tool toggles
   ├─ users (admin): #user-list (privileges) · add-user · signup toggle
   └─ system (admin): backup export/import · danger-zone wipes
```
*Backend:* `prefs_routes.py`, `auth_routes.py`, `api_token_routes.py`,
`admin_wipe_routes.py`, `backup_routes.py`, `vault_routes.py`, `mcp_routes.py`,
`webhook_routes.py`, `model_routes.py`.

---

## 13. Theme editor (`#theme-modal`)

### Features
- **Browse:** preset themes (Cold/Warm/Forest/Sunset/Ocean/Dawn/Monochrome/High-Contrast)
  + saved custom themes; click to apply; delete custom.
- **Customize colors:** 6 core (bg/fg/panel/sidebar/border/accent) + advanced (chat bubbles,
  brand/hamburger, input/send, code, toggle); auto-derived syntax highlighting.
- **Color harmony generator:** accent + harmony (complementary/analogous/triadic/mono) + mode → palette.
- **Font & layout:** font (mono/sans/serif/custom from `/static/fonts/custom/`), density
  (compact/comfortable/spacious).
- **Background effects:** pattern (synapses/rain/constellations/perlin/petals/sparkles/embers)
  + effect color, intensity, size.
- **Save/share:** named save (localStorage + prefs sync), export/import JSON, reset; live
  preview via CSS vars; **peek** opacity toggle; favicon recolor.

### Reference tree
```
#theme-modal
├─ tabs: Themes (browse) | Customize
├─ Browse: #themeGrid (defaults) · #themeUserGrid (custom)
└─ Customize:
   ├─ Colors: core color rows (#clr-bg/fg/panel/border/red · #adv-sidebarBg) · More Colors
   │          (#themeAdvanced: bubbles/sidebar/input/code/controls) · clear overrides
   ├─ Color Harmony: #harmony-accent · #harmony-type · #harmony-mode · generate · preview
   ├─ Font & Layout: font · density · bg pattern · effect color · intensity · size
   └─ Save/Share: name+save · import/export · reset
```
*Backend:* `prefs_routes.py` (theme persisted in user prefs).

---

*Generated as a structural/feature reference. Element IDs reflect `static/index.html` and
the dynamically-rendered panes in `static/js/**`.*
