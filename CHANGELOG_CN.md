# 更新日志

本文件记录 Ultimate AI Programmer 技能的所有重要变更。

---

## [2.2] - 2026-05-15

### 鲁棒性与开发体验（10 项改进）

**新增：**

- **首次运行构建验证**（§1.2, §1.3）
  - ARCH 必须在 DESIGN.md 中声明系统级编译依赖
  - ENG 必须在 Dockerfile 中包含所有编译依赖
  - ENG 在提交 QA 前运行 `docker build --no-cache` 并用 Hello World 验证构建成功

- **统一 JUnit XML 测试格式**（§1.4）
  - 所有测试命令必须输出 JUnit XML 格式（pytest-junitxml、junit5、cargo2junit、go-junit-report 等）
  - QA 将所有 `*-test-results.xml` 合并为一张跨语言汇总表

- **失败模式库**（§2.4.1）
  - `.fix_patterns/` 目录存放 YAML 模式定义（正则匹配 → 修复动作）
  - 当 `auto_apply: true` 且 `success_rate > 0.85` 时，直接应用已知修复，跳过 LLM 调用
  - 同一错误在跨项目中修复 3 次以上后自动添加新模式

- **配置安全扫描**（§1.5）
  - SEC 将 SAST 扩展到所有配置文件（`*.yml`、`*.yaml`、`*.properties`、`.env`、`Dockerfile`）
  - 检测 `debug: true`、通配符 CORS、硬编码密钥
  - 集成 `gitleaks`/`trufflehog` 检测敏感字符串

- **性能测试环境归一化**（§1.4）
  - 性能测试前运行标准参考任务（如计算斐波那契数列）
  - 记录参考耗时作为环境算力系数
  - 报告归一化指标：`归一化时间 = 实测时间 × (参考耗时 / 标准参考耗时)`

- **执行摘要**（§1.4）
  - 每个阶段结束时输出 3-5 行自然语言摘要给用户
  - 详细日志保存到 `logs/` 目录，不与摘要混在一起

- **需求矛盾检测**（§1.1）
  - PM 在定稿 PRD 前运行规则引擎检测矛盾
  - 检测项：数据库类型 vs. 并发需求、响应时间 vs. 网络拓扑、技术栈 vs. 非功能需求
  - 发现矛盾时生成 `CONFLICT.md`，阻断流水线直到用户解决

- **多环境配置**（§1.2, §1.3）
  - ARCH 定义 `required_env_vars.yaml`（变量名、敏感级别、开发默认值）
  - ENG 生成 `docker-compose.override.yml` 三套环境配置（dev / staging / prod）
  - 所有运行时配置从环境变量读取

- **修复轮次预警**（§2.4.2）
  - 在第 N-1 轮时主动提醒用户，提供 4 个选项（继续/导出/降级/中止）
  - 最终失败时保留 `LAST_KNOWN_GOOD/` 快照
  - 生成完整的诊断报告，记录所有尝试过的修复

- **提交前自检**（§1.3）
  - ENG 在提交门禁前运行语法检查 + 模块冒烟测试
  - 自检失败在内部修复，不上报流水线

---

## [2.1] - 2026-05-15

### 可信度与长期维护（6 项改进）

**新增：**

- **可解释性与信任证明**（§12）
  - 每道门禁生成完整证据包（原始日志、覆盖率报告、安全规则命中记录、性能时序数据）
  - 随机抽取 10% 测试用例进行审计，附覆盖等价类说明
  - 门禁配置校验（检测阈值被降低或规则被禁用）

- **环境漂移检测**（§2.7）
  - 构建环境完整指纹（OS、镜像哈希、LLM 模型 ID、工具版本）
  - 每次构建前与存储的指纹比对
  - 关键漂移（如 LLM 模型变更）自动触发全量回归

- **法律与道德合规**（§1.5, §11.8）
  - 许可证扫描（通过 `license-checker` 检测 GPL/AGPL/LGPL）
  - PII 泄露检测（`console.log(password)` 等模式）
  - 反偏见测试生成（针对排序/筛选/推荐类 API）

- **项目记忆系统**（§2.6）
  - `.project_memory/` 目录：decisions.log、code_structure.json、test_baseline.json 等
  - 每次调用时加载；每次成功运行后更新
  - ARCH 检测与先前决策的冲突

- **测试污染防护**（§2.5）
  - 性能测试前创建干净沙箱快照
  - 数据库使用 tmpfs 或 `:memory:` 引擎
  - 资源清理验证步骤

- **单次任务假设文档化**（§11.11, §14）
  - 诚实记录根本性架构限制
  - 未来工作方向：对话式编程、形式化验证、多模型编排

---

## [2.0] - 2026-05-15

### 架构大升级（18 项改进）

**新增：**

- **并行流水线** — Fast Gates（静态+风格）→ Deep Gates（测试+性能+安全，并行执行）
- **人类决策点** — Interactive / Silent / Hybrid 三种模式，支持 `/status`、`/rollback`、`/budget`、`/exceptions`、`/mode` 命令
- **自适应门禁阈值** — 按项目类型调整（library / crud-app / prototype / core-domain / performance-critical / security-first）
- **动态超时** — 按错误类型分配（语法 30s / 逻辑 90s / 性能安全 300s）
- **DAST 运行时安全扫描** — 动态测试（SQL 注入、XSS payload 注入）
- **权重画像** — 5 种 E2E-RI 预设 + 自定义 `e2e_weights.json`
- **增量模式** — Full / Incremental / Update 三种执行模式
- **成本控制** — Token 预算、成本预测、80% 时自动切换轻量模式
- **增强消息协议** — 新增 correlation_id、ttl、retry、signature、trace_id 字段
- **可观测性** — OpenTelemetry 集成、结构化 JSON 日志、进度条、/metrics 端点
- **沙盒加固** — gVisor/Kata 容器、cgroup 资源限制、eBPF 网络策略
- **修复模式缓存** — 历史修复模式缓存，同类问题直接应用
- **渐进式交付** — 门禁未全通过也可生成预览版
- **UAT 验收场景** — 自动生成用户验收测试脚本
- **需求追溯** — 双向追溯矩阵（函数 → PRD 条目）
- **Git 集成** — 自动创建分支、提交、生成 PR 描述
- **SBOM 供应链安全** — 软件物料清单生成与签名
- **局限性文档** — §11 记录 5 大类根本性挑战
- **豁免机制** — `exceptions.json` 记录已接受的风险及理由

---

## [1.0] - 2026-05-15

### 初始版本

**新增：**

- 6 角色智能体团队（PM、ARCH、ENG、QA、SEC、OPS）
- 5 道门禁闭环验证（静态 → 动态 → 性能 → 安全 → 风格）
- 统一 E2E-RI 度量体系（6 个指标、加权综合指数、S/A/B/C 评级）
- 跨语言支持（Python、JS/TS、Java、Go、Rust、C/C++）
- 沙盒执行规范
- MetaGPT 风格协作工作流
- 智能体间通信协议（JSON 消息格式）
- 4 级错误处理（P0-P3）
- 4 级降级策略
- 能力矩阵与程序员胜任力模型映射
- 参考基准（HumanEval、SWE-bench、ProjDevBench、SecurityEval、PerfBench）
