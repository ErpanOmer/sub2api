# Custom fork notes

This fork carries a small frontend-only patch on top of upstream
[`Wei-Shaw/sub2api`](https://github.com/Wei-Shaw/sub2api):

- Follows upstream v0.2.30 CC-Switch import behavior as the baseline:
  - `openai` -> Codex (official export template, no custom catalog/context/features additions).
  - `composite` -> official client-selection dialog (Claude Code / Codex HTTP / Gemini CLI).
  - `opencode_go` -> direct Codex HTTP import by default.
  - `anthropic` -> Claude, `gemini` -> Gemini, `grok` -> Grok Build, `antigravity` -> existing behavior.
- Composite / OpenCode imports that resolve to `app=codex` add the local customizations:
  - `model_context_window = 1000000`
  - `model_auto_compact_token_limit = 900000`
  - `model_catalog_url = "<baseUrl>/models?format=codex"`
  - `[features] api_key_model_discovery = true`
- Default Codex model:
  - `composite` / `openai`: `gpt-6.1-sol`
  - `opencode_go`: `deepseek-v4.1-flash`

## Image publishing

`.github/workflows/build-custom-release.yml`:

1. Polls upstream release tags daily at 03:15 UTC (11:15 CST) or runs on `workflow_dispatch`.
   GitHub can disable scheduled workflows in public repositories after 60 days
   without repository activity. Each upstream release merge adds a commit and
   keeps the repository active; in addition, the `keepalive` job refreshes
   `.github/custom-heartbeat.txt` whenever it is older than 30 days, which keeps
   the repository active even when upstream has no new release for a long time.
   If the schedule ever gets disabled anyway, run `workflow_dispatch` manually;
   an external cron calling the GitHub dispatch API is the fallback.
2. Merges the new upstream release tag into this fork's `main` (fails on conflict).
3. Runs the CC-Switch import / KeysView frontend tests.
4. Builds `linux/amd64` and pushes:
   - `ghcr.io/erpanomer/sub2api:<version>-ccs`
   - `ghcr.io/erpanomer/sub2api:custom`
5. Pushes the merged `main` and tag `v<version>-ccs`.

If a merge conflict occurs, the workflow fails before publishing and the
production server keeps the previous image. Resolve the conflict locally by
merging the upstream tag into `main`, rerun the tests, push, and dispatch the
workflow again.

## Server upgrade

Use the tagged image and keep the upstream version label (e.g. `0.2.29`):

```yaml
image: ghcr.io/erpanomer/sub2api:0.2.29-ccs
```

Build/pull the new image before the maintenance window, then follow the normal
backup / stop / final dump / start / post-check procedure.
