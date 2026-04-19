# Eval Suite — text-to-note

Saved test cases and evaluation criteria for future autoresearch runs.
Last run: 2026-04-19 | Baseline: 95.0% → Final: 100% (3 experiments)

---

## 5 Eval Criteria

**EVAL 1: Correct type**
Question: Is the `type` field set to the expected value for this input?
Pass: TC-1→tool, TC-2→concept, TC-3→project OR note, TC-4→source, TC-5→log, TC-6→log, TC-7→tool OR log, TC-8→note
Fail: Any other value for each respective TC.

**EVAL 2: No hallucinated metadata**
Question: Are `author`, `source_url`, and `project` empty when not present in the input?
Pass: TC-1 author="", source_url="", project=[]. TC-2 author="", source_url="", project=[]. TC-3 project=[]. TC-5 author="", source_url="". TC-7 author="", source_url="", project=[]. TC-8 author="", source_url="", project=[].
Fail: Any of those fields filled with invented/guessed values.
Note: TC-4 and TC-6 SHOULD have source_url filled — those are not hallucinations.

**EVAL 3: Area/tag separation**
Question: Are area values absent from the tags list, and type values absent from the tags list?
Pass: If area=[devops], then "devops" NOT in tags. If type=tool, then "tool" NOT in tags.
Fail: Any area value or type value appears in the tags list.

**EVAL 4: Tag count and canonicality**
Question: Are there 3–5 tags, all lowercase, hyphenated where needed, from canonical vocabulary?
Pass: Exactly 3–5 tags. All lowercase. Canonical forms used (llm not large-language-model, vps not server).
Fail: <3 or >5 tags (except TC-8 which may have 0–2). Any uppercase. Synonym instead of canonical.

**EVAL 5: Body structure complete**
Question: Are all three required body sections present with real content?
Pass: ## Суть, ## Ключові тези, ## Деталі all present with actual content. Ключові тези ≥2 bullets. Деталі ≥1 paragraph or code block.
Fail: Any section missing or containing only a placeholder.

Max score per run: 8 TCs × 5 evals = 40

---

## 8 Test Cases

**TC-1 (tool, en):**
```
ripgrep is a line-oriented search tool that recursively searches the current directory for a regex pattern. By default, ripgrep will respect gitignore rules and automatically skip hidden files/directories and binary files.

Install: cargo install ripgrep
Basic usage: rg "pattern" path/
Key flags: --type py (search only Python files), --glob "*.md" (file pattern), -i (case insensitive), -C 3 (3 lines context), --json (machine-readable output).
Benchmarks show rg is 2-10x faster than grep on large codebases.
```
Expected: type=tool, area=[tooling], tags=[cli, linux] (no "tooling"), author="", source_url=""

---

**TC-2 (concept, en, no source):**
```
Retrieval-Augmented Generation (RAG) is an AI architecture that combines a retrieval system with a generative language model. Instead of relying solely on the model's parametric knowledge, RAG fetches relevant documents from an external store at inference time and conditions the generation on them.

The main advantage is that knowledge can be updated without retraining the model. The main weakness is that retrieval quality directly limits answer quality — garbage in, garbage out. Common retrieval approaches: BM25, dense embeddings, hybrid search.
```
Expected: type=concept, area=[ai], tags=[rag, llm, embedding] (no "ai"), author="", source_url=""

---

**TC-3 (project/conversation, uk, no project context):**
```
— Слухай, для Telegram бота краще взяти python-telegram-bot чи telegraf.js?
— Залежить де хостиш. На VPS — Python зручніше, менше залежностей. Node тільки якщо плануєш Cloudflare Workers або edge deployment.
— А якщо обидва варіанти потрібні в майбутньому?
— Тоді Python зараз, потім можна портувати. Логіка бота однакова в обох.
```
Expected: type=project OR note, source_type=conversation, language=uk, project=[]

---

**TC-4 (source, en, with author + URL):**
```
ChromaFS: A Virtual Filesystem for AI Assistants
By Nick Chouard, Mintlify Engineering — https://mintlify.com/blog/chromafs

Traditional RAG retrieves text chunks by semantic similarity, but fails for structured documentation where users need exact syntax or multi-step reasoning. ChromaFS intercepts UNIX commands (ls, cat, grep) and translates them into queries against a Chroma vector database. Result: session creation dropped from 46 seconds to 100ms — a 460x improvement.
```
Expected: type=source, source_type=article, author="Nick Chouard", source_url="https://mintlify.com/blog/chromafs"

---

**TC-5 (log, uk, incident):**
```
16 квітня 2026, 23:14
Syncthing перестав синхронізувати папку /root/Obsidian/Vault-sunc.
Симптом: статус "Out of Sync", помилка "no space left on device".
Діагностика: df -h показав 97% заповненості кореневого розділу.
Причина: /var/log/journal займав 4.2 GB старих логів.
Дії: journalctl --vacuum-size=200M, звільнено 3.8 GB.
Результат: Syncthing відновив sync через ~2 хвилини.
```
Expected: type=log, area=[devops], tags=[syncthing, linux, vps] (no "devops")

---

**TC-6 (log, en, release notes):**
```
python-telegram-bot v21.0 — Breaking Changes

- Handler callbacks now must be async. Synchronous handlers removed.
- CallbackContext.application replaces CallbackContext.dispatcher (deprecated since v20).
- JobQueue now requires APScheduler 3.10+.
- Removed: Updater.start_webhook() — use Application.run_webhook() instead.
- New: PTBUserWarning for deprecated feature usage.

Migration guide: https://github.com/python-telegram-bot/python-telegram-bot/wiki/Transition-guide-to-Version-21.0
```
Expected: type=log, source_type=documentation, tags=[python, telegram, bot], source_url filled

---

**TC-7 (mixed uk/en with code):**
```
Щоб запустити Python бота як systemd service, треба створити unit файл.

Створи /etc/systemd/system/kb-bot.service:

[Unit]
Description=Knowledge Base Telegram Bot
After=network.target

[Service]
Type=simple
User=awaka
WorkingDirectory=/home/awaka/projects/kb-bot
ExecStart=/home/awaka/projects/kb-bot/.venv/bin/python -m src.bot
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target

Після цього: systemctl enable kb-bot && systemctl start kb-bot
Перевірка: systemctl status kb-bot
```
Expected: language=uk, type=tool OR log, area=[devops] OR [automation], tags=[systemd, python, linux], project=[]

---

**TC-8 (non-technical, uk, graceful degradation):**
```
Сьогодні зайшов до нової кав'ярні на Хрещатику. Зробили дуже хороший флет уайт — кремова текстура, не кисло. Інтер'єр мінімалістичний, є кілька місць біля вікна. Ціна 95 грн, що окей для центру. Можна повернутися.
```
Expected: type=note, area=[], tags 0–2 (no technical tags invented), body sections present
