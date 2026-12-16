# Cutting OpenClaw Token Costs

Practical tweaks I use to keep OpenClaw token usage and API bills down.

*Adapted from Arnold Oberleiter's guide.*

> **Note:** Config keys and model IDs change between releases—run `openclaw models list` and check your version's docs before copying these verbatim.

## 1. Keep startup context lean

Long histories and oversized memory files burn input tokens on every turn.

At session start:
- Load only `SOUL.md`, `USER.md`, `IDENTITY.md`, and today's `memory/YYYY-MM-DD.md` (if it exists).
- Skip loading all of `MEMORY.md`, full chat history, and old tool outputs by default—search memory on demand instead.
- Write decisions, blockers, and next steps to the daily file so you can start fresh sessions without losing state.

## 2. Default to a smaller model

I run `claude-haiku-5-5` for routine work and switch to `claude-sonnet-5-5` only for architecture, tough debugging, or heavy reasoning.

In `~/.openclaw/openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-haiku-5-5"
      },
      "models": {
        "anthropic/claude-haiku-5-5": { "alias": "haiku" },
        "anthropic/claude-sonnet-5-5": { "alias": "sonnet" }
      }
    }
  }
}
```

## 3. Offload heartbeats to a local model

Periodic checks rarely need a frontier model. Pull or select a small local model like `qwen3:4b` in Ollama:

```bash
ollama pull qwen3:4b
```

![Selecting qwen3:4b in Ollama](images/ollama-qwen3-4b.png)

Then route heartbeats to it and isolate their context so they don't drag in your main session history:

```json
{
  "agents": {
    "defaults": {
      "heartbeat": {
        "every": "1h",
        "model": "ollama/qwen3:4b",
        "lightContext": true,
        "isolatedSession": true
      }
    }
  }
}
```

*(Make sure your local `ollama` provider is configured in `models.providers`, and test that the small model is reliable enough for your checks.)*

## 4. Cap automated runs

Loops and broad searches burn budgets fast. Add pacing rules to your automation prompts:

```text
- Wait at least 5s between API calls and 10s between searches.
- Cap search batches at 5 queries.
- Group related work into one pass.
```

Set hard daily/monthly spend limits (e.g. $5/day, $200/month) in your **provider's billing settings**—a text rule won't stop a runaway loop on its own.

## 5. Keep workspace files short

`SOUL.md` and `USER.md` are injected constantly, so keep them brief and don't duplicate reference docs inside them.

**`SOUL.md`**

```markdown
# SOUL.md

- Default to Haiku (`haiku`) for routine work.
- Switch to Sonnet (`sonnet`) for complex debugging or architecture.
```

**`USER.md`**

```markdown
# USER.md

Name:
Timezone:
Current goals:
Preferences:
```

## 6. Prune stale context for prompt caching

Prompt caching saves the most on static prefixes (system instructions, reference docs) and loses value if giant, changing tool outputs keep getting re-cached. Use `cache-ttl` pruning so expired tool results roll off automatically:

```json
{
  "agents": {
    "defaults": {
      "contextPruning": {
        "mode": "cache-ttl",
        "ttl": "1h"
      }
    }
  }
}
```

## 7. Measure before and after

Use OpenClaw's CLI to verify what is actually running:

```bash
openclaw status --usage    # provider usage windows
openclaw models status     # active model and auth
openclaw models list       # available model IDs
```

Compare similar tasks before and after changes by checking average context size, whether the default model is really being used, heartbeat routing, and cache hits.

**Optional:** If you want per-session breakdowns from local transcripts, look at the community [OpenClaw Token Usage skill](https://clawhub.ai/lujohn74/skills/openclaw-token-usage). Review its files before installing, and stick to Markdown or JSON output rather than opening raw CSV exports in a spreadsheet (the skill's security notes flag a CSV formula-injection risk).

## Quick checklist

- [ ] Load only core files + today's memory at session start
- [ ] Set `anthropic/claude-haiku-5-5` as default and `anthropic/claude-sonnet-5-5` as alias
- [ ] Route heartbeats to a local model with `isolatedSession` and `lightContext`
- [ ] Enforce hard spend limits in your provider's billing dashboard
- [ ] Trim `SOUL.md` and `USER.md` down to essentials
- [ ] Enable `cache-ttl` context pruning
- [ ] Verify routing and usage with `openclaw status --usage`
