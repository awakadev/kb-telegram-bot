# kb-telegram-bot

Personal knowledge base system: Telegram bot that captures text/links, structures them with free AI, and saves as Obsidian markdown notes on VPS.

**Stack:** Python · Gemini Flash + Groq (free APIs) · Obsidian vault · Syncthing

---

## Where we are

This repo was created after a full planning and design session. Everything is designed and ready to implement.

| Item | Status |
|------|--------|
| Architecture plan | ✅ Done — see `PLAN.md` |
| Note schema (text-to-note skill) | ✅ Done — see `.claude/skills/text-to-note/SKILL.md` |
| Skill optimization (autoresearch) | ✅ Done — 95% → 100% |
| VPS infrastructure (Phase 0) | ⏳ Next |
| Telegram bot (Phase 1) | ⏳ After Phase 0 |

---

## Start here (new session on VPS)

### 1. Read the plan
```
PLAN.md
```
Full architecture, stack decisions, rationale, deployment steps.

### 2. Phase 0 — create user and vault

```bash
# Create bot user
sudo useradd -m -s /bin/bash turbot

# Create vault directory
sudo mkdir -p /home/turbot/Obsidian/Vault-sync
sudo chown -R turbot:turbot /home/turbot/Obsidian

# Create project directory
sudo mkdir -p /home/turbot/projects/kb-telegram-bot
sudo chown turbot:turbot /home/turbot/projects

# Clone repo as turbot
sudo -u turbot git clone <this-repo-url> /home/turbot/projects/kb-telegram-bot
```

Update Syncthing to sync to `/home/turbot/Obsidian/Vault-sync` (GUI at localhost:8384 via SSH tunnel).

Create vault folder structure:
```bash
sudo -u turbot bash -c "mkdir -p /home/turbot/Obsidian/Vault-sync/{00-inbox,01-projects,02-areas,03-resources,04-archive,raw,wiki,maps,templates}"
```

### 3. Phase 1 — build the bot

```bash
sudo -u turbot -i
cd /home/turbot/projects/kb-telegram-bot

# Setup Python env
uv venv
uv sync

# Configure
cp .env.example .env
nano .env  # fill: TELEGRAM_BOT_TOKEN, ALLOWED_USER_ID, GEMINI_API_KEY, GROQ_API_KEY
```

Then implement the bot — full spec in `PLAN.md` (Phase 1 section).

---

## Key design decisions

- **AI:** Gemini 2.0 Flash (primary, 15 RPM free) → Groq Llama 3 (fallback, free) → extensible
- **Note schema:** `.claude/skills/text-to-note/SKILL.md` — use this as system prompt for AI
- **Bot trigger:** `/note <text>` or natural trigger phrase. Default = chatbot mode.
- **Project field:** only from explicit `/note project:name` — never invented by AI
- **Tags:** canonical vocabulary defined in skill, English only, 3–5 per note
- **Vault:** Karpathy-ready structure from day 1 (raw/wiki/maps reserved for Phase 2)

---

## Files

```
.
├── README.md
├── PLAN.md                          # Full architecture plan
├── .env.example                     # API keys template
└── .claude/
    ├── skills/
    │   └── text-to-note/
    │       └── SKILL.md             # Note schema + AI prompt (use as system prompt)
    └── autoresearch-text-to-note/
        ├── evals.md                 # 8 test cases + 5 evals for future optimization
        ├── results.tsv              # Autoresearch run history
        ├── results.json             # Detailed results with per-TC scores
        ├── changelog.md             # What changed and why
        └── SKILL.md.baseline        # Original skill before optimization
```
