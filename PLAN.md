# Knowledge Base Telegram Bot — Plan

## What this project is

A personal knowledge base system: Telegram bot on VPS receives text/links, processes with free AI (Gemini Flash + Groq), saves as structured Obsidian markdown notes. Synced to PC/phone via Syncthing.

Long-term target: Karpathy LLM Wiki pattern — vault evolves from a note collection into a self-organizing wiki with auto-linked concepts, Maps of Content, and periodic LLM compilation.

---

## Infrastructure

**VPS:** Hetzner, 2 vCPU, 3.7 GiB RAM, 75G disk, Ubuntu 24.04, hostname `awaka-dev-vps`
**Bot user:** `turbot` (dedicated non-root user)
**Vault path:** `/home/turbot/Obsidian/Vault-sync`
**Syncthing:** already configured on PC side, update VPS config to point to new vault path
**Languages installed:** Python 3.12.3, Node v24.14.1, `uv`, `git`

---

## Phase 0 — VPS Infrastructure Setup

**Goal:** Secure, non-root environment for the bot.

### Steps
1. Create user `turbot`:
   ```bash
   sudo useradd -m -s /bin/bash turbot
   sudo passwd turbot
   # or: sudo usermod -aG sudo turbot  (if bot needs sudo — probably not)
   ```

2. Create vault directory:
   ```bash
   mkdir -p /home/turbot/Obsidian/Vault-sync
   chown turbot:turbot /home/turbot/Obsidian
   ```

3. Update Syncthing config to sync to `/home/turbot/Obsidian/Vault-sync` instead of old path
   - Syncthing GUI: http://localhost:8384 (via SSH tunnel)
   - Change folder path in existing sync config

4. Create vault folder structure:
   ```
   /home/turbot/Obsidian/Vault-sync/
     00-inbox/
     01-projects/
     02-areas/
     03-resources/
     04-archive/
     raw/          (Phase 2)
     wiki/         (Phase 2)
     maps/         (Phase 2)
     templates/
   ```

5. Create bot project directory:
   ```bash
   mkdir -p /home/turbot/projects/kb-telegram-bot
   chown turbot:turbot /home/turbot/projects
   ```

6. Clone this repo as `turbot`:
   ```bash
   sudo -u turbot git clone <repo-url> /home/turbot/projects/kb-telegram-bot
   ```

---

## Phase 1 — Core Telegram Bot (MVP)

**Goal:** Telegram bot → free AI → structured Obsidian note.

```
[Telegram] → [Python Bot on VPS] → [Gemini Flash / Groq] → [.md in vault]
                                                                   ↓
                                                         [Syncthing → PC/Phone]
```

### Bot behavior
- **Default mode: chatbot.** Responds to any message as a conversational assistant.
- **Note creation:** only on explicit trigger:
  - `/note <text>` — create note from inline text
  - `/note` followed by a message — next message becomes note content
  - `/note project:kb-bot <text>` — create note and assign to project
  - Natural language: "створи нотатку", "save this", "нотатка:" as prefix
- **URL handling:** send a URL → bot fetches content → creates note
- **Future commands:** `/pdf`, `/transcribe`, `/search`, `/recent` etc.

### Stack
| Component | Choice | Reason |
|-----------|--------|--------|
| Language | Python 3.12 | VPS-hosted, best AI libs |
| Telegram | `python-telegram-bot` | Mature, async |
| AI primary | **Gemini 2.0 Flash** | Free: 15 RPM, 1M tok/min (Google AI Studio) |
| AI fallback | **Groq** (Llama 3 70B) | Free tier, fast inference |
| AI extensible | Provider abstraction | Easy to add new free models |
| HTTP | `httpx` | Async URL fetching |
| HTML parsing | `beautifulsoup4` | Extract article content |
| Deps | `uv` | Already on VPS |
| Process | `systemd` | Auto-restart, journald logs |

