# Awesome Loop Engineering Examples

> Loop engineering: designing systems that prompt coding agents, instead of
> prompting them yourself. Or, per Boris Cherny (Claude Code, Anthropic):
> "I don't prompt Claude anymore. I have loops running that prompt Claude and
> figure out what to do. My job is to write loops."

A curated list of loop runners, orchestrators, and — most importantly —
real software that loops built. Star counts noted as of July 2026.

## The technique

- [Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/) — Geoffrey Huntley's original writeup: `while :; do cat PROMPT.md | claude-code; done`, specs, fix_plan.md, self-maintained AGENT.md
- [Loop Engineering](https://addyosmani.com/blog/loop-engineering/) — Addy Osmani names the discipline: automations, worktrees, skills, connectors, sub-agents, state
- [A Brief History of Ralph](https://www.humanlayer.dev/blog/brief-history-of-ralph) — HumanLayer's production experience, including the nightly-throttle lesson
- [The Ralph Wiggum Loop](https://www.codecentric.de/en/knowledge-hub/blog/the-ralph-wiggum-loop-autonomous-code-generation-with-a-fresh-context) — the from-scratch workflow: spec, checkable task list, one task per fresh-context iteration

## Built by loops

Software whose commits came from a loop, not a keyboard.

- [ghuntley/cursed](https://github.com/ghuntley/cursed) ★646 — a complete Gen-Z programming language (Zig compiler, LLVM backend, stdlib) from three months of `while true`; the repo still contains [the committed prompt](https://github.com/ghuntley/cursed/blob/main/specs/stdlib/PROMPT.md) that authored its stdlib specs
- [repomirrorhq/repomirror](https://github.com/repomirrorhq/repomirror) ★653 — "we put a coding agent in a while loop and it shipped 6 repos overnight": full codebase ports (React→Vue, Python→TS, TS→Python) for under $800; [the field report](https://github.com/repomirrorhq/repomirror/blob/main/repomirror.md)
- [dexhorthy/kustomark-ralph-bash](https://github.com/dexhorthy/kustomark-ralph-bash) ★41 — the same project built twice on a livestream, once with a bash loop, once with [the official plugin](https://github.com/dexhorthy/kustomark-ralph-plugin), for comparison

## Loop runners and orchestrators

Tools whose job is running the loop.

- [cobusgreyling/loop-engineering](https://github.com/cobusgreyling/loop-engineering) ★6,050 — practical patterns, starters and CLI tools (loop-audit, loop-init, loop-cost)
- [mikeyobrien/ralph-orchestrator](https://github.com/mikeyobrien/ralph-orchestrator) ★2,986 — hardened Ralph implementation for autonomous agent orchestration
- [michaelshimeles/ralphy](https://github.com/michaelshimeles/ralphy) ★2,911 — one bash script, many agents: Claude Code, Codex, OpenCode, Cursor, Qwen, Droid — loops until the PRD is complete
- [Th0rgal/open-ralph-wiggum](https://github.com/Th0rgal/open-ralph-wiggum) ★1,837 — `ralph "prompt"` starts a loop; prompt files, status checks, multiple agent backends
- [anthropics/claude-code — ralph-wiggum plugin](https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum) — the official plugin (see HumanLayer's history for a critical review of it)
- [agrimsingh/ralph-wiggum-cursor](https://github.com/agrimsingh/ralph-wiggum-cursor) ★492 — Cursor CLI implementation with deliberate context management
- [tzachbon/smart-ralph](https://github.com/tzachbon/smart-ralph) ★412 — Ralph loop plus structured specification workflow and smart compaction
- [coleam00/ralph-loop-quickstart](https://github.com/coleam00/ralph-loop-quickstart) ★158 — a quickstart for doing the loop right without the plugin
- [AsyncFuncAI/ralph-wiggum-extension](https://github.com/AsyncFuncAI/ralph-wiggum-extension) ★134 — Gemini CLI extension
- [eduardolat/clancy](https://github.com/eduardolat/clancy) ★118 — a supervisor for your loops: the checker that isn't the maker
- [soderlind/ralph](https://github.com/soderlind/ralph) ★89 — GitHub Copilot CLI runner: clean slate every iteration until a stop condition
- [askbudi/juno-code](https://github.com/askbudi/juno-code) ★54 — Ralph meets Kanban: one task per iteration, automatic progress tracking, git commits

## Specialized loops

The technique applied outside plain coding.

- [muratcankoylan/ralph-wiggum-marketer](https://github.com/muratcankoylan/ralph-wiggum-marketer) ★764 — an autonomous copywriter as a Claude Code plugin
- [vibeforge1111/vibeship-suparalph](https://github.com/vibeforge1111/vibeship-suparalph) ★101 — a Supabase security scanner driven by a loop
- [vibeforge1111/vibeship-idearalph](https://github.com/vibeforge1111/vibeship-idearalph) ★53 — loops that generate ideas and PRDs, feeding the loops that build them

## Agent platforms loops run on

- [anthropics/claude-code](https://github.com/anthropics/claude-code) ★136k — `claude -p` is the loop body in most examples above
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) ★79k — AI-driven development platform
- [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) ★19.7k — the NeurIPS 2024 paper that showed agent-computer interface design alone moves outcomes (3.8% → 12.5% on SWE-bench)
- [humanlayer/humanlayer](https://github.com/humanlayer/humanlayer) ★11k — tooling for agents on hard problems in complex codebases, by the team behind much of the Ralph production lore

## Why loops work (research)

- [Large Language Monkeys](https://arxiv.org/abs/2407.21787) — repeated sampling scales solved issues log-linearly (15.9% → 56% on SWE-bench Lite at 250 attempts); attempts are cheap if verification is real
- [LLMs Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) — why the checker must not be the maker
- [Reflexion](https://arxiv.org/abs/2303.11366) — feedback persisted as text between attempts (the PROGRESS.md idea, with a citation)
- [Self-Refine](https://arxiv.org/abs/2303.17651) — iterate-with-feedback works where the feedback is groundable

## More lists

- [snwfdhmp/awesome-ralph](https://github.com/snwfdhmp/awesome-ralph) ★910 — curated Ralph resources

## Contributing

PRs welcome. One line per entry, a reason why it's interesting, and prefer
things that exist and run over things that are announced.

## License

[CC0](LICENSE) — public domain.
