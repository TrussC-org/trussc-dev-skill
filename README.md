# TrussC Development Skill

AI agent skill for [TrussC](https://github.com/TrussC-org/TrussC) — a lightweight creative coding framework based on sokol, with an API similar to openFrameworks.

## What's Included

| File | Contents |
|------|----------|
| `SKILL.md` | Entry point — development loop, build workflow, essential patterns, common pitfalls |
| `architecture.md` | Design philosophy — structuring apps with the Node hierarchy and Mods |
| `app-lifecycle.md` | App class, window, input, logging, math, threading, path/filesystem helpers |
| `utils.md` | Data utilities bundled in core — JSON (`tc::Json`), XML (`tc::Xml`), text/file IO, `getDataPath` |
| `graphics.md` | Drawing primitives, Color, Image/Pixels/Texture/Fbo/Shader |
| `node-system.md` | Node/RectNode hierarchy, events, layout, UI design patterns |
| `verify.md` | Runtime verification — MCP screenshots, input injection, ImGui driving, video recording, profiler, evidence rules |
| `addon-authoring.md` | Creating & publishing addons (registry, addon.json, CI) |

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

The agent loads the skill when it writes TrussC C++ code. It gives the agent:

- Build system (CMake presets, trusscli)
- API patterns (Node hierarchy, event-driven rendering, method chaining)
- Thread safety rules (Pixels vs Texture/Image/Fbo)
- UI widget design patterns (ScrollContainer, LayoutMod, Event/EventListener)
- Runtime verification through the app's MCP server (screenshots, input, recording, profiler)
- 20 common pitfalls and how to avoid them

It follows TrussC `main` (v0.9.x).

## License

MIT
