<!--
  Sync Impact Report
  ==================
  Version change: N/A → 1.0.0 (initial constitution)
  Modified principles: N/A (new)
  Added sections:
    - Core Principles (3 principles)
    - Technical Constraints (Next.js + Local-First)
    - Development Workflow (独立测试 + 渐进上线)
    - Governance
  Removed sections: N/A
  Templates requiring updates:
    - .specify/templates/plan-template.md: ✅ compatible (Constitution Check is dynamic)
    - .specify/templates/spec-template.md: ✅ compatible (generic template, no changes needed)
    - .specify/templates/tasks-template.md: ✅ compatible (user-story driven, aligns with independent testing principle)
  Follow-up TODOs: None
-->

# 问卷调研系统 Constitution

## Core Principles

### I. 数据本地化与透明计算 (Local-First Data & Transparent Computation)

本项目 MUST 将所有用户数据存储在浏览器本地（使用 localStorage / IndexedDB）。

- 所有业务数据 MUST NOT 上传至任何云端服务器或第三方服务。
- 涉及数据处理的网络请求 MUST 采用 Mock 方式模拟，数据交互逻辑必须在客户端完成闭环。
- 任何数据处理步骤 MUST 对用户可见、可验证——计算过程透明，不应有"黑箱"操作。
- 数据导入/导出 MUST 支持标准化格式（如 JSON、CSV），确保用户对自身数据拥有完全控制权。

**理由**：确保用户隐私安全，消除数据泄露风险，建立用户对系统的信任。本地化方案也降低了运维成本和服务端依赖。

### II. 面向普通用户的简约交互 (User-Centered Simplicity)

系统 MUST 以非技术用户为核心设计目标，交互流程 MUST 在 3 步以内完成任一核心操作。

- UI 组件 MUST 使用直观的中文标签与引导文案，避免使用技术术语。
- 每个页面 MUST 有明确且单一的操作目标，不应将多个不相关的操作混在同一页面。
- 错误提示 MUST 用通俗语言解释问题并给出可操作的解决建议，而非展示技术错误码。
- 无障碍性 MUST 满足 WCAG 2.1 AA 级别基本要求（色彩对比度、键盘可导航性）。

**理由**：问卷调研的目标用户涵盖各年龄段与技术背景，简约直观的体验是保证问卷回收率与数据质量的前提。

### III. 独立可测与渐进上线 (Independent Testability & Progressive Deployment)

每个功能模块 MUST 可独立开发、独立测试、独立部署，不依赖其他模块的实现完成度。

- 用户故事 MUST 按照优先级（P1/P2/P3）排序，P1 必须可独立交付为一个可用的 MVP。
- 每个功能模块 MUST 拥有独立的测试用例覆盖（单元测试 + 集成测试）。
- 新功能上线 MUST 遵循"实现 → 独立验证 → 合并 → 渐进发布"流程。
- 功能切换（Feature Flag） MUST 用于控制新功能的可见性，允许在未完成的功能上继续集成而不影响现有用户。

**理由**：渐进式交付确保每个迭代都能产出可验证的价值，降低集成风险，支持快速反馈循环。

## Technical Constraints

本项目基于 **Next.js** 框架构建，必须遵守以下技术约束：

- **渲染策略**：优先使用客户端渲染 (CSR) 或静态站点生成 (SSG)，因为 Mock 数据在客户端管理，不依赖服务端运行时。
- **状态管理**：使用 React Context 或轻量级状态管理（如 Zustand），状态 MUST 与 localStorage 同步持久化，保证刷新不丢失数据。
- **Mock 方案**：使用 MSW (Mock Service Worker) 或拦截层统一管理 Mock 数据，开发/生产环境 MUST 使用同一套 Mock 逻辑，确保行为一致性。
- **样式方案**：推荐 Tailwind CSS 或 CSS Modules，MUST 支持响应式布局（移动端 + 桌面端），确保普通用户在不同设备上均能正常使用。
- **类型安全**：MUST 使用 TypeScript，所有 Mock 数据接口必须有明确的类型定义。
- **打包部署**：必须输出纯静态资源（`next export` 或静态导出），可直接托管在任意静态文件服务器上。

## Development Workflow

- **分支策略**：功能分支以 `feature/###-description` 命名，每个分支对应一个独立用户故事。
- **代码审查**：每个 PR MUST 至少经过一次审查才能合并，审查者 MUST 验证 Constitution 原则合规性。
- **测试要求**：
  - 核心业务逻辑 MUST 有单元测试覆盖（Jest + React Testing Library）。
  - 用户故事关键路径 MUST 有端到端测试覆盖（Playwright）。
  - Mock 数据接口 MUST 通过契约测试验证数据结构正确性。
- **集成节奏**：每日合并到主分支（Trunk-Based Development），通过 Feature Flag 控制未完成功能的可见性。
- **版本发布**：遵循语义化版本 (SemVer)，每次发布 MUST 附带 Changelog 说明变更内容。

## Governance

本 Constitution 是项目开发的最高准则，所有设计决策、代码审查和架构讨论 MUST 以其为基准。

- **修订流程**：任何修改 MUST 以 PR 形式提交，附带修改理由与影响分析，经团队评审后更新版本号。
- **版本管理**：遵循语义化版本——
  - MAJOR：原则的删除或根本性重新定义
  - MINOR：新增原则或大幅扩展已有指导
  - PATCH：措辞澄清、错字修正、非语义性调整
- **合规审查**：每个 Sprint 结束时 MUST 回顾 Constitution 合规性，记录偏差并制定修正计划。
- **运行时参考**：日常开发中可参考 `CODEBUDDY.md` 获取补充性技术指引，但必须服从 Constitution 中定义的强制性约束（MUST）。

**Version**: 1.0.0 | **Ratified**: 2026-05-25 | **Last Amended**: 2026-05-25
