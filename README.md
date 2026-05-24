# claude-cli-skill

A [Claude Code](https://claude.com/claude-code) skill that replaces direct Anthropic/OpenAI **SDK API calls** with **Claude Code CLI subprocess calls** — so your app runs on your Claude Code **subscription credits** instead of a metered `ANTHROPIC_API_KEY`.

> Built for apps that already run on a machine with an authenticated Claude Code CLI (your dev box, a VPS, a CI runner). No API key required.

## Why

If you're building a small app (Next.js route, Python backend, batch script) and you already pay for a Claude Code subscription, you don't need to pay _again_ per token through the API. This skill teaches Claude how to wire your app to shell out to the `claude` CLI instead.

## What it does

- Spawns the `claude` CLI as a subprocess and returns the response to your code
- Works for plain prompts, vision (images), and multi-turn conversations
- Handles the **#1 failure mode**: nested-session env vars that make the CLI hang or refuse to start
- Drop-in provider pattern with a `USE_CLAUDE_CLI=true` toggle, so you can switch back to the SDK any time

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/peleg-jpg/claude-cli-skill.git \
  ~/.claude/skills/claude-cli
```

Claude Code auto-discovers it. Then just ask Claude something like _"wire this app to use Claude CLI credits instead of the API key"_ and the skill kicks in.

## The one gotcha you must know

When your app runs **inside** a Claude Code session, child processes inherit `CLAUDECODE`, `CLAUDE_AGENT_SDK_VERSION`, `MCP_*`, etc. The CLI then either refuses to launch ("cannot be launched inside another Claude Code session") or hangs forever with zero output.

**Fix:** strip every `CLAUDE*` and `MCP_*` var before spawning:

```bash
for v in $(env | grep -E '^(CLAUDE|MCP_)' | cut -d= -f1); do unset $v; done;
```

The only reliable spawn pattern is `bash -c` (with the strip above) + `detached: true` + closed stdin (`stdio: ["ignore", "pipe", "pipe"]`). All three are required together.

## Minimal example (TypeScript)

```typescript
import { spawn } from "child_process";

export function spawnClaudeCLI(
  prompt: string,
  timeoutMs = 120000,
): Promise<string> {
  const escaped = prompt.replace(/'/g, "'\\''");
  const shellCmd = [
    "for v in $(env | grep -E '^(CLAUDE|MCP_)' | cut -d= -f1); do unset $v; done;",
    `/usr/local/bin/claude -p '${escaped}' --output-format json`,
  ].join(" ");

  return new Promise((resolve, reject) => {
    const child = spawn("/bin/bash", ["-c", shellCmd], {
      stdio: ["ignore", "pipe", "pipe"],
      detached: true,
    });
    let stdout = "",
      stderr = "";
    child.stdout.on("data", (d) => (stdout += d.toString()));
    child.stderr.on("data", (d) => (stderr += d.toString()));
    const timer = setTimeout(() => {
      child.kill();
      reject(new Error("timeout"));
    }, timeoutMs);
    child.on(
      "close",
      (code) => (
        clearTimeout(timer),
        code !== 0
          ? reject(new Error(`exit ${code}: ${stderr}`))
          : resolve(stdout)
      ),
    );
    child.on("error", (err) => (clearTimeout(timer), reject(err)));
    child.unref();
  });
}
```

A Python/asyncio version and a production reference (vision, background processing, JSON parsing) live in [`references/`](./references).

## CLI flags

| Flag                   | Purpose                                                        |
| ---------------------- | -------------------------------------------------------------- |
| `-p 'prompt'`          | Non-interactive single prompt                                  |
| `--output-format json` | Returns `{type, subtype, result, duration_ms, total_cost_usd}` |
| `--output-format text` | Returns raw text                                               |
| `--file path`          | Attach a file (image, PDF)                                     |

## Limitations

- No real-time streaming (CLI returns the complete response at once)
- No native `tool_use` protocol (simulate via prompt instructions)
- Higher latency than the SDK (subprocess overhead)
- Needs a machine with an authenticated Claude Code CLI
- macOS / Linux only (bash subprocess pattern)

## Files

- [`SKILL.md`](./SKILL.md) — the skill itself (procedure, patterns, flags)
- [`references/claude-cli-from-nextjs.md`](./references/claude-cli-from-nextjs.md) — full write-up: what works, what failed, TS + Python implementations, env-var table
- [`references/peleg-studio-implementation.md`](./references/peleg-studio-implementation.md) — production code: `spawnClaudeCLI()`, `parseClaudeResponse()`, vision, background jobs

## License

MIT — see [LICENSE](./LICENSE).
