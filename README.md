# Kim Taekyu — building on Grok, and fixing what breaks

University student in Seoul. I've paid for Grok Heavy since it was a
$300 standalone plan, and Grok Build is my daily coding agent.

## I stress-test Grok Build — and patch it
Running long, goal-driven sessions, I measured and traced three
failure modes, then built my own fixes on top of the open-source code:

1. **Multi-turn collapse.** Past ~7 turns — well before the context fills —
   the agent forgets earlier instructions and breaks them. Each time,
   the output falls into a repetition loop. Comparing Qwen MoE vs dense
   models, I suspect an MoE repetition tendency plus the loop-cutoff
   that silently drops the accumulated conversation.
2. **Over-aggressive compaction.** Grok Build's compaction discards most of
   the history; Codex uses staged summarization. I ported Codex's logic
   and learned exactly where the two harnesses are incompatible.
3. **Goal loops that stall.** With a goal set, the agent keeps asking
   "Shall I finish?" before the work is done and waits forever. I wrapped
   it in a driver loop: analyze → verify completion → execute, repeat.

These fixes are private today. With Grok for Builders, I want to turn them
into public repros, issues, and upstream PRs.

## Grok Bot as my multi-agent control plane
Grok Bot runs 24/7 on its own computer. I command it from Telegram
(owner-only, with a bot-to-bot debate mode); it drives coding agents
(Grok, Claude Code, Codex) in workspaces on my Mac, connects to Gmail,
Drive and Notion, and ties OpenClaw into the same automation.

## Open agent toolkit — [github.com/clonamic](https://github.com/clonamic)
Cross-host plugins, skills and subagents (Agent Plugins 1.0.0) that run on
Grok Build, Claude Code, Codex and Cursor from one source — including
`clonamic-harness`, the AGENTS.md rule set behind my workflow, and
`clonamic-korean` for natural Korean output.

## Also
- Dinotitia × NIPA open-source hackathon (Nov 2026): worked on
  dna-factory / dna-eval (LLM fine-tuning & evaluation) — https://github.com/algocean1204/dinotitia-hackerton-2

X: [@clonamic](https://x.com/clonamic)
