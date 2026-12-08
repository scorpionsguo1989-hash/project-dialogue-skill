# Project Dialogue Skill（土豆姐项目对话法 · V1.1）

[English](README.md) | 简体中文 | [在线交互速查页（英文）](https://scorpionsguo1989-hash.github.io/project-dialogue-skill/) | [在线交互速查页（中文）](https://scorpionsguo1989-hash.github.io/project-dialogue-skill/zh.html) | [高清 PDF 手册（英文）](docs/project-dialogue-field-guide-en.pdf)

**把 Lauren Tan（`@poteto`，中文圈人称“土豆姐”）的 AI 协作方法论，封装成一个仅 26 行主入口、按需加载 12 场景的轻量 Agent Skill；经 Claude Code、Codex、Antigravity、Kimi Code 四家实测跑通，并合入真实生产项目压测暴露的 4 项 V1.1 防呆补丁。**

![项目对话法总览预览](docs/assets/field-guide-preview.png)

---

## 为什么不只是一个提示词合集？

市面上的同类整理大多停留在“把土豆姐推文翻成一页提示词”，或拆成 6–10 个需要背命令的独立 Skill。本仓库走的是工程实测路线：

1. **极轻单入口 + 按需加载**：`SKILL.md` 仅约 26 行，按当前卡点路由，只在需要具体细节时才读取 `references/scenarios.md`（约 62 行），避免常驻上下文膨胀。
2. **四家 Agent 共创与实测**：同一套规范文件已在 **Claude Code、Codex、Antigravity、Kimi Code** 四家完成接入与点名实跑验证。
3. **真实生产项目压测 + V1.1 四项补强**：合成样例首轮全过，但真放到线上 Web 项目做端到端巡检与测试提速时，撞出了 4 个原版提示词没有覆盖的硬坑，现已全部焊入 V1.1。
4. **配套交互速查网页 + 印刷级 PDF**：附带零外链依赖的交互速查页（支持中英文一键复制提示词与 GitHub Pages 部署）和 6 页英文高清 PDF 实战手册。

---

## 真实生产项目压测复盘（脱敏）

我们在一个正在运行的 TypeScript Web 项目与 CI 流水线上，刻意用宽泛指令（“用项目对话法巡检整个项目并修复问题”）做了端到端压测：

| 环节 | 调用场景 | 实测结果 |
| --- | --- | --- |
| 只读摸底再提问 | `#02` + `#08` | 先查线上接口、代码历史、CI 日志和数据链路，只向人抛出 3 条真正需要业务拍板的口径，没有空手反问 |
| 保护既有行为契约 | `#05` | 修改核心逻辑前先读契约测试，保住周末提前发布联动规则，未引入静默回归 |
| 性能提速与安全回退 | `#05` + `#11` | **慢测试套件从本地 417.58s / CI 334.64s 压到 V1（31.30–31.98s）；V2 跨模块缓存撞 V8 OOM，按可回退边界立即撤回；V3 逐模块清理稳定在 20.80–21.14s（连跑 3 轮，提速约 20 倍）** |
| 注释提醒转机检 | `#07` + `#12` | 排查出 SEO 标题漏同步的根因是注释写了“改这里请同步另一处”，直接改写为构建后自动化校验测试 |

### 生产压测暴露并修复的 4 个 V1.1 空白

| 编号 | 暴露出的真实问题 | 没补之前会踩什么坑 | V1.1 补强做法 |
| :---: | --- | --- | --- |
| **1** | **过期基线 / 假现状**（`#08`） | 本地主工作树停在两月前，直接“读实际文件”会把旧代码当现网现状 | 回读实际文件前，先核当前分支、远端基线与运行环境指向 |
| **2** | **有意设计 vs 真故障**（`#03`） | 浏览器巡检抓到 428/401/410 和停更接口，差点全当线上故障误报 | 报异常前先对照代码、配置与决策记录排除既定门控机制，单独简短列出已排除项 |
| **3** | **单轮数分钟的极慢基线**（`#11`） | 原版单轮跑 7 分钟，若机械强跑 3 轮改前基线要空等 21 分钟 | 极慢改前基线允许“1 轮完整本地实测 + 历史同环境 CI 记录”，改后候选仍跑 3 轮测波动并写明样本差异 |
| **4** | **宽泛口头授权下的共享依赖**（核心规则） | 站主说“全部按你建议修”，但 68 个已合并工作树里有 4 个是其余 67 个工作树与定时任务的 `node_modules` 软链宿主 | 宽泛授权不覆盖仓库与基础设施红线；批量清理/删除前先查归属与隐含软链依赖，只落地自有安全子集 |

---

## 快速安装

### 方式一：通用 `skills` CLI（推荐）

```bash
# 安装英文 V1.1 版（主推）
npx skills add scorpionsguo1989-hash/project-dialogue-skill --skill project-dialogue

# 安装中文 V1.1 版
npx skills add scorpionsguo1989-hash/project-dialogue-skill --skill project-dialogue-zh
```

### 方式二：Claude Code 插件市场

```text
/plugin marketplace add scorpionsguo1989-hash/project-dialogue-skill
/plugin install project-dialogue@project-dialogue-skill
```

### 方式三：手动克隆软链（Claude Code / Codex / Antigravity / Kimi Code）

```bash
git clone https://github.com/scorpionsguo1989-hash/project-dialogue-skill.git ~/skills/project-dialogue-skill

# 将下方 project-dialogue 换成 project-dialogue-zh 即可装中文版
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.claude/skills/project-dialogue
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.codex/skills/project-dialogue
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.gemini/config/skills/project-dialogue
ln -sfn ~/skills/project-dialogue-skill/skills/project-dialogue ~/.kimi/skills/project-dialogue
```

调用方式：Claude Code / Antigravity 用 `/project-dialogue <当前卡点>`，Codex 用 `$project-dialogue <当前卡点>`，Kimi Code 用 `/skill:project-dialogue <当前卡点>`。目标和核对方式已明确的常规小改，无需套用本 Skill，直接让 Agent 做即可。

---

## 四阶段 × 12 场景速查表

| 阶段 | 编号 | 场景 | 适用时机 |
| --- | :-: | --- | --- |
| **01 · 把问题问准** | `#01` | 借术语把需求问深 | 跨进陌生领域说不准关键词，先补行话与一手判断依据 |
| | `#02` | 先复述再逐个反问 | 背景复杂怕做偏，先让 AI 复述目标，每次只追问最关键一题 |
| | `#08` | 白话接手现状（V1.1） | 半路接手或多线并行，先核分支与现网基线再梳理变更与待拍板项 |
| **02 · 把交付讲清** | `#04` | **日常委派（推荐起点）** | 绝大多数明确任务：写清目标、可检标准、边界与交付证据 |
| | `#05` | 基线与根因重构 | 大重构或提速：先测基线、护住既有行为、在可回退范围试方案 |
| | `#06` | 有终点持续执行 | 批量清理或可机检循环：每次按实际检查结果推进或回退 |
| **03 · 拿证据核对** | `#03` | 只读查证（V1.1） | 查线上异常：先看真实日志代码，先区分有意设计与真故障 |
| | `#09` | 状态流转找反例 | 订单/审批/队列等有状态流程：动代码前走查并发、重试与超时路径 |
| | `#11` | 同条件复测提速（V1.1） | 核实性能收益：对齐环境与缓存冷热，保留多次原始波动（极慢基线写明样本差异） |
| **04 · 把经验留下** | `#07` | 给规则瘦身与对照 | 规则越写越长却反复踩坑：可机检的改脚本测试，文字规则跑对照验证 |
| | `#10` | 固化已跑通流程 | 把已实跑通过的高频流程写成 Skill，未覆盖边界单独标明 |
| | `#12` | 历史记录查重复绕路 | 老项目清债：从提交与故障历史找反复踩坑处，小步治理回归 |

---

## 溯源与开源协议

- **核心方法论**：致敬 **Lauren Tan（`@poteto`）** 在 X 公开分享的复述目标、实证验证与规则固化实践，以及她在 Cursor 插件库开源的 MIT 协议 [`pstack`](https://github.com/cursor/plugins/tree/main/pstack)。
- **12 场景编号**：沿用 **`@SUOHA_AI`** 于 2026-12-07 发布的《土豆姐是怎么跟 AI 对话的》12 场景编号便于交叉速查（[原帖](https://x.com/SUOHA_AI/status/2129810628533440681)）。
- **协议声明**：本仓库独立改写的中英文 Skill、渐进式加载结构、V1.1 生产实测补丁、交互速查网页与英文 PDF 手册均以 MIT 协议开源。
