# Furclip Review Starter

**Free, open-source AI pull request reviewer — zero dependencies, no code checkout.**

Drop one workflow file into any GitHub repository and get an actionable PR review comment from any OpenAI-compatible chat model (DeepSeek by default). It reads the PR diff through the GitHub API, posts **one** review comment (updates it on later runs instead of spamming), and can act as a simple `blocker`-only gate.

> This is a lightweight open-source starter from the team behind **[Furclip](https://furclip.cn/)** — an AI coding agent & cloud workspace that goes beyond comments: it can investigate the codebase, fix findings, run tests, open draft PRs, and track CI feedback. The starter does **not** require a Furclip account.

## Quick start

Create `.github/workflows/ai-review.yml`:

```yaml
name: AI PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - name: Furclip Review Starter
        uses: eerikinghuang-afk/furclip-review-action@v0.1.0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          FURCLIP_REVIEW_API_KEY: ${{ secrets.FURCLIP_REVIEW_API_KEY }}
        with:
          model: deepseek-chat
          gate: "false"
```

Then add the model API key in **Repository → Settings → Secrets and variables → Actions → New repository secret**:

- `FURCLIP_REVIEW_API_KEY` — API key for your OpenAI-compatible model provider (DeepSeek by default).

Open a non-draft PR: the Action reads its files, sends a bounded diff to the model, and posts one Markdown review comment. Push again and it updates the same comment instead of creating duplicates.

### Using another OpenAI-compatible provider

Set these environment variables on the step:

```yaml
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          FURCLIP_REVIEW_API_KEY: ${{ secrets.FURCLIP_REVIEW_API_KEY }}
          FURCLIP_REVIEW_BASE_URL: https://your-provider.example/v1
        with:
          model: your-model-id
```

The endpoint called is `${FURCLIP_REVIEW_BASE_URL}/chat/completions` (OpenAI Chat Completions JSON shape). DeepSeek default base URL: `https://api.deepseek.com/v1`. `OPENAI_API_KEY` / `OPENAI_BASE_URL` are accepted as fallbacks for local testing.

## What it does

1. Reads the PR title/body and changed files (`GET /repos/:owner/:repo/pulls/:number/files`) with the workflow `GITHUB_TOKEN`.
2. Builds a bounded prompt (default 60,000 diff chars, 12,000 per file, max 100 files) that treats the PR title/body/diff as **untrusted data**.
3. Calls an OpenAI-compatible Chat Completions endpoint, asking for strict JSON:
   ```json
   {
     "summary": "one-sentence conclusion",
     "findings": [
       { "file": "src/auth.js", "line": 42, "severity": "blocker",
         "comment": "What is wrong and why", "suggestion": "optional replacement code" }
     ]
   }
   ```
4. Renders a Markdown review grouped by `blocker` / `major` / `minor` / `nit`, with optional `suggestion` blocks.
5. Creates or updates **one** PR comment containing the marker `<!-- furclip-review-starter:v1 -->`.
6. Writes `blocker-count`, `finding-count`, `review-summary` outputs and the Markdown to `$RUNNER_TEMP/furclip-review.md` and the job step summary.

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `model` | `deepseek-chat` | Model id sent to the Chat Completions endpoint. |
| `gate` | `false` | When `true`, exits `1` if at least one `blocker` finding exists (for a required check). |
| `comment-on-pr` | `true` | Post/update the review comment. Set `false` to only use outputs/step summary. |
| `max-files` | `100` | Max changed files reviewed (1–300). |
| `max-diff-chars` | `60000` | Max total diff characters sent (1,000–200,000). |
| `fail-on-api-error` | `false` | When `true`, a GitHub/model API error exits `3`; default keeps PRs unblocked and logs the error. |

### Outputs

| Output | Description |
| --- | --- |
| `blocker-count` | Number of `blocker` findings. |
| `finding-count` | Total findings. |
| `review-summary` | One-line summary from the model (sanitized single line). |

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Done (or non-`pull_request` event; or a non-gate API error with `fail-on-api-error=false`). |
| `1` | `gate: true` and a `blocker` finding was reported. |
| `2` | Missing `GITHUB_TOKEN` or model API key. |
| `3` | API/model failure with `fail-on-api-error: true`. |

## Security model and limitations

- **No PR code execution.** The Action never checks out or runs code from the PR; it only calls GitHub REST APIs and your configured model endpoint.
- **Avoids `pull_request_target`.** Use the `pull_request` event as shown; forked PRs do not receive repository secrets, so the Action cannot exfiltrate them. A maintainer can re-run with approval if they choose.
- **Least-privilege token.** Workflow needs `contents: read` and `pull-requests: write` (for the comment). It does not write repository files, create commits, approve, or merge.
- **Prompt-injection resistance is best-effort.** The model is instructed to treat PR content as untrusted data, and the Action never executes anything the model says. Still, a model can be fooled or hallucinate; **always treat AI findings as suggestions for human review**. Do not configure the Action as a sole required status check without assessing false positives.
- **Only one comment.** Existing `furclip-review-starter:v1` marker comment is updated; other review comments are left untouched.
- **Bounded input/cost.** Diff size and files are capped; model output is capped to 2,500 tokens. You pay your model provider for usage; this repository has no telemetry or Furclip account requirement.
- **Not a fixer.** It only comments. It does not modify code, run tests, push commits, or resolve CI.

## Local testing

Zero npm dependencies (Node.js 20+ built-in `fetch`):

```bash
node --check index.js
node test/test.js
```

The test suite starts a local mock GitHub + model HTTP server and covers JSON parsing, prompt untrusted-data/truncation handling, comment create/update dedupe, `gate` exit codes, missing-key/non-PR-event handling, and `comment-on-pr=false`.

## Want fixes, not just review comments?

[Furclip](https://furclip.cn/) is an AI coding agent for desktop and cloud workspaces: it can read the codebase, reproduce issues, implement changes, run tests, open **draft PRs**, and bring CI/review feedback back to the agent. The Review Starter is intentionally small and standalone; [try Furclip](https://furclip.cn/) when you want to close the loop from review comment to a tested change.

## License

MIT © 2026 Furclip. See [LICENSE](LICENSE).
