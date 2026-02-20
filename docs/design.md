# Release-Bench: 面向 Release 级别的 Coding Agent 评测基准

## 1. 项目概述

Release-Bench 是一个评测 coding agent 在复杂、长程软件工程任务上表现的 benchmark。与 SWE-bench 评测单个 issue 修复不同，Release-Bench 以两个相邻 release 之间的完整变更作为任务单元，使用 changelog 作为 problem statement，使用新增/变更的单元测试作为评测信号。

这一设计更贴近真实生产场景——开发者日常工作中经常需要根据需求文档（类似 changelog）完成一系列功能开发、bug 修复和代码重构，而非仅仅修复单个 issue。

## 2. 相关工作

### 2.1 SWE-bench 系列

- **SWE-bench** (Princeton, 2023): 开创性的 issue-based benchmark，从 GitHub PR 构建评测任务。单 issue 粒度，单轮 patch 生成。
- **SWE-bench Pro** (Scale AI, 2025): 仍是 issue-based，但选取更难的 issue（1,865 个问题，41 个 repo）。重点在抗污染（GPL + 商业代码库）和企业级复杂度。与我们的思路正交——它是"更难的 issue"，我们是"release 级别的演进"。
- **SWE-PolyBench** (Amazon, 2025): 扩展语言多样性（Java/JS/TS/Python），但仍是 issue-based。解决的是语言覆盖问题，不是任务粒度问题。

### 2.2 SWE-EVO（直接竞品）

SWE-EVO (FPT Software AI Center + 墨尔本大学, 2024.12, arxiv 2512.18470) 与我们的核心思路高度重合——用 release notes 作为 problem statement，用版本间测试作为评测标准。

**SWE-EVO 的关键局限：**

1. **规模极小**: 仅 48 个任务、7 个 Python 仓库，统计意义有限
2. **测试识别缺失**: FAIL_TO_PASS 和 PASS_TO_PASS 字段为占位符 `"..."`，未实际识别具体测试用例，评测不完整
3. **测试/代码分离粗糙**: 仅通过文件名是否包含 "test" 来判断，容易误分类
4. **无难度分级**: 不区分 patch/minor/major release 的难度差异
5. **无质量筛选**: 不过滤 changelog 质量、diff 规模、测试覆盖率
6. **仅支持 Python**: 未利用多语言评测能力
7. **无实验设计**: 未研究 changelog 质量、辅助信息等因素对 agent 表现的影响
8. **评测框架简单**: 仅用 OpenHands 和 SWE-agent 两个 scaffold，未针对现代 agent 能力设计评测

### 2.3 其他相关工作

- **Cline Bench** (2025): 面向 local-first agent workflow，不同赛道
- **SWE-bench Live**: 持续从新 issue 中收集数据，防止数据污染的思路值得借鉴

## 3. Release-Bench 的贡献

### 3.1 核心差异化（vs SWE-EVO）

1. **规模化数据集**: 目标数百至上千个 release pair（vs SWE-EVO 的 48 个），覆盖数十个仓库，具备统计显著性
2. **完整的测试识别**: 真正在 Docker 环境中运行测试，精确识别 FAIL_TO_PASS 和 PASS_TO_PASS（vs SWE-EVO 的占位符）
3. **多语言覆盖**: Python/Java/JS/TS/Go/Rust 等（vs SWE-EVO 仅 Python）
4. **难度分级体系**: 基于版本跳跃、diff 规模、模块数等多维度自动分级
5. **系统化实验设计**: 2×2 因子实验（见第 7 节），研究 changelog 质量和辅助信息对 agent 表现的影响
6. **自动化 Pipeline**: 可扩展的数据收集脚本，支持持续集成新 release 数据

### 3.2 独特贡献

1. **Guardrail 评测框架**: 铺平 SOTA coding agent（Claude Code、Cursor、Windsurf 等）的标准化评测路径，支持 RALPH 循环、skills、memory 等现代 agent 能力
2. **PRD-Agent 交互研究**: Changelog 本质上是一种 PRD（产品需求文档），研究其质量对 agent 执行效果的影响，对人-AI 协作的需求描述规范具有现实指导意义
3. **长程规划能力评测**: 通过提供/不提供 commit/PR/issue trajectory 信息，评测 agent 的自主规划能力 vs 人类指导下的执行能力
4. **与 SWE-bench 生态兼容**: 使用相同仓库、复用基础设施，便于横向对比，体现 release 级别任务的难度提升