### Project structure
```
/home/turbot/projects/kb-telegram-bot/
  pyproject.toml
  .env                    # real keys (NOT in git)
  .env.example            # template (in git)
  src/
    __init__.py
    bot.py                # Telegram handlers + routing
    config.py             # Settings from .env
    processor.py          # AI pipeline: text → structured note JSON
    note_writer.py        # JSON → markdown file in vault
    url_extractor.py      # URL → article text
    search.py             # Full-text search across vault
    providers/
      __init__.py
      base.py             # Abstract AIProvider + ProviderChain
      gemini.py           # Gemini Flash
      groq.py             # Groq Llama 3
  kb-bot.service          # systemd unit file
```

### AI provider abstraction
```python
class AIProvider(ABC):
    async def process_text(self, text: str, system_prompt: str) -> dict: ...

class ProviderChain:
    """Try providers in order: Gemini → Groq → ..."""
    providers: list[AIProvider]
```

Auto-fallback on rate limit or error. Add new free provider = one new file.

### Note schema (from text-to-note skill)
See `.claude/skills/text-to-note/SKILL.md` — full schema, tag rules, area rules, project rules.

Key points:
- YAML frontmatter: title, type, status, created, tags, project, area, source_type, source_url, author, language, summary
- Body: ## Суть, ## Ключові тези, ## Деталі, ## Джерела (optional)
- File naming: `YYYY-MM-DD-{slug}.md` → `00-inbox/`
- Project: only from explicit `/note project:name` or known project list in context. Never invent.

### Security
- `ALLOWED_USER_ID` in .env — bot only responds to this Telegram user ID
- `.env` chmod 600, never committed
- Bot runs as `turbot`, not root

### Deployment
```bash
# As turbot
cd /home/turbot/projects/kb-telegram-bot
uv venv && uv sync
cp .env.example .env && nano .env  # fill real keys

# systemd
sudo cp kb-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable kb-bot
sudo systemctl start kb-bot
sudo systemctl status kb-bot
```

---

## Phase 2 — Karpathy LLM Wiki

**Goal:** Transform note collection into interconnected wiki.

Trigger: when vault has 50+ notes and navigation becomes painful.

### New components
1. **SCHEMA.md** in vault root — LLM instructions: naming conventions, link types, wiki structure
2. **Ingest pipeline** — file added to `raw/` → LLM reads → updates 10-15 wiki pages
3. **Compilation cron** (weekly) — review `00-inbox/`, generate `maps/` index pages, cross-link
4. **Lint cron** (monthly) — find contradictions, orphan pages, stale claims, missing backlinks
5. **Auto-linker** — scan new notes, add `[[wikilinks]]` to existing concepts

### Migration from Phase 1
Seamless: frontmatter consistent, `00-inbox/` already landing zone, `raw/wiki/maps/` folders reserved.

---

## Phase 3 — Enhanced Retrieval (evaluate by need)

| Component | Benefit | When |
|-----------|---------|------|
| Smart Connections (Obsidian plugin) | Semantic search in vault | Immediately — quick win, free |
| mcpvault MCP server | Claude Code direct vault access | When using Claude Code with vault |
| Khoj (self-hosted) | AI chat over vault, ~1GB RAM | vault > 200 notes |
| InfraNodus (knowledge graph) | Typed links, visual graph | vault > 500 notes |

---

## Open Questions — RESOLVED

| Question | Answer |
|----------|--------|
| Bot user on VPS | New user `turbot` |
| Vault path on VPS | `/home/turbot/Obsidian/Vault-sync` |
| Syncthing PC folder | Already configured in Syncthing — update VPS path only |
| API keys | See `.env.example` — fill real keys before running |
| AI brain | Gemini 2.0 Flash (primary) + Groq (fallback) — both free |
| Bot language | Python (VPS-hosted) |
| Bot access | Private only — single ALLOWED_USER_ID |
