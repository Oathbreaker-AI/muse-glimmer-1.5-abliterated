# Muse Glimmer 1.5 Uncensored API: Muse Glimmer 1.5 Abliterated

A guide to **Muse Glimmer 1.5 Abliterated**, the uncensored version of Meta's December 2026 open model: what it is, what it costs, which effort to pick, and tested setup files for Claude Code, Codex, OpenCode and Hermes.

[Oathbreaker AI](https://oathbreaker.ai/models/muse-glimmer-1-5-abliterated?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=intro) hosts it as a prepaid API that works with OpenAI and Anthropic clients. You send ordinary requests, with no jailbreak prompt to maintain and no GPU to run.

| | |
|---|---|
| Model ID | `oathbreaker-muse-glimmer-1.5` |
| Base URL | `https://oathbreaker.ai/v1` |
| API formats | Chat Completions, Responses, Anthropic Messages |
| Context window | 131,072 tokens to plan with |
| Input | Text and images |
| Price per 1M tokens | $0.16 input, $0.02 cached input, $0.48 output |

**[Get an API key](https://oathbreaker.ai/dashboard?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=key)** · [Quick start](#quick-start) · [Agent setup](#set-up-muse-glimmer-15-in-your-coding-agent) · [Questions](#questions)

## Contents

- [What is Muse Glimmer 1.5 Abliterated?](#what-is-muse-glimmer-15-abliterated)
- [What is new in Muse Glimmer 1.5?](#what-is-new-in-muse-glimmer-15)
- [Do you need a Muse Glimmer 1.5 jailbreak?](#do-you-need-a-muse-glimmer-15-jailbreak)
- [Pick the effort: low for small jobs, high for code](#pick-the-effort-low-for-small-jobs-high-for-code)
- [What we tested before launch](#what-we-tested-before-launch)
- [Quick start](#quick-start)
- [Prices and limits](#prices-and-limits)
- [Set up Muse Glimmer 1.5 in your coding agent](#set-up-muse-glimmer-15-in-your-coding-agent): [Claude Code](#claude-code) · [Codex](#codex) · [OpenCode](#opencode) · [Hermes](#hermes) · [Any OpenAI-compatible client](#any-openai-compatible-client)
- [Settings worth having before an agent gets a shell](#settings-worth-having-before-an-agent-gets-a-shell)
- [Questions](#questions)
- [How this repo is checked](#how-this-repo-is-checked)

## What is Muse Glimmer 1.5 Abliterated?

Muse Glimmer 1.5 Abliterated is Meta's Muse Glimmer 1.5 with its trained refusals reduced by an edit to the model's weights. That edit is called abliteration. Your agent's own instructions work as written.

People use two words for this kind of model:

- **Uncensored** describes the result: a model that answers ordinary requests the original would decline.
- **Abliterated** describes the method: the change is made inside the weights, so it's there on every request.

The [abliterated models guide](https://oathbreaker.ai/guides/abliterated-models?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=what-is) covers the idea in more depth.

## What is new in Muse Glimmer 1.5?

- **Built for agents.** Meta trained it for coding, tool calls and long tasks.
- **Ahead of its size.** It scores 31 on Artificial Analysis' Intelligence Index, the highest of any open-weights model under 40 billion parameters. Qwen 4 35B scores 24.
- **Fewer tokens for the same work.** On the previous version of that index it used 66,200 output tokens a task, against 205,100 for Qwen 4. Output is the dearest part of a bill.
- **You set how hard it thinks.** Every request can ask for low, high or max effort.

| Test, original models at xhigh effort | Muse Glimmer 1.5 | Qwen 4 35B |
|---|---|---|
| DeepSWE v1.1 | 74.1% | 63.0% |
| Terminal-Bench 4.1 | 34.9% | 21.2% |
| FrontierCode-AA 2.0 | 26.2% | 16.1% |

Scores are for the original models, from [Meta's model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B). Meta released the weights on December 18, 2026.

## Do you need a Muse Glimmer 1.5 jailbreak?

No. A jailbreak is a prompt written to talk a model out of refusing, and it has to be rewritten each time the model or its host changes. With Muse Glimmer 1.5 Abliterated the change is already in the model, so you send a normal request with no special system prompt.

| | Jailbreak prompt | Abliterated model |
|---|---|---|
| Where the change is | In your prompt | In the weights |
| Upkeep | Rewrite it when it stops working | None |
| Your system prompt | Shared with the jailbreak | All yours |
| Tokens | Paid for on every request | None added |

There are no jailbreak prompts in this repo because the model doesn't need them. More on the difference: [jailbreak vs abliterated, model by model](https://oathbreaker.ai/guides/jailbreak-vs-abliterated?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=jailbreak).

## Pick the effort: low for small jobs, high for code

Muse Glimmer 1.5 thinks before it answers, and the thinking counts toward `max_tokens`. Set `reasoning_effort` on each request:

- **low** for titles, summaries and simple edits.
- **high** for coding and agent work, as Meta recommends.

When a request names none, the API uses high.

Leave `max_tokens` out, or set 8,192 or more. In our test on December 30, 2026, three everyday questions with no limit set took 1,764 to 3,280 output tokens at high effort, thinking included. At low, the same three took 547 to 1,129. You pay for the tokens it writes, not for the limit.

## What we tested before launch

We ran these on the live model on December 30, 2026, through the same gateway code your requests use:

- **A long prompt.** The model read 251,047 tokens with three codes hidden in them, and all three came back. In your own work, plan with 131,072.
- **Tool calls.** 6 of 6 checks passed, among them a 300-line file written in one call and a task that took several turns.
- **Caching.** A 117,190-token history sent twice. The second time, 116,992 of those tokens were billed at the cached rate.
- **Images.** It read a PNG, a JPEG, a WebP, a GIF and a screenshot returned by a tool.
- **Everyday questions with no limit set.** All 3 finished.

## Quick start

1. Create an account and an API key in the [console](https://oathbreaker.ai/dashboard?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=quickstart). The key is shown once. A new account's first key comes with $0.10 of free credit, up to about 40 agent requests on this model, and no card is needed. Add prepaid credit (from $5) to keep going.
2. Put the key in your environment at a hidden prompt, so it stays out of your shell history:

   ```sh
   printf 'Oathbreaker API key: '; read -rs OATHBREAKER_API_KEY; export OATHBREAKER_API_KEY; printf '\n'
   ```

   PowerShell 7.2 or later:

   ```powershell
   $env:OATHBREAKER_API_KEY = Read-Host -MaskInput "Oathbreaker API key"
   ```

3. Send one small request ([`examples/curl.sh`](examples/curl.sh)):

   ```sh
   curl https://oathbreaker.ai/v1/chat/completions \
     -H "Authorization: Bearer $OATHBREAKER_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"oathbreaker-muse-glimmer-1.5","messages":[{"role":"user","content":"Write a failing test for a CSV import that drops the last row."}],"max_tokens":8192}'
   ```

Credit is prepaid. A one-time purchase never refills on its own, and a request your balance can't cover is refused with HTTP 402 and costs nothing.

Already in a coding agent? Paste this and it sets itself up:

```text
Read https://oathbreaker.ai/connect.md and set me up with Oathbreaker AI. Use oathbreaker-muse-glimmer-1.5 as the main model. In Claude Code, set CLAUDE_CODE_AUTO_COMPACT_WINDOW=100000.
```

## Prices and limits

USD per one million tokens. [`scripts/verify.mjs`](scripts/verify.mjs) compares these tables with the live model list every week. You can read that list yourself, without a key: `curl https://oathbreaker.ai/v1/models`.

<!-- prices:start -->
| Model | Input | Cached input | Output |
|---|---|---|---|
| `oathbreaker-muse-glimmer-1.5` | $0.16 | $0.02 | $0.48 |
| `oathbreaker-deepseek-v4.1-flash-1214` | $0.40 | $0.05 | $1.20 |
| `oathbreaker-glm-5.4` | $3.00 | $0.30 | $4.00 |
<!-- prices:end -->

[Members](https://oathbreaker.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=pricing) on any monthly plan pay 25% less, which makes Muse Glimmer 1.5 $0.12 input, $0.015 cached input and $0.36 output. Output includes reasoning tokens.

<!-- cost:start -->
**What an agent step costs:** 48,000 tokens of context with 84% of it cached, plus 4,000 tokens of thinking and answer, comes to $3.96 per 1,000 steps, or $2.97 for members.
<!-- cost:end -->

Coding agents send the whole conversation again on every step, so most of their input is text the model has already seen. That's why the cached price matters more than the headline one.

<!-- limits:start -->
| Limit | `oathbreaker-muse-glimmer-1.5` |
|---|---|
| Context window | 131,072 tokens to plan with, counting input and output |
| Maximum output | 20,480 tokens per request, including reasoning |
| Function calling | Up to 128 tool definitions, streamed or not |
| Reasoning | low, high or max, set per request |
| Request size | 1,572,864 bytes, up to 2,048 messages |
<!-- limits:end -->

The same key also reaches Kimi K3.1 Pro, GLM-5.3 and Qwen 4. [Every model, price and limit](https://oathbreaker.ai/models?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=models).

## Set up Muse Glimmer 1.5 in your coding agent

Each file reads your key from `OATHBREAKER_API_KEY`, so set it first ([step 2 above](#quick-start)) and start the agent from the same terminal.

A good pairing is GLM-5.4 for the main work and Muse Glimmer 1.5 for the many small jobs around it: summaries, titles, bulk edits and first drafts.

### Claude Code

Claude Code speaks the Anthropic Messages format, which the API serves directly. Every model alias points at Muse Glimmer 1.5, background tasks too.

```sh
source configs/claude-code/env.sh
claude -p "Reply with OK"
```

To keep GLM-5.4 as the main model, set `ANTHROPIC_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL` to `oathbreaker-glm-5.4` and leave the Haiku alias on Muse Glimmer 1.5.

In PowerShell, run `. configs/claude-code/env.ps1`. The files: [`env.sh`](configs/claude-code/env.sh), [`env.ps1`](configs/claude-code/env.ps1). Full guide: [Muse Glimmer 1.5 and other uncensored models in Claude Code](https://oathbreaker.ai/agents/claude-code?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=claude-code).

### Codex

Codex uses the Responses API. Merge [`configs/codex/config.toml`](configs/codex/config.toml) into `~/.codex/config.toml`, keeping its first four lines above any `[section]`, then:

```sh
codex exec "Reply with OK"
```

Full guide: [Codex setup](https://oathbreaker.ai/agents/codex?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=codex).

### OpenCode

Check your version with `opencode --version`, then merge the matching file into `~/.config/opencode/opencode.json` or your project's `opencode.json`:

- OpenCode 1.x: [`configs/opencode/opencode.json`](configs/opencode/opencode.json)
- OpenCode 2.x: [`configs/opencode/opencode.v2.json`](configs/opencode/opencode.v2.json)

```sh
opencode run --model oathbreaker/oathbreaker-muse-glimmer-1.5 "Reply with OK"
```

To use it for OpenCode's background jobs only, add `"small_model": "oathbreaker/oathbreaker-muse-glimmer-1.5"` at the top level. Full guide: [OpenCode setup](https://oathbreaker.ai/agents/opencode?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=opencode).

### Hermes

Outside any Hermes conversation, run `hermes model`, choose **Custom endpoint** and enter:

<!-- hermes:start -->
| Prompt | Value |
|---|---|
| API base URL | `https://oathbreaker.ai/v1` |
| API key | your key, at Hermes's masked prompt |
| API mode | Chat Completions |
| Model | `oathbreaker-muse-glimmer-1.5` |
| Context length | `131072` |
<!-- hermes:end -->

Start a new conversation and send `Reply with OK`. Full guide: [Hermes setup](https://oathbreaker.ai/agents?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=hermes#hermes).

### Any OpenAI-compatible client

Set the base URL to `https://oathbreaker.ai/v1` and the model to `oathbreaker-muse-glimmer-1.5`.

- Python, with the `openai` package: [`examples/chat.py`](examples/chat.py)
- JavaScript, with the `openai` package: [`examples/chat.mjs`](examples/chat.mjs)
- curl: [`examples/curl.sh`](examples/curl.sh)

Each example sends one request and waits up to 650 seconds, enough for a long answer.

## Settings worth having before an agent gets a shell

An agent acts on text you didn't write, whatever model it runs. These four settings suit any model:

- **Ask before shell commands,** and allow only the few you're happy to run unattended.
- **Run unattended jobs in a container** with just the project folder mounted.
- **Commit before a long run,** so you can review the whole change as one diff.
- **Give the agent its own API key** with a spending limit, set in your console.

Use the model for lawful work you're authorized to do. The [terms](https://oathbreaker.ai/terms?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=terms) apply to every request.

## Questions

### Is there an uncensored Muse Glimmer 1.5 API?

Yes. Oathbreaker AI serves Muse Glimmer 1.5 Abliterated as `oathbreaker-muse-glimmer-1.5` at `https://oathbreaker.ai/v1`, with streaming, image input and function calling, for $0.16 input, $0.02 cached input and $0.48 output per million tokens.

### Is Muse Glimmer 1.5 Abliterated the same as Muse Glimmer 1.5 Uncensored?

They're two names for the same kind of model. "Uncensored" is what people search for, and "abliterated" is how it's made: by editing the weights to reduce trained refusals.

### Can I use Muse Glimmer 1.5 in Claude Code?

Yes. Set `ANTHROPIC_BASE_URL` to `https://oathbreaker.ai`, `ANTHROPIC_AUTH_TOKEN` to your Oathbreaker AI key and `ANTHROPIC_MODEL` to `oathbreaker-muse-glimmer-1.5`, or source [`configs/claude-code/env.sh`](configs/claude-code/env.sh). Claude Code's own tools and file edits work as they are.

### Which reasoning effort should I use for Muse Glimmer 1.5?

High for coding and agent work, low for titles and summaries. Set it with `reasoning_effort` on each request. A `finish_reason` of `length` means `max_tokens` wants raising, because thinking counts toward it.

### Can I run Muse Glimmer 1.5 Abliterated locally?

Yes. At 4 bits the weights are about 17 to 25 GB, and Meta aims its 4-bit versions at 24 and 32 GB machines. The hosted API is for everything else: a laptop, a server without a graphics card, or several agents working at once. The [hardware checker](https://oathbreaker.ai/local?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=local) suggests a build for your own machine.

### Who runs this?

Oathbreaker AI, operated by Formacha LLC. Muse Glimmer 1.5 itself comes from Meta, which has no part in this service; Oathbreaker AI runs the API, accounts, keys and billing. For help, email support@oathbreaker.ai with the error message and request ID, and leave your key out of it.

## How this repo is checked

- **Every week, automatically.** `node scripts/verify.mjs` (Node.js 22 or later, no key needed) compares the setup files, prices, context and output limits and the cost example above with the live `GET /v1/models`. It runs on every push and every Monday.
- **In the agents themselves.** On December 30, 2026, Claude Code, Codex and OpenCode 1.x each loaded their file here and connected to the API.

Something not working? Open an issue with the tool, its version and the error message, without your key.

## More from Oathbreaker AI

- [Quality report](https://oathbreaker.ai/benchmarks?utm_source=github&utm_medium=readme&utm_campaign=muse-glimmer-1-5-abliterated&utm_content=benchmarks): refusals, tool calls and agent tasks, with every answer published
- Setup repos for [GLM-5.4](https://github.com/Oathbreaker-AI/glm-5.4-abliterated), [GLM-5.3](https://github.com/Oathbreaker-AI/glm-5.3-abliterated), [Kimi K3.1 Pro](https://github.com/Oathbreaker-AI/kimi-k3.1-pro-abliterated), [DeepSeek V4.1 Flash 1214](https://github.com/Oathbreaker-AI/deepseek-v4.1-flash-1214-abliterated), [Hy4.1 Flash](https://github.com/Oathbreaker-AI/hy4.1-flash-abliterated) and [Qwen 4](https://github.com/Oathbreaker-AI/qwen4-35b-a3b-abliterated)
- [Oathburn](https://github.com/Oathbreaker-AI/oathburn), the open-source tool for making your own abliterated models

## License

MIT. See [LICENSE](LICENSE).