## 4. 与 SWE-bench 的对比

| 维度 | SWE-bench | Release-Bench |
|------|-----------|---------------|
| 任务粒度 | 单个 issue → 单个 PR | 两个 release 之间的完整变更 |
| Problem Statement | issue 描述 | changelog / release notes |
| Gold Solution | 单个 PR 的 patch | 两个 release 之间的完整 diff |
| 典型改动规模 | 1-5 个文件，10-100 行 | 5-50+ 个文件，100-2000+ 行 |
| Agent 交互模式 | 单轮生成 patch | RALPH 循环，多轮迭代 |
| 评测信号 | FAIL_TO_PASS + PASS_TO_PASS | 同 SWE-bench，但测试量更大 |
| 难度 | 中等 | 高 |
| 部分完成度 | 二元（解决/未解决） | 连续（按测试通过比例） |

## 5. 数据收集流程

### 5.1 Pipeline 概览

```
GitHub Repo
    ↓
[Step 1] 拉取 release 列表及 changelog
    ↓
[Step 2] 对相邻 release pair 计算 diff，分离代码 patch 和 test patch
    ↓
[Step 3] 在 base_release 环境中运行 target_release 的测试，识别 FAIL_TO_PASS
    ↓
[Step 4] 按筛选标准过滤，生成 task instance
    ↓
task-instances.jsonl
```

### 5.2 筛选标准

一个合法的 task instance 必须满足：
- 两个 release 之间存在代码变更（非纯文档/配置变更）
- changelog / release notes 非空且有实质内容
- test_patch 非空（存在测试变更）
- FAIL_TO_PASS 非空（新测试在旧代码上确实失败，说明测试覆盖了新变更）
- diff 规模在合理范围内（见难度分级）

### 5.3 复用 SWE-bench 基础设施

- 仓库配置（依赖、测试命令、Python 版本等）直接复用 `swebench/harness/constants/`
- Docker 镜像构建流程复用 SWE-bench 的三层架构（Base → Environment → Instance）
- 测试解析器复用 SWE-bench 的语言特定 parser

## 6. 任务实例设计

### 6.1 数据结构

```json
{
    "instance_id": "fastapi__fastapi-v0.100.0-to-v0.101.0",
    "repo": "tiangolo/fastapi",
    "base_release": "v0.100.0",
    "target_release": "v0.101.0",
    "base_commit": "abc123...",
    "target_commit": "def456...",
    "problem_statement": "## What's Changed\n- Add support for ...\n- Fix ...",
    "gold_patch": "diff ...(不含测试文件的代码变更)",
    "test_patch": "diff ...(仅测试文件的变更)",
    "FAIL_TO_PASS": ["test_new_feature_1", "test_new_feature_2"],
    "PASS_TO_PASS": ["test_existing_1", "test_existing_2"],
    "enhanced_problem_statement": "扩写后的 changelog（由 LLM 基于 gold_patch 生成更详细的需求描述）",
    "trajectory_info": "## Commits\n- fix: add X support\n- feat: implement Y\n## PRs\n- #123: Add X\n## Issues\n- #100: Feature request: X",
    "metadata": {
        "version_bump": "minor",
        "files_changed": 15,
        "lines_added": 450,
        "lines_deleted": 120,
        "num_commits_between": 23,
        "difficulty": "medium"
    }
}
```

### 6.2 字段说明

- `instance_id`: 唯一标识，格式为 `{owner}__{repo}-{base_release}-to-{target_release}`
- `base_commit` / `target_commit`: 两个 release 对应的 commit SHA
- `problem_statement`: 直接使用 GitHub release notes / changelog 原文
- `gold_patch`: 两个 release 之间的代码 diff，排除测试文件
- `test_patch`: 两个 release 之间仅测试文件的 diff
- `FAIL_TO_PASS`: 在 base_release 代码上运行 target_release 测试后失败的测试列表
- `PASS_TO_PASS`: 在 base_release 代码上运行 target_release 测试后仍通过的测试列表
- `version_bump`: 语义化版本变更类型（patch/minor/major）
- `enhanced_problem_statement`: 扩写后的 changelog，由 LLM 基于 gold_patch 生成更详细、更结构化的需求描述（用于实验对照）
- `trajectory_info`: 两个 release 之间的 commits、PRs、issues 的标题汇总（仅标题，不含具体内容，用于实验对照）

