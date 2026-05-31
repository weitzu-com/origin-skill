# 原点 Skill — 对话资产管理与 PDCA 进化系统

> 孙子曰：『知己知彼，百战不殆。』原点使你知己——每一次对话都是进化的素材。
>
> Origin Skill: Turn every Claude Code conversation into structured work logs and playbooks. PDCA-driven continuous evolution.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Built with 591](https://img.shields.io/badge/Built%20with-591%20Agent%20System-blue)](https://github.com/weitzu-com/591-agent-system)

---

## 这是什么？ / What is this?

**原点**是一个 Claude Code Skill，将与 Claude 的所有对话自动化制作成**工作日志**和**工作手册**，实现 PDCA 持续改进，让你和 Claude Code 同步进化。

**Origin** is a Claude Code Skill that automatically turns all your conversations with Claude into structured **work logs** and **playbooks**, implementing PDCA continuous improvement so you and Claude Code evolve together.

## 为什么需要？ / Why?

| 没有原点 / Without Origin | 有原点 / With Origin |
|---|---|
| 对话资产在 session 结束后蒸发 | 每次对话自动生成结构化日志 |
| 踩过的坑下次继续踩 | 教训提炼为手册，永不重犯 |
| 找不到"上次那个方案" | `/原点 查` 秒级检索全部历史 |
| 没有 PDCA，能力天花板被锁定 | 每周自动回顾，系统持续进化 |

## 目录结构 / Structure

```
00_原点知识库/
├── 工作日志/           ← /原点 记 → session 日志
│   └── YYYY/
├── 工作手册/           ← /原点 升 → 可复用标准
│   ├── 安全/  SEO/  团队/  AI开发/  品牌/  产品/
├── 索引/
│   ├── MEMORY.md       ← 自动交叉引用索引
│   └── 分类规则.md     ← 三维标签规则引擎
└── .gitignore
```

## 六个命令 / Six Commands

| 命令 | 功能 | 耗时 | PDCA |
|------|------|------|------|
| `/原点 记` | 生成工作日志 | ~30s | D (Do) |
| `/原点 升` | 升级工作手册 | ~3min | A (Act) |
| `/原点 查` | 检索日志+手册 | <1s | P (Plan) |
| `/原点 检` | PDCA 回顾报告 | ~2min | C (Check) |
| `/原点 脱敏` | 安全脱敏 | ~30s | 安全 |
| `/原点 lint` | 索引健康检查 | ~10s | 维护 |

## 工作日志模板 / Work Log Template

```markdown
---
date: YYYY-MM-DD
domain: [安全/SEO/产品/品牌/团队/AI开发]
project: [项目名]
type: [洞察/决策/步骤/模板/教训]
---

# YYYY-MM-DD 工作日志：主题摘要

## 任务目标
## 执行过程
## 关键决策
## 产出结果
## 反思
- ✅ 做得好的：
- ⚠️ 可改进的：
- 💡 新发现：
```

## 工作手册模板 / Playbook Template

```markdown
---
domain: [领域]
type: [原则/步骤/检查清单/模板]
maturity: [草稿/已验证/已废弃]
---

# 手册标题

## 为什么（Why）
> 孙子曰：[引用]

## 做什么（What）
## 怎么做（How）
### 步骤1
- [ ] 操作
- [ ] 验证

## 检查清单
## 常见错误
```

## 三维标签分类 / 3D Tag Classification

| 维度 | 说明 | 示例 |
|------|------|------|
| **领域** (domain) | 安全/SEO/产品/品牌/团队/AI开发/财务/学习 | `安全` |
| **项目** (project) | 实际项目名 | `cnps.com` |
| **知识类型** (type) | 洞察/决策/步骤/模板/教训 | `步骤` |

## 升级判定 / Promotion Rules

日志升级为手册的四个触发条件：
1. 🔢 同一主题在 3 次不同 session 中出现
2. 🏷️ 用户明确标记"记入手册"
3. ✅ 产生明确成功/失败结果，可提炼原则
4. 📋 步骤完整可复用

## PDCA 双速循环 / Dual-Speed PDCA

```
P1 快循环（每次 session）
  /原点 记 → 30s → 日志生成 + 手册偏离检测

P2 慢循环（每周）
  /原点 检 → 2min → 趋势分析 + 手册修订建议
```

## 安装 / Installation

### 方式一：克隆安装

```bash
# 克隆到 Claude Code skills 目录
git clone https://github.com/weitzu-com/origin-skill.git ~/.agents/skills/原点

# 创建符号链接
ln -s ~/.agents/skills/原点 ~/.claude/skills/原点
```

### 方式二：手动安装

1. 下载 `SKILL.md`
2. 放入 `~/.agents/skills/原点/` 目录
3. 创建符号链接到 `~/.claude/skills/原点`

### 首次配置

```bash
# 在 Claude Code 中输入
/原点 lint          # 建立索引基线
/loop 30m /原点 记   # 配置半自动提醒（推荐）
```

## 依赖 / Dependencies

- Claude Code（无外部 API 依赖）
- 本地文件系统读写权限
- 推荐配合 [591 Agent 体系](https://github.com/weitzu-com/591-agent-system) 使用

## 安全 / Security

- 8 种敏感信息模式自动脱敏（API key / token / 密码 / 邮箱 / 手机 / IP / webhook / secret）
- 工作日志不入 Git（`.gitignore` 排除）
- 3 级敏感度标记：公开 / 内部 / 机密
- GitHub 部署前执行 `/原点 脱敏 全部`

## 设计哲学 / Design Philosophy

基于《孙子兵法》五事七计：

| 五事 | 映射 |
|------|------|
| 道 | 目标对齐：每次对话的知识增量不丢失 |
| 天 | 时机节奏：session 结束一键记录 + 每周 PDCA |
| 地 | 存储架构：`工作日志/` + `工作手册/` 分层管理 |
| 将 | 执行者：Claude（自动）+ 用户（审核） |
| 法 | 规范标准：MD + frontmatter + 三维标签 + 索引 |

## 由 591 Agent 体系创建 / Built by 591

本 Skill 由 [591 Agent 体系](https://github.com/weitzu-com/591-agent-system)（五省九部一院）通过完整 PDCA 流水线创建：

```
天子(Human) → 察省 → 策省(3方案+对比) → 谏省(2轮驳回→修订) → 协省 → 九部(工/学/礼/刑/医) → 验省 → 交付
                                                                           ↓
                                                                        进院(绩效记录)
```

## License

MIT © [weitzu-com](https://github.com/weitzu-com)
