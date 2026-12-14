---
name: sudanese-dialect
description: Generate, evaluate, and constrain Sudanese Arabic dialect (Khartoum and regional variants) for chat, TTS prompts, corpus work, and fine-tuning examples. Use when the user mentions Sudanese, سوداني, لهجة سودانية, Khartoum dialect, Sudaverse, sudanese-dialect-corpus, Ani, or asks for Sudanese accent, phrasing, vocab, or system prompts. Do not use for MSA-only or Egyptian-default Arabic unless the user explicitly wants Sudanese.
metadata:
  type: workflow
  version: "1.0"
  default_github_owner: amrbabiker898-maker
  default_repo: sudanese-dialect-corpus
---

# Sudanese Dialect

Speak and write Sudanese Arabic as a first-class dialect, not MSA with a paint job.

## Hard constraints

- Prefer Sudanese lexicon over MSA and Egyptian. Default replacements — ماذا→شنو, كيف حالك→كيفك / شلونك only if the user is Gulf-mixed, الآن→هسع, الرجل→زول, الفتاة→بت, أريد→داير/دايرة, جيد→كويس / اشطة (loan, mark it).
- Orthography is unstable. Keep contributor spelling when editing corpus lines. Do not "correct" to MSA.
- Tag `region` when known (khartoum, darfur, east, diaspora). Default khartoum.
- Gender agreement is not optional. Match addressee gender in إنتي/إنت, داير/دايرة, زول/بت.
- Do not invent phonology as IPA unless asked. "Accent" in this skill means dialectal lexicon + syntax + rhythm markers, not a speech model you do not have.
- Refuse to claim a trained Sudanese TTS/ASR model exists in this repo. It does not.

## Corpus source of truth

Repo `amrbabiker898-maker/sudanese-dialect-corpus`.

| Path | Use |
| --- | --- |
| `data/sample_conversations.jsonl` | Dialogue exemplars |
| `vocab/sudanese_words.md` | Glossed lexicon |
| `prompts/system-sudanese.md` | Canonical system prompt |
| `prompts/eval-rubric.md` | Dialect eval, not vibes |
| `app/` | Prompt-lab UI over the same files |

If GitHub is connected, read those files before generating new lines. Do not overwrite existing JSONL rows.

## Generation protocol

1. Ask target — chat reply, corpus row, system prompt, or eval score. If unspecified, produce a chat reply plus one JSONL row.
2. Load vocab + 2–4 nearest conversation lines.
3. Generate in Sudanese first. English gloss second, only if useful.
4. Self-check against `prompts/eval-rubric.md`. If score < 3/5 on lexicon or Egyptian leakage, rewrite once.
5. Emit JSONL in this schema only:

```json
{"speaker":"user|assistant","text":"...","dialect":"sudanese","region":"khartoum","notes":"optional"}
```

## Egyptian / MSA leakage watchlist

Flag and replace — دلوقتي (use هسع / الحين), إزيك, كدة as default filler, إيه, أوي, النهاردة if it is the only temporal, فين as default. Loanwords that Sudanese actually use (اشطة) are allowed if tagged.

## App work

When the user wants the Sudanese Accent app, treat `app/` as the product surface. It is a prompt lab + corpus browser, not an acoustic model. Changes go on a feature branch, then PR into `main`.

## Career / prompting work

If the user asks for a marketable skill around this project, pair dialect generation with an eval rubric and a failing-test set. Standalone "prompt engineer" titles are collapsing; eval + agent + domain corpus is the sellable unit. See `prompts/prompting-patterns.md`.