## 7. 实验设计

### 7.1 核��因子：2×2 实验矩阵

Release-Bench 的一个重要研究贡献是系统化地研究「需求描述质量」和「辅助规划信息」对 coding agent 表现的影响。

| | 无 Trajectory Info | 有 Trajectory Info |
|---|---|---|
| **原始 Changelog** | 基线条件：仅提供原始 release notes | 原始 changelog + commit/PR/issue 标题 |
| **扩写 Changelog** | LLM 扩写的详细需求描述 | 扩写 changelog + commit/PR/issue 标题 |

**因子 A — Changelog 质量:**
- **原始版本**: 直接使用 GitHub release notes 原文，质量参差不齐
- **扩写版本**: 使用 LLM 基于 gold_patch 生成更详细、结构化的需求描述（模拟高质量 PRD）
- 研究意义：启示人类如何编写更好的 PRD 文档来与 AI 协作

**因子 B — Trajectory 信息:**
- **不提供**: Agent 仅凭 changelog 自主规划实现路径，考验长程规划能力
- **提供**: 额外给出两个 release 之间的 commit/PR/issue 标题列表（仅标题），提供实现路径的粗粒度指引
- 研究意义：量化人类指导（分解任务）对 agent 执行效果的提升幅度

### 7.2 Agent 框架 × 基础模型 解耦评测

评测时将 agent 框架和基础 LLM 模型作为两个独立维度，形成二维评测矩阵：

```
                    基础模型 (LLM)
                    Claude   GPT-4o   Gemini   DeepSeek   Qwen   ...
Agent    ┌─────────┬────────┬────────┬��───────┬──────────┬──────┐
框架     │ Pi Agent│  ✓     │  ✓     │  ✓     │  ✓       │  ✓   │ ← baseline scaffold
         │ OpenCode│  ✓     │  ✓     │  ✓     │  ✓       │  ✓   │ ← 开源 agent
         │SWE-agent│  ✓     │  ✓     │  ✓     │  ✓       │  ✓   │ ← 开源 agent
         │OpenHands│  ✓     │  ✓     │  ✓     │  ✓       │  ✓   │ ← 开源 agent
         ├─────────┼────────┼────────┼────────┼──────────┼──────┤
         │Cl. Code │  ✓     │  -     │  -     │  -       │  -   │ ← 闭源 agent
         │ Codex   │  -     │  ✓     │  -     │  -       │  -   │ ← 闭源 agent
         │ Cursor  │  ✓     │  ✓     │  ✓     │  -       │  -   │ ← 可切换模型
         └─────────┴────────┴────────┴────────┴──────────┴──────┘
```

这一设计能同时回答三个研究问题：
- **横向对比（固定框架，换模型）**: 哪个基础模型的代码能力更强？
- **纵向对比（固定模型，换框架）**: 哪个 agent 框架的工程化能力更强？
- **交互效应**: 框架和模型之间是否存在协同/冲突？（如某些框架更适配某些模型）

Agent 框架分两类：
- **开放框架**（Pi Agent、OpenCode、SWE-agent、OpenHands）: 可接入任意 LLM，用于控制变量实验
- **闭源/绑定框架**（Claude Code、Codex）: 仅支持特定模型，作为"最佳实践"参照

### 7.3 扩展因子

在核心 2×2 矩阵基础上，可进一步探索：

| 因子 | 变量 | 研究问题 |
|------|------|----------|
| 联网能力 | 断网 vs 受控联网 | 外部知识对 release 级别任务的帮助有多大？ |
| Agent 能力 | 基础工具 vs skills+memory | 现代 agent 能力在复杂任务上的增益？ |
| 依赖环境 | 预装依赖 vs 原始依赖 | 依赖管理对 agent 的额外负担？ |
| 自检能力 | 允许跑测试 vs 不允许 | Agent 的自我纠错能力？ |

