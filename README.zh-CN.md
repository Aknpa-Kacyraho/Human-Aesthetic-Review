[English](README.md) | **简体中文**

# Human Aesthetic Review

**面向 AI 开发 Agent 的人类参与式感官决策 Skill。**

> 技术正确不等于审美满意。AI 可以探索、实现和测试；主观体验的最终决定权仍在创作者手中。

## 为什么

AI 能验证程序运行、资源加载和渲染完成，但不能据此宣称画面自然、音乐好听、操作爽快或玩法有趣。本 Skill 在有实质感官不确定性时才设置人工决策门，不影响常规工程自主执行。

## 工作流程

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

**真实产物规则：** 不要让用户挑选 shader 参数来代替展示渲染结果、挑选 EQ 设置来代替试听音频、或挑选游戏手感数值来代替可试玩构建。如果工具无法生成样本，应如实报告阻塞，而不是声称已完成验证。

**审批规则：** `TECHNICAL_PASS` 永远不等于 `USER_APPROVED`。`FINAL` 需要两者同时满足。明确委托的审美决策使用 `FINAL_DELEGATED`，而不是伪造人类批准。

## 安装

将**整个仓库**（至少包含 `SKILL.md`）复制到你的 Agent 的 skills 文件夹中，命名为 `human-aesthetic-review`。

| Agent | Windows（典型用户级路径） | macOS/Linux（典型用户级路径） |
|---|---|---|
| OpenCode | `%USERPROFILE%\.config\opencode\skills\human-aesthetic-review\SKILL.md` | `~/.config/opencode/skills/human-aesthetic-review/SKILL.md` |
| Codex | `%USERPROFILE%\.agents\skills\human-aesthetic-review\SKILL.md` | `~/.agents/skills/human-aesthetic-review/SKILL.md` |

查看当前版本的 skill 发现路径，必要时重启或重新加载 Agent。本仓库是一个指令型 Skill，**不是**渲染器或 ChatGPT 浏览器插件；你的 Agent 仍需要项目工具和访问权限来生成预览。

### Git 快速安装

Windows（PowerShell）：

```powershell
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git "$env:USERPROFILE\.agents\skills\human-aesthetic-review"
# OpenCode alternative:
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git "$env:USERPROFILE\.config\opencode\skills\human-aesthetic-review"
```

macOS / Linux：

```bash
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git ~/.agents/skills/human-aesthetic-review
# OpenCode alternative:
git clone https://github.com/Aknpa-Kacyraho/Human-Aesthetic-Review.git ~/.config/opencode/skills/human-aesthetic-review
```

### 可选全局规则

添加到你的 Agent 的全局 `AGENTS.md`（如果支持）：

```md
When a task contains substantial subjective visual, audio, animation, UX, narrative, or game-feel uncertainty, load `human-aesthetic-review`. Produce real comparable samples before high-cost production. Technical tests do not constitute human aesthetic approval. Continue autonomous work on objective and already approved tasks.
```

网页聊天机器人可以在项目或自定义指令中沿用同样的原则，但复制 `SKILL.md` 并不能保证它会被自动发现。

## 何时触发

用于视觉方向不确定、角色渲染、动态、镜头语言、音乐、音效设计、游戏手感、文字语气，或反复出现“看起来怪”“不好看”“没有感觉”之类抱怨的情况。对于直接明确的缺陷修复、性能优化，以及已批准方向内的低风险改动，跳过候选方案生成。

### 决策包

- 保留基线；真正有区别且经过质量筛选的候选方案（通常为 2–4 个）。
- **实际的**预览文件或可运行构建，而不只是文字描述或参数名称。
- 相同的场景/姿势/视角/曝光，或其它公平条件；公开说明改动的变量。
- 中立的 A/B/C 标签、预览说明、局限性、回滚路径。
- 明确的选择方式：选择、排序、混合、否决、给出反馈，或明确委托。
- 将技术证据与审美签收分开记录，审美签收只绑定到确切被评审的版本。

参见 [`examples/mmd-eye-review.md`](examples/mmd-eye-review.md) 和 [`examples/game-feel-review.md`](examples/game-feel-review.md)。示例是**模板**，并不表示已经生成了媒体文件。

## 核心边界

- 绝不伪造渲染结果、可运行构建、听测结果或用户批准。
- 在方向获批前，不要投入大量算力或不可逆的工作。
- 不要故意制作糟糕的候选方案，也不要用 AI 的偏好去锚定盲选。
- 反馈不会悄悄变成永久的跨项目偏好。
- 人类签收只针对特定版本有效；实质性改动可能使其失效。
- 用户可以明确委托决策，但委托必须被单独记录。
- 未经授权，绝不将私有项目资产或个人反馈上传到外部服务。

## 项目文件

```text
SKILL.md                      Agent 指令
README.md                     双语快速入门
examples/                     评估模板
CHANGELOG.md                  版本变更
CONTRIBUTING.md               贡献指南
LICENSE                       MIT 许可证
.github/ISSUE_TEMPLATE/       反馈模板
```

## 参与贡献

欢迎提出建议和真实使用中的测试报告。请说明 Agent 名称/版本、触发场景、实际生成了哪些候选方案、如何处理人类反馈，以及该 Agent 是否混淆了技术验证与审美批准。未经许可，请勿附带专有资产。

## 许可证

MIT。详见 [LICENSE](LICENSE)。
