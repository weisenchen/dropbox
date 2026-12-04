# 📦 Dropbox - Knowledge Repository

个人知识库，归档整理各类技术文档和 AI 相关内容。

## 📁 目录结构

```
dropbox/
├── Devin/              # Devin AI Agent 相关文档
├── AI-Builders/        # AI Builders Digest 摘要
├── AI-Skills/          # AI Skills 市场与 Agent 技能研究报告
└── README.md
```

## 📚 内容分类

### Devin/
Devin AI Agent 的完整使用指南和最佳实践：

| 文件 | 说明 |
|------|------|
| `DEVIN_ORG_UNIT_ADMIN_GUIDE_2026_EN.md` | ⭐ **Org Unit 管理运营指南（英文）** - 组织单元设计与边界、RBAC/SCIM、预算树与分层限额、环境蓝图与 Rollout 健康度、安全策略、KPI 与 30/60/90 落地计划 |
| `DEVIN_TEAM_ORG_ADMIN_OPERATIONS_GUIDE_2026.md` | ⭐ **Team Admin 运营指南** - 团队级日常运营与 ACU 优化（不含基础设施/权限） |
| `DEVIN_ORG_ADMIN_COMPLETE_GUIDE_2026.md` | Org Admin 完全指南 - 企业级组织管理与安全治理 |
| `GITHUB_COPILOT_SKILLS_SETUP_GUIDE_2026.md` | GitHub Copilot Skills 完全指南 - 项目级与全局 Skills 配置 |
| `DEVIN_MANAGED_DEVINS_COORDINATOR_WORKER_GUIDE_2026.md` | Managed Devins 完全指南 - Coordinator-Worker 架构与并行 Agent 编排 |
| `DEVIN_SKILLS_STEP_BY_STEP_GUIDE_2026.md` | Skills 完全指南 - 从零开始创建和使用 Devin Skills |
| `DEVIN_MASTER_GUIDE_2026.md` | Devin 完全指南 - 综合入门教程 |
| `DEVIN_COMPLETE_GUIDE_2026.md` | Devin 完整功能指南 |
| `DEVIN_ACU_COST_MANAGEMENT_GUIDE.md` | ACU 成本管理与优化指南 |
| `DEVIN_AGENTS_EFFICIENT_USAGE_GUIDE.md` | 高效使用 Devin 的最佳实践 |
| `DEVIN_MULTI_AGENT_ORCHESTRATION_GUIDE.md` | 多 Agent 编排指南 |
| `DEVIN_ORG_MANAGEMENT_REPORT.md` | 组织管理与协作报告 |
| `DEVIN_PLAYBOOK_SKILLS_GUIDE_EN.md` | Devin Playbook 与 Skills 指南（英文版） |

### AI-Skills/
AI Skills 市场与 Agent 技能研究报告（2026）：

| 文件 | 说明 |
|------|------|
| `AI_SKILLS_MARKETPLACE_LEADERBOARD_REPORT_2026.md` | ⭐ AI Skills 市场排行榜报告 - skills.sh 全时段 Top 30 + 发行商格局 |
| `AI_SKILLS_MARKETPLACE_LEADERBOARD_REPORT_2026_EN.md` | ⭐ AI Skills Marketplace Leaderboard Report (English) - Top 30 + publisher landscape |
| `GITHUB_COPILOT_MAXIMUM_EFFECTIVENESS_GUIDE_2026.md` | ⭐ GitHub Copilot 高效能使用指南 - 方案/模型/工具选择/客制化/工作流 |
| `GITHUB_COPILOT_MAXIMUM_EFFECTIVENESS_GUIDE_2026_EN.md` | ⭐ GitHub Copilot Maximum-Effectiveness Guide (English) - plans/models/tools/workflows |
| `MATTPOCOCK_SKILLS_EVALUATION_REPORT_2026.md` | ⭐ mattpocock/skills 评估报告 (English) - 37 skills × 现有 Hermes skills 关系与安装建议 |

### AI-Builders/
每日 AI 领域建设者动态摘要（自动更新）：

- `latest.md` - 最新一期摘要
- `ai-builders-digest-*.md` - 历史摘要归档

**内容来源：**
- 🎙️ 5 个 AI Podcast (Latent Space, Training Data, No Priors 等)
- 🐦 25 位 AI Builder 的 X/Twitter 动态 (Sam Altman, Andrej Karpathy, Garry Tan 等)

**更新时间：** 每天晚上 7:00 (America/Toronto)

---

## 🔧 自动化

AI-Builders 内容通过 `follow-builders` skill 自动获取并推送：
- Cron 任务：每天晚上 7 点运行
- 自动生成 digest 并推送到此仓库

---

最后更新：2026-04-13
