# Ultimate AI Programmer 🤖

> 一个覆盖完整软件工程生命周期的 AI 程序员多智能体系统 Skill（v2.2）

## 简介

Ultimate AI Programmer 是一个基于 **MetaGPT 多智能体协作范式** 的系统级 Skill，将 6 个专业角色封装为闭环协作团队，支持**全新项目生成**和**现有项目增量改进**两种模式。

## 版本更新记录

| 版本 | 主题 | 改进数 |
|------|------|--------|
| v2.2 | 鲁棒性与开发体验 | 10 项 |
| v2.1 | 可信度与长期维护 | 6 项 |
| v2.0 | 架构升级 | 18 项 |
| v1.0 | 初始版本 | 基线 |

详细更新内容请查看 [CHANGELOG_CN.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/CHANGELOG_CN.md)（中文）或 [CHANGELOG_EN.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/CHANGELOG_EN.md)（English）。

## v2.2 新增能力

- **首次运行构建验证** — ARCH 声明系统依赖 + ENG 自动注入 Dockerfile + Hello World 验证
- **统一 JUnit XML 测试格式** — 所有语言测试输出统一格式，QA 合并为跨语言汇总表
- **失败模式库** — `.fix_patterns/` YAML 模式匹配，常见错误秒级修复（跳过 LLM）
- **配置安全扫描** — 扩展 SAST 到配置文件，集成 gitleaks/trufflehog 检测敏感字符串
- **性能测试环境归一化** — 参考任务折算系数，消除不同硬件的性能偏差
- **执行摘要** — 每阶段 3-5 行自然语言摘要，详细日志分离到 `logs/`
- **需求矛盾检测** — PM 规则引擎自动检测矛盾需求，生成 CONFLICT.md 阻断流水线
- **多环境配置** — `required_env_vars.yaml` + dev/staging/prod 三套 docker-compose.override
- **修复轮次预警** — N-1 轮时主动干预，提供 4 个选项 + LAST_KNOWN_GOOD 快照保留
- **提交前自检** — ENG 语法检查 + 模块冒烟测试，内部修复不上报

相比 v1.0，v2.0 整合了 18 项重大改进：

- **并行流水线** — Fast Gates 和 Deep Gates 分层执行，ENG 和 QA 可并行工作
- **人类决策点** — Interactive / Silent / Hybrid 三种交互模式，支持 `/status`、`/rollback` 等命令
- **柔性门禁** — 按项目类型（library / crud-app / prototype 等）自适应调整阈值，支持豁免机制
- **动态超时** — 按错误类型分配不同超时（语法 30s / 逻辑 90s / 性能安全 300s）
- **DAST 安全扫描** — 新增运行时动态安全测试（SQL 注入、XSS payload 发送）
- **权重适配** — 5 种项目画像（balanced / performance-critical / security-first 等）预设不同 E2E-RI 权重
- **增量模式** — 支持对现有代码库进行功能追加、重构和安全修复
- **成本控制** — Token 预算管理、成本预测、轻量模式自动切换
- **增强消息协议** — 新增 correlation_id、ttl、retry、signature 等字段
- **可观测性** — OpenTelemetry 集成、结构化日志、进度条、/metrics 端点
- **沙盒加固** — gVisor/Kata 容器、cgroup 资源限制、eBPF 网络策略
- **修复模式库** — 历史修复模式缓存，同类问题直接应用已知补丁
- **渐进式交付** — 门禁未全通过也可生成预览版供手动测试
- **UAT 验收** — 自动生成用户验收测试脚本
- **需求追溯** — 双向需求追溯矩阵，每个函数关联 PRD 条目
- **Git 集成** — 自动创建分支、提交、生成 PR 描述
- **SBOM 供应链安全** — 软件物料清单生成与签名
- **局限性文档** — 诚实记录 5 大类根本性挑战及缓解策略

## 核心特性

- **6 角色协作团队** — 产品经理、架构师、工程师、QA 工程师、安全工程师、DevOps 工程师
- **五道闸门（分层）** — Fast Gates（静态+风格）→ Deep Gates（测试+性能+安全，可并行）
- **沙盒化执行** — 加固容器（gVisor/Kata）+ cgroup 限制 + eBPF 网络隔离
- **统一度量体系** — E2E-RI 指数，5 种权重画像 + 自定义权重
- **跨语言支持** — Python、JS/TS、Java、Go、Rust、C/C++

## 工作流程

```
用户需求 → PM → ARCH → [决策点] → ENG ∥ QA → Fast Gates → Deep Gates(并行) → OPS → 交付
                                      ↑                                              ↓
                                   用户确认                                    成本报告 + E2E-RI
```

## 快速开始

### 方式一：导入为 AI 编码工具的 Skill

适用于 **Trae、Cursor、Claude Code、Windsurf** 等平台：

1. 下载 [SKILL.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/SKILL.md) 文件
2. 在对应平台的 **设置 → 技能/Skills → 导入** 中上传
3. 在对话中触发使用

### 方式二：作为系统提示词直接使用

适用于任何支持自定义 System Prompt 的 AI 平台：

1. 将 [SKILL.md](https://github.com/1-20182/Ultimate-AI-Programmer/blob/main/SKILL.md) 的正文内容（YAML frontmatter 之后）粘贴为 System Prompt
2. 直接发送需求即可

### 示例

```
# 全新生成
创建一个用户管理 REST API，Python + FastAPI + PostgreSQL，项目画像：security-first

# 增量模式
给 ./my-app 这个 Flask 项目添加密码重置功能，使用增量模式

# 安全修复
扫描这个 Java 项目的安全漏洞并修复所有 High 级问题，预算：100k tokens
```

## 兼容平台

| 平台 | 使用方式 |
|------|----------|
| Trae | 设置 → 规则和技能 → 技能 → 导入 SKILL.md |
| Cursor | 放入 `.cursor/skills/` 目录 |
| Claude Code | 放入 `.claude/skills/` 目录 |
| Windsurf | 放入 `.windsurfrules/` 目录 |
| ChatGPT / Claude / DeepSeek | 作为 System Prompt 粘贴使用 |
| 自建 Agent 系统 | 作为多智能体编排的提示词模板 |

## 文件结构

```
ultimate-ai-programmer/
├── SKILL.md              # 技能文件（核心，v2.2）
├── CHANGELOG_CN.md       # 更新日志（中文）
├── CHANGELOG_EN.md       # 更新日志（English）
├── README.md             # 中文说明
├── README_EN.md          # 英文说明
└── examples/
    └── input.md          # 使用示例
```

## 许可

GNU General Public License v3.0 (GPL-3.0)
