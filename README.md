# TrussC Development Skill

AI agent skill for [TrussC](https://github.com/TrussC-org/TrussC) — a lightweight creative coding framework based on sokol, with an API similar to openFrameworks.

## What's Included

| File | Contents |
|------|----------|
| `SKILL.md` | Entry point: the loop, look-up procedure, project skeleton, conventions, trusscli essentials, pitfalls |
| `of-differences.md` | Where guessing from openFrameworks goes wrong |
| `recipes.md` | Short canonical snippets for common tasks (all compile on `main`) |
| `architecture.md` | Structuring apps with the Node hierarchy, Mods and events |
| `ui-patterns.md` | Widgets, mouse events, panels, LayoutMod |
| `graphics.md` | Which pixel class, strokes, depth and blend, text, shaders |
| `runtime.md` | Frame rate modes, hot reload, threads, timers, audio and MIDI callbacks |
| `utils.md` | JSON, XML, text and file IO, `getDataPath` |
| `verify.md` | Runtime verification through the app's MCP server, evidence rules, report format |
| `addon-authoring.md` | Creating and publishing addons |

The exhaustive API reference (every class, method and overload) is not in the skill:
agents get it from the TrussC docs search MCP (`trussc_search` / `trussc_get`) or from
the headers under `core/include/` in a TrussC checkout.

## Install

It is a folder of Markdown files in the Agent Skills format. Clone it into the
skills directory of your AI coding agent:

```bash
git clone https://github.com/TrussC-org/trussc-dev-skill.git <skills-dir>/trussc-dev
```

| Agent | Skills directory |
|-------|------------------|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor (2.4+) | `.cursor/skills/` or `.agents/skills/` in the project; it also discovers skills in the two directories above |

Any other agent that reads Agent Skills works the same way. An agent without skill
support can still be pointed at `SKILL.md` as plain instructions. Update with `git pull`.

## Usage

The agent loads the skill when it writes TrussC C++ code. It gives the agent the
build → run → verify loop, the rules that change slowly between releases, and a
procedure for looking up exact names instead of guessing them from openFrameworks.
For best results also connect the docs search server (`https://api.trussc.org/mcp`).

It was written against TrussC v0.9.1 and is updated after TrussC releases; `git pull`
now and then.

## License

MIT
