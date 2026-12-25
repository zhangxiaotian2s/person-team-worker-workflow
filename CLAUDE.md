# person-team-worker-workflow（多人团队工作流）

## 功能

一个 Claude Code skill：在一个窗口里跑完四角色分工开发。主窗口当项目经理，负责同步代码、准备环境、整编需求、派发转交；项目主管、核心程序员、QA 测试专员是独立子代理。用独立把关解决「AI 自己写、自己测、自己说完成了」没人把关的问题，同时用模型分工控制成本。

## 用法

- 触发：在 Claude Code 对话里说「按多人团队流程走：<需求>」或「多人团队工作流」。旧说法「三角色工作流」照样可用。
- 入口是 `SKILL.md`（流程总纲）。加载后主窗口先读 `references/project-manager.md`，从节点 ⓪ 准备开始；主窗口只读这一个角色文件。
- 角色文件在 `references/`：`project-manager.md`（主窗口读）、`project-lead.md`（主管子代理读）、`core-developer.md`（开发子代理读）、`qa-engineer.md`（QA 子代理读）。每派一个子代理，把它那份角色文件的绝对路径写进派发内容。
- 安装：把本目录放进 `~/.claude/skills/` 或项目的 `.claude/skills/`。目录名必须和 `SKILL.md` 头部的 `name` 一致。

## 依赖

| 依赖 | 用途 | 不可用时 |
|---|---|---|
| Agent 工具 | 派主管、开发和 QA 子代理 | 不能降级，没有独立子代理就没有把关 |
| SendMessage | 同一个子代理第二次进场 | 每次重新派一个新子代理 |
| OpenSpec | 中 / 大需求建 change | 手写 change，或退化为方案获批后实施 |
| CodeGraph | 结构性代码定位 | 改用 Grep / Read |
| Python 3 | 跑 `scripts/check-consistency.py`，只用标准库 | 没有它就没法做静态检查 |

## 测试

只有静态检查，没有自动化的行为测试：

```bash
python3 scripts/check-consistency.py
python3 scripts/check-consistency.py --installed ~/.claude/skills/person-team-worker-workflow
```

它查的是各文件之间对不对得上：引用的文件和章节、派发模板里的节点名、交回格式里的状态和结论、模型标注、旧说法残留。发现问题退出码为 1。它不验证角色在实际运行里是否照做，那要在真实项目里跑才知道。

改 `SKILL.md`、`README.md` 或 `references/` 里的任何文件后都要跑一遍。新增或修改一条规则时，先在脚本里加上对应的检查并跑出失败，再改文档跑到通过。

## 已知问题

- 静态检查覆盖不到角色的实际行为，流程改完最好在真实项目里跑一次。
- Claude Code 不让子代理用 Write 新建名为 `report.md` 的文件，所以 QA 报告叫 `qa/qa-report.md`。
- `zcode` 分支是另一套实现（ZCode 版：用户开经理窗口和主管窗口，开发和 QA 由主管窗口派子代理），条文和 `main` 已经不同，两边各改各的。

## 注意事项

- 日常改动只在 `main` 上做。`zcode` 分支没有用户明确要求时不动：不切过去改、不合并、不变基、不推送；拉取和推送只针对 `main`。
- 文档一律中文，中英文之间留一个空格，照现有文件的写法。
- 子代理的模型必须显式写：主管 `model: opus`，开发和 QA `model: sonnet`；不要用 `fork`。
- `qa/handoff-dev.md`、`qa/qa-report.md` 会随 change 归档、提交、推送，里面不能出现凭据。
- 改了 `SKILL.md` 或 `references/` 后，同步本机已安装的副本（只含 `SKILL.md` 和 `references/`），再用 `--installed` 核对。
- `.codegraph/` 和 `scripts/__pycache__/` 是本地生成物，不提交。提交只包含本任务涉及的文件，只提交到本地；推送前先问用户。
