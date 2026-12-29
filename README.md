# Codex 多人团队工作流

`person-team-worker-workflow` 用两个 Codex 聊天组织开发。项目经理准备仓库、环境和需求简报，并在用户授权后推送。项目主管评估需求、发起确认、安排开发和独立 QA，最后把验证结果和提交区间交回经理。

## 安装

将 `codex` 分支克隆到 Codex 的用户级 skills 目录。

```bash
mkdir -p ~/.codex/skills
git clone --branch codex --single-branch \
  https://github.com/zhangxiaotian2s/person-team-worker-workflow.git \
  ~/.codex/skills/person-team-worker-workflow
```

如果这个目录已有旧版 Skill，先在其他目录克隆，再将 `SKILL.md`、`references/` 和 `agents/openai.yaml` 复制到已有目录。安装好后，在 Codex 聊天中调用 `$person-team-worker-workflow`。

## 开始任务

在项目经理聊天（推荐 **6.2 Sol · 中**）发送：

```text
【多人团队工作流｜Codex】加载 skill「person-team-worker-workflow」。角色：项目经理｜节点：⓪ 准备｜项目：<项目根目录绝对路径>
需求：<用户原话>
```

经理准备好后会给出一份可复制的简报。把整块简报贴到项目主管聊天（推荐 **5.6 Terra · 极高**），由主管完成需求评估并请你确认范围及是否安排独立 QA。主管默认用 `codex exec` 派发开发和 QA，任一时点只运行一个子代理。收尾后，把主管给出的最终任务简报贴回经理聊天并确认推送范围。

## 角色说明

| 角色 | 职责 |
|---|---|
| [项目经理](references/project-manager.md) | 同步仓库、准备环境、交接需求简报、核对并执行推送 |
| [项目主管](references/project-lead.md) | 评估范围、主持确认、派发并接收开发与 QA、收尾 |
| [核心程序员](references/core-developer.md) | 先写测试，再实施、自测和本地提交 |
| [QA 测试专员](references/qa-engineer.md) | 按已批准的验收条件独立测试、复测并报告结果 |

完整流程、模型选择及交接格式见 [SKILL.md](SKILL.md)。源站的 [ZCode 版](https://github.com/zhangxiaotian2s/person-team-worker-workflow/tree/zcode) 和 [Claude Code 版](https://github.com/zhangxiaotian2s/person-team-worker-workflow/tree/main) 各有自己的安装和派发方式。
