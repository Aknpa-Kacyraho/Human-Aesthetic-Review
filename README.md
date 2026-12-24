# Human Aesthetic Review

**A human-in-the-loop aesthetic decision skill for AI coding agents.**  
**面向 AI 开发 Agent 的人类参与式感官决策 Skill。**

> Technical correctness is not the same as aesthetic satisfaction. AI can explore, implement, and test; the creator retains the final say on subjective experience.

## Why / 为什么

AI agents can verify that code runs, assets load, and a render completes. Those checks cannot establish whether a face feels natural, a sound is satisfying, an interface looks right, or a game is fun. This skill adds a *human decision gate* only where subjective uncertainty matters, without turning ordinary engineering tasks into approval bureaucracy.

AI 能验证程序运行、资源加载和渲染完成，但不能据此宣称画面自然、音乐好听、操作爽快或玩法有趣。本 Skill 在有实质感官不确定性时才设置人工决策门，不影响常规工程自主执行。

## Workflow / 工作流程

```text
Classify task (objective / subjective / mixed)
       │
       ├── Objective → AI fixes & tests autonomously
       └── Subjective or mixed → diagnose technical defects
                                  ↓
                             preserve baseline
                                  ↓
                        create 2–4 real alternatives
                                  ↓
                        compare under fair conditions
                                  ↓
                         HUMAN DIRECTION GATE
                       choose / mix / reject / delegate
                                  ↓
                        implement approved direction
                                  ↓
                         technical regression checks
                                  ↓
                          HUMAN FINAL REVIEW
                                  ↓
                            FINAL / revise
```

**Real artifact rule:** do not ask users to pick shader parameters instead of showing renders, EQ settings instead of audio, or game-feel numbers instead of playable builds. If tools cannot produce samples, report the blocker rather than claiming validation.

**Approval rule:** `TECHNICAL_PASS` is never `USER_APPROVED`. `FINAL` requires both. Explicitly delegated aesthetic decisions use `FINAL_DELEGATED`, not fabricated human approval.

## Install / 安装

Copy the **entire repository** (or at minimum `SKILL.md`) into your agent's skills folder, named `human-aesthetic-review`.

| Agent | Windows (typical user-level path) | macOS/Linux (typical user-level path) |
|---|---|---|
| OpenCode | `%USERPROFILE%\.config\opencode\skills\human-aesthetic-review\SKILL.md` | `~/.config/opencode/skills/human-aesthetic-review/SKILL.md` |
| Codex | `%USERPROFILE%\.agents\skills\human-aesthetic-review\SKILL.md` | `~/.agents/skills/human-aesthetic-review/SKILL.md` |

Check the current version's skill discovery paths and restart/reload the agent if necessary. This repository is an instruction skill, **not** a renderer or a ChatGPT browser plugin; your agent still needs project tools and access to generate previews.

### Quick install with Git / Git 快速安装

Windows (PowerShell):

```powershell
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git "$env:USERPROFILE\.agents\skills\human-aesthetic-review"
# OpenCode alternative:
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git "$env:USERPROFILE\.config\opencode\skills\human-aesthetic-review"
```

macOS / Linux:

```bash
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git ~/.agents/skills/human-aesthetic-review
# OpenCode alternative:
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git ~/.config/opencode/skills/human-aesthetic-review
```

### Optional global rule / 可选全局规则

Add to your agent's global `AGENTS.md` (if supported):

```md
When a task contains substantial subjective visual, audio, animation, UX, narrative, or game-feel uncertainty, load `human-aesthetic-review`. Produce real comparable samples before high-cost production. Technical tests do not constitute human aesthetic approval. Continue autonomous work on objective and already approved tasks.
```

A web chatbot may use the same principles in project/custom instructions, but copying `SKILL.md` does not guarantee it will be automatically discovered there.

## When to activate / 何时触发

Use for uncertain visual direction, character rendering, motion, camera language, music, sound design, game feel, prose voice, or repeated complaints like “looks weird” / “不好看” / “没有感觉”. Skip candidate generation for straightforward bug fixes, performance optimizations, and low-risk changes within an already approved direction.

### What a decision package contains / 决策包

- Preserved baseline; genuinely distinct, quality-screened alternatives (normally 2–4).
- **Actual** preview files or runnable builds, not only prose or parameter names.
- Same scene/pose/view/exposure or otherwise fair conditions; disclose changed variables.
- Neutral A/B/C labels, instructions for preview, limitations, rollback path.
- Clear options: choose, rank, blend, reject, give feedback, or explicitly delegate.
- Separate technical evidence and aesthetic sign-off tied to the exact reviewed version.

See [`examples/mmd-eye-review.md`](examples/mmd-eye-review.md) and [`examples/game-feel-review.md`](examples/game-feel-review.md). Examples are **templates**, not claims that media files have been generated.

## Core safeguards / 核心边界

- Never fabricate renders, playable builds, listening tests, or user approval.
- Do not spend large amounts of compute or irreversible effort before direction approval.
- Do not create deliberately bad alternatives or anchor a blind choice with AI's preference.
- Feedback does not silently become a permanent cross-project preference.
- Human sign-off is version-specific; material changes can invalidate it.
- The user may explicitly delegate decisions, but delegation is recorded distinctly.
- Never upload private project assets or personal feedback to an external service without authorization.

## Repository contents / 项目文件

```text
SKILL.md                      Agent instructions / Agent 指令
README.md                     Bilingual quick start / 中英说明
examples/                     Review templates / 评估示例
CHANGELOG.md                  Version history / 版本变更
CONTRIBUTING.md               Contribution guide / 贡献指南
LICENSE                       MIT license
.github/ISSUE_TEMPLATE/       Feedback template / 反馈模板
```

## Contribute / 参与贡献

Suggestions and real-world test reports are welcome. Please report the agent name/version, trigger scenario, what candidates were actually generated, how human feedback was handled, and whether the agent confused technical with aesthetic approval. Do not attach proprietary assets without permission.

## License

MIT. See [LICENSE](LICENSE).
