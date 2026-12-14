# Contributing

Repo: `amrbabiker898-maker/sudanese-dialect-corpus`.

1. Fork, branch, open a PR into `main`.
2. Add Sudanese turns as JSONL. Do not rewrite existing contributor spelling to MSA.
3. Do not append a failing row to `data/sample_conversations.jsonl`. Labeled fails go in `data/leak_failset.jsonl`.
4. `app/` is a prompt lab, not TTS or ASR. Do not claim a trained accent model.
5. Score candidates with `prompts/eval-rubric.md` before calling a line gold.