### 7.4 实验分析维度

- 各条件下的 F2P Rate / Resolve Rate 对比
- Changelog 质量 × Trajectory 信息的交互效应
- 不同难度等级下各因子的影响差异
- Agent 行为模式分析（通过 trajectory 数据）
- 效率指标（token/时间/轮数）在不同条件下的变化
- Agent 框架 × 基础模型的交互效应分析
- 开放框架 vs 闭源框架在相同模型下的表现差异

## 8. 评测框架

### 8.1 RALPH 循环（Repeated Agent Loop for Problem-solving Heuristics）

与 SWE-bench 的单轮 patch 生成不同，Release-Bench 采用 RALPH 循环评测：

```
┌──────────────────────────────────────────────────┐
│ 输入:                                             │
│   - base_release 的完整代码（无 .git 目录）        │
│   - target_release 的 changelog                   │
│   - 预装好的开发环境                               │
├──────────────────────────────────────────────────┤
│                                                    │
│  ┌────────────────────────────────────────────┐   │
│  │ Agent 执行循环:                             │   │
│  │   1. 阅读代码，理解现有架构                  │   │
│  │   2. 根据 changelog 规划实现方案             │   │
│  │   3. 编写/修改代码                          │   │
│  │   4. 运行测试自检（可选）                    │   │
│  │   5. 判断是否完成                           │   │
│  │      - 未完成 → 回到步骤 1               │   │
│  │      - 已完成 → 输出最终代码              │   │
│  └────────────────────────────────────────────┘   │
│                                                    │
│ 约束:                                              │
│   - 最大迭代轮数: 可配置（默认 50）                │
│   - 最大 token 消耗: 可配置                        │
│   - 最大时间: 可配置（默认 60 分钟）               │
├──────────────────────────────────────────────────┤
│ 评测:                                              │
│   - 运行完整测试套件                               │
│   - 计算 FAIL_TO_PASS 和 PASS_TO_PASS 指标        │
│   - 记录 trajectory（用于分析 agent 行为）         │
└──────────────────────────────────────────────────┘
```

### 8.2 Agent 可用工具

评测时 agent 可使用以下工具：
- 文件读写（读取/创建/修改代码文件）
- 终端命令（运行测试、lint、构建等）
- 代码搜索（grep、find 等）

不可使用：
- 网络访问（beta 版本）
- Git 历史查询（防止泄漏）
- 外部知识库中包含目标仓库解决方案的内容

### 8.3 Trajectory 记录

每次评测记录完整的 agent 交互轨迹：
```json
{
    "instance_id": "...",
    "model": "claude-opus-4-6",
    "trajectory": [
        {"role": "system", "content": "..."},
        {"role": "assistant", "content": "...", "tool_calls": [...]},
        {"role": "tool", "content": "..."},
        ...
    ],
    "total_tokens": 150000,
    "total_turns": 35,
    "wall_time_seconds": 1200,
    "result": {"FAIL_TO_PASS": 0.85, "PASS_TO_PASS": 0.98}
}
```

## 9. 评测指标与难度分级

### 9.1 核心指标

| 指标 | 说明 |
|------|------|
| F2P Rate | FAIL_TO_PASS 测试通过比例（衡量功能完成度） |
| P2P Rate | PASS_TO_PASS 测试保持通过比例（衡量无害性） |
| Resolve Rate | F2P=100% 且 P2P=100% 的实例比例（完全解决率） |
| Partial Rate | F2P>0% 且 P2P=100% 的实例比例（部分解决率） |
| Weighted Score | F2P Rate × P2P Rate 的加权综合分 |

### 9.2 效率指标

| 指标 | 说明 |
|------|------|
| Token Usage | 完成任务消耗的总 token 数 |
| Turn Count | Agent 迭代轮数 |
| Wall Time | 实际耗时 |
| Cost | API 调用费用（如适用） |

### 9.3 难度分级

基于多维度指标综合判定：

