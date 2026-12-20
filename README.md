# 2026 下半年最新 RLVR 奖励设计与后训练范式深度调研报告

**在线交互式 HTML 报告（GitHub Pages）**：[https://stein-wang0226.github.io/rlvr-reward-design-survey/](https://stein-wang0226.github.io/rlvr-reward-design-survey/)

## 核心调研范围（2026 H2）

本报告聚焦 2026 下半年（2026.07–2026.12）头部旗舰模型与最新学术工作在 **RLVR（基于可验证奖励的强化学习）** 奖励设计、沙箱安全防作弊与长程多轮信用分配上的代际演进：

- **旗舰模型后训练与奖励架构拆解**：
  - **DeepSeek-V4 / V4.1**：取消独立标量 RM，引入 **Actor-Judge 同体自演进生成式奖励模型（GRM）** + 10+ 垂直专家分轨 GRPO + TileLang 全词表 **多教师在线蒸馏（OPD）** + 动态深思剪枝奖励。
  - **Kimi K3 / K3.1 Pro**：2.8T MoE 百万上下文**持久化沙箱状态同步**、确定性程序断言矩阵、`low / high / max` 原生思考预算策略，以及高预算下的 **评测感知（Evaluation Awareness）** 攻防洞察。
  - **MiniMax-M4（2026.12）**：*Forge V2.0* 架构下 **28 条垂直专家轨道并行 RL**、*MSynth* + ***Mill* 验证器捷径审计闭环（Shortcut Taxonomy）**，以及异步 GRPO 底座上的 **MOPD（Token 级逆 KL 优势）**。
  - **ByteDance Seed-2.0 / Zhipu GLM-5 / Qwen GSPO**：**事后技能自蒸馏（Hindsight Skills OPD）**、异步切片下 **Value Critic 回归**、以及稀疏 MoE 序列级似然比裁剪（**GSPO**）。
- **年末多轮 Agent 自蒸馏归因前沿**：`VALVE`、`ADRS`、`AgentOPSD`、`RISED`（回报一致性门控特权自蒸馏）与 PyTorch 参考实现。
- **Harbor / Terminal-Bench 沙箱防作弊加固契约**：测试后置挂载、`python -I` 环境隔离与捷径审计脚本范式。

## 仓库目录结构

- `index.html`：自包含学术风交互式 HTML 报告（内联矢量 SVG 架构图、目录滚动高亮、支持一键打印导出 PDF）。
- `rlvr-reward-design-2026h2-report.md`：Markdown 原稿版本。
- `assets/`：全量本地化的 KaTeX 与 Highlight.js 静态资源及字体（零外部 CDN 依赖，国内与离线环境秒开）。
