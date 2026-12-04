# research-first

> **TL;DR**: A zero-dependency, pre-coding **reuse-first research gate skill** for AI coding agents (Claude Code, Cursor, Codex, Antigravity). It enforces internal-first inspection, bounded live documentation lookup, falsifiable `ADOPT / EXTEND / COMPOSE / BUILD` verdicts, and strict implementation redlines—eliminating wheel reinvention, API hallucinations, and endless research loops.

写代码前的硬性复用与技术选型门禁 Skill：**先查内部，再查外部，拿证据裁决，用裁决锁死后续实现**。

---

## 解决的核心痛点

1. **盲目造轮子**：AI 习惯凭惯性直接从零手写队列、解析器、调度器或工具函数，忽略已有依赖或成熟开源方案。
2. **凭记忆瞎编 API**：在已有依赖上调用不熟悉或已发生破坏性更新的接口时，编造过时参数与签名。
3. **调研死循环且管不住编码**：要么无限搜索烧光上下文，要么调研走过场、写着写着又私自退回“自己重写”。

---

## 核心机制速览

- **L0 / L1 / L2 三级触发与硬预算**
  - **L0 快速放行**：局部 Bug 修复、现有栈内仅用熟悉稳定 API 的常规改动、或用户明确要求直写 → **0 搜索秒放行**。
  - **L1 标准核验**：新增单个依赖、2–3 个候选对比或新模块 → 限 **≤ 4 次搜索 / ≤ 2 轮**，输出内联裁决单。
  - **L2 深度调研**：从零建新项目、系统架构选型、高踩坑/高锁定成本领域 → 限 **≤ 10 次搜索 / ≤ 3 轮**，必须落盘裁决单。
- **已有依赖 API 核验快通道**：老项目遇到不熟悉或高迭代依赖 API 时，**不做多候选竞品对比**，直接先扫锁文件自动推断技术栈并按锁定版本核验官方文档，锁定「版本 + 接口红线」即可编码。
- **4 条强制停机条件**：① 已得明确胜出者；② 连续 2 次换词收益归零；③ 触达分级硬预算；④ 检索通道重试 1 次仍受阻（严禁脑补伪造结果）。
- **反敷衍与证据链铁律**：
  - **零凭空引用**：所有链接、版本、许可与缺陷必须来自本会话真实工具调用，未核实信息不得作为选型或淘汰依据。
  - **BUILD 举证倒置 + 禁用借口黑名单**：判自研（`BUILD`）必须附 ≥ 2 组实际检索词与 ≥ 2 个候选的客观否决项；直接封杀“现有库太重 / 自己写更可控 / 学习成本高 / 印象中有坑”等空洞借口。
- **「复用裁决单」实施锁与退回机制**：未出裁决单禁建业务源码；下游编码必须遵守「实施红线」，遇硬阻塞须带复现证据退回修订裁决单，禁止私自改回自研。
- **零耦合开箱即用**：所有外部协作 Skill 与子代理均为可选降级，裸装环境由主代理串行完成，零报错。

---

## 极简安装方式

仓库根目录直接提供标准 [`SKILL.md`](./SKILL.md)，任意主流 AI 编程工具均可开箱即用：

```bash
# 通用 Skills CLI（推荐）
npx skills add llimozi/research-first

# Claude Code
git clone https://github.com/llimozi/research-first.git ~/.claude/skills/research-first

# Cursor
git clone https://github.com/llimozi/research-first.git ~/.cursor/skills/research-first

# Codex / Antigravity（通用 .agents 目录）
git clone https://github.com/llimozi/research-first.git ~/.agents/skills/research-first
```

或直接将仓库根目录的 [`SKILL.md`](./SKILL.md) 复制到项目级或个人级 `skills/research-first/` 目录即可生效。

---

## 实战展示（L1 输出示例）

> 以下为触发 `research-first` 后在现有 Node.js + PostgreSQL 项目中新增「异步任务队列与失败重试」能力时的典型输出（示例数据）：

```markdown
## Research Verdict（复用裁决单）
- 级别：L1 | 检索消耗：2 次搜索 / 1 轮 | 停机原因：[胜出者]
- 内部排查结论：检查 package.json 确认已使用 pg (PostgreSQL) 且无 Redis 依赖，无现成任务队列模块。

### 候选对比（仅列本会话已核实项）
| 候选 | 链接 | 维护/活跃度 | 许可证 | 核心匹配与硬伤 |
| :--- | :--- | :--- | :--- | :--- |
| pg-boss | https://github.com/timgit/pg-boss | 活跃维护（v10.x） | MIT | 原生基于现有 PostgreSQL 实现持久化队列与退避重试，零新增基础设施 |
| bullmq | https://github.com/taskforcesh/bullmq | 活跃维护（v5.x） | MIT | 功能完备，但强依赖 Redis，需为单项目额外引入并运维 Redis 实例 |

### 能力单元裁决与实施锁（下游必须遵守）
| 能力单元 | 唯一裁决 | 锁定方案 / 最小自研边界 | 否决证据（仅 BUILD 必填） |
| :--- | :--- | :--- | :--- |
| 异步任务队列与指数退避重试 | ADOPT | 采用 `pg-boss@^10` 复用现有 PostgreSQL 连接串；仅封装业务作业注册与 Handler 胶水层 | — |

### 实施红线（给后续计划与编码）
- 必须复用：`pg-boss` v10.x 官方 `send()` / `work()` API（已按官方 v10 迁移文档核对 `retryLimit` 与 `retryBackoff` 选项）
- 禁止自研：禁止手写数据库任务轮询器、分布式锁表或重试调度循环
- 退回条件：若单队列吞吐实测超过 PostgreSQL 承载阈值（如持续 > 2,000 jobs/s），须停手并带压测数据退回更新裁决为引入 Redis/BullMQ，禁止私自重写调度器
```

---

## License

[MIT](./LICENSE)