| 维度 | Easy | Medium | Hard |
|------|------|--------|------|
| 版本跳跃 | patch (x.y.Z) | minor (x.Y.0) | major (X.0.0) |
| 文件变更数 | 1-10 | 10-30 | 30+ |
| 代码行变更 | <300 | 300-1500 | 1500+ |
| 中间 commit 数 | <10 | 10-50 | 50+ |
| FAIL_TO_PASS 测试数 | <5 | 5-20 | 20+ |
| 涉及模块数 | 1-2 | 3-5 | 5+ |

最终难度 = 各维度评分的加权平均，具体权重通过 pilot study 标定。

## 10. 信息泄漏防护

### 10.1 Beta 版本（断网）

- Docker 容器内完全断网（`--network=none`）
- 不提供 `.git` 目录，仅提供代码快照
- 移除仓库内的 CHANGELOG.md、HISTORY.rst 等可能包含未来版本信息的文件

### 10.2 进阶版本（受控联网）

为了不限制 coding agent 的联网能力（查文档、搜 Stack Overflow 等），可采用 URL 过滤策略：
- 屏蔽目标仓库的 GitHub 页面（releases、commits、PRs、issues）
- 屏蔽包含目标仓库 release notes 的第三方页面
- 允许访问通用技术文档、语言官方文档、Stack Overflow 等
- 实现方式：容器内配置 HTTP 代理 + URL 黑名单

### 10.3 Agent Memory/Skills 处理

- 评测前清空 agent 的 session memory
- 如果 agent 有持久化 memory，需确保其中不包含目标仓库的 release 信息
- Skills 中不应包含特定仓库的解决方案

## 11. 依赖变更处理

提供两种环境配置，用于对比分析依赖变更对 agent 表现的影响：

- **环境 A（预装依赖）**: base_release 代码 + target_release 的依赖环境
  - Agent 专注于代码变更，不需要处理依赖升级
  - 更公平地评测代码编写能力

- **环境 B（原始依赖）**: base_release 代码 + base_release 的依赖环境
  - Agent 需要同时处理依赖变更和代码变更
  - 更贴近真实场景，但增加了额外复杂度

初期以环境 A 为主，通过对比实验评估依赖变更的影响。

## 12. 仓库选择

### 12.1 初始仓库

优先使用 SWE-bench 已收录的仓库，好处：
- 仓库质量已验证（活跃社区、良好测试覆盖、规范开发流程）
- 环境配置可直接复用（依赖、测试命令等）
- 便于与 SWE-bench leaderboard 横向对比，体现 Release-Bench 的有效性和难度差异

### 12.2 仓库筛选标准

- 使用语义化版本（semver）或规范的 release tag
- 有高质量的 release notes / changelog
- 测试覆盖率良好
- release 频率适中（太频繁则变更太小，太稀疏则变更太大）
- 社区活跃，代码质量高

### 12.3 可扩展性

提供通用的数据收集脚本，支持用户添加新仓库：
- 输入：仓库地址 + 环境配置
- 输出：该仓库的 task instances
- 支持持续集成，随仓库发布新 release 自动更新数据集

## 13. 实施计划

### Phase 1: 基础设施搭建
- [ ] 搭建项目结构，复用 SWE-bench 核心模块
- [ ] 实现 release 数据收集脚本（拉取 release 列表、changelog、diff）
- [ ] 实现 task instance 构建脚本（分离 code/test patch，识别 FAIL_TO_PASS）

### Phase 2: Pilot Study
- [ ] 选取 3-5 个 SWE-bench 仓库，各收集 2-3 个 release pair
- [ ] 手动验证 changelog 质量、测试覆盖率、diff 规模
- [ ] 标定难度分级的权重参数
- [ ] 确认整体方案可行性

### Phase 3: 评测框架
- [ ] 实现 RALPH 循环评测框架
- [ ] 实现 Docker 环境构建（复用 SWE-bench 镜像体系）
- [ ] 实现评测指标计算和结果聚合
- [ ] 实现 trajectory 记录

### Phase 4: 规模化数据收集
- [ ] 扩展到所有目标仓库
- [ ] 自动化筛选和质量控制
- [ ] 构建完整数据集（含难度分级）

### Phase 5: 基线实验与发布
- [ ] 在主流 coding agent 上运行基线实验
- [ ] 分析结果，验证 benchmark 的区分度
- [ ] 搭建 leaderboard
- [ ] 撰写论文 / 技术报告
