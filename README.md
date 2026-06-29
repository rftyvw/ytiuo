# ScoreLink

ScoreLink 是一个面向体育数据聚合与实时比分推送的开源技术资源导航站。项目定位于为体育数据开发者、博彩数据集成商以及实时赛事应用构建者提供一套高可用、低延迟的比分数据源收录与调度方案。目标用户包括个人开发者、小型数据团队以及需要快速接入多区域比分服务的商业项目。ScoreLink 通过结构化组织多个区域化赛事数据端点，解决单一数据源故障率高、地域覆盖不足、接口格式不统一等问题，并提供轻量级代理与健康检查机制，帮助用户在不依赖复杂中间件的情况下构建健壮的数据采集管道。

## 功能概览

- **多源聚合调度**：同时管理多个异域赛事数据端点，支持按优先级和可用性自动切换源，提升采集链路容错能力。
- **实时健康探测**：内置可配置的心跳检测与超时策略，对每个数据源进行周期性可用性验证，自动标记异常节点。
- **统一响应适配**：提供可插拔的响应解析中间件，将不同数据源返回的差异化 JSON/XML 结构映射为统一的赛事实体模型。
- **轻量级管理面板**：附带一个只读状态的 Web 概览界面，展示当前各数据源状态、最近一次拉取时间及数据延迟。
- **频道订阅机制**：支持基于 WebSocket 的轻量订阅频道，客户端可按联赛、球队或赛事 ID 订阅实时比分变更。
- **配置热加载**：数据源列表、超时参数、重试策略均支持运行时更新，无需重启核心进程。
- **结构化日志与指标**：输出 JSON 格式的结构化日志，并暴露 Prometheus 兼容的 metrics 端点，便于接入监控体系。

## 应用场景

- **赛事数据备份链路**：当主用数据源出现网络波动或配额超限时，ScoreLink 可自动将请求切换至备用源，保障下游推送服务不中断，适用于面向 C 端用户的比分直播应用。
- **跨区域数据对比**：针对同一场赛事，开发者可同时拉取多个来源的比分、统计及事件数据，用于数据一致性校验或赔率波动分析，辅助风控模型判断。
- **本地开发沙箱**：团队在离线或内网环境下，可利用 ScoreLink 提供的模拟数据源模式，生成符合真实结构的模拟赛事流，用于前端联调和压力测试。
- **轻量化数据网关**：在微服务架构中，ScoreLink 可作为数据网关层，统一对外暴露标准化的赛事查询接口，屏蔽下游不同数据源的认证方式、限流策略和域名差异。

## 快速开始

以下步骤适用于 Linux/macOS 环境，若使用 Windows 建议通过 WSL2 或 Git Bash 执行。

```bash
# 1. 克隆项目仓库
git clone https://github.com/scorelink/scorelink.git
cd scorelink

# 2. 安装依赖（使用 Python 3.9+ 和 pip）
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. 配置数据源（编辑 config/sources.yaml，按示例填入端点信息）
cp config/sources.example.yaml config/sources.yaml

# 4. 运行核心调度服务（默认监听 8080 端口）
python run.py --mode scheduler --port 8080
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---|---|---|
| Python | 3.9 至 3.11 | 核心运行环境，高于 3.11 需验证异步兼容性 |
| Redis | 6.2 或更高 | 用于源状态缓存与临时数据去重，支持哨兵模式 |
| PyYAML | 6.0 | 解析 sources.yaml 配置文件 |
| aiohttp | 3.9 | 异步 HTTP 客户端，用于并发拉取数据 |
| uvicorn | 0.24 | ASGI 服务器，运行管理面板及 metrics 端点 |
| prometheus-client | 0.19 | 暴露指标数据，若关闭监控功能可省略 |
| pytest | 7.4 | 仅测试环境需要，生产部署可不安装 |
| websockets | 12.0 | 提供 WebSocket 订阅能力，若不用推送可移除 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|---|---|---|
| 用户手册 | /docs/user/source-configuration.md | 如何配置新的数据源、认证信息、重试策略与健康检查参数 |
| 用户手册 | /docs/user/response-mapping.md | 如何编写映射脚本将不同源的字段统一为本项目内部模型 |
| 运维指南 | /docs/ops/deployment-checklist.md | 生产环境部署时需要关注的防火墙、反向代理、日志轮转与监控项 |
| 运维指南 | /docs/ops/troubleshooting.md | 常见启动失败、数据拉取超时、内存上涨等问题的排查流程 |
| 开发参考 | /docs/dev/api-contract.md | 内部模块间接口定义、事件总线消息格式及扩展点说明 |
| 开发参考 | /docs/dev/testing-strategy.md | 单元测试、集成测试与模拟数据源的使用方法，以及 CI 流程 |

## 资源列表

本项目的核心数据源收录及社区资源参考列表，所有链接均按原始格式原样陈列，请根据实际网络环境配置访问策略。

赛事数据源主域（泛域名方式，建议按区域解析）：
scorebet.asia
scorego.asia
scorehub.asia
scorelive.asia
scorem.asia
scoren.asia

社区扩展与参考资源：
- 数据格式示例与解析工具集：https://github.com/scorelink/parsers
- 部署模板（Docker Compose + Kubernetes）：https://github.com/scorelink/deploy-templates
- 公开问题追踪与功能请求：https://github.com/scorelink/scorelink/issues
- 版本发布与变更日志：https://github.com/scorelink/scorelink/releases

## 项目结构

```
scorelink/
├── run.py                      # 多模式入口（scheduler / web / subscriber）
├── config/
│   ├── sources.yaml            # 数据源列表、权重、超时、认证（用户配置）
│   └── logging.json            # 日志级别与输出格式配置
├── core/
│   ├── fetcher/                # 异步拉取模块，含重试与连接池管理
│   ├── parser/                 # 响应解析器工厂，支持 JSONPath / XPath 映射
│   ├── cache/                  # Redis 缓存封装，带 TTL 与序列化
│   ├── health/                 # 健康检查调度器，维护源状态机
│   └── eventbus/               # 内部事件总线，用于模块间解耦通信
├── web/
│   ├── dashboard/              # 管理面板路由与静态资源
│   ├── metrics/                # Prometheus 指标暴露端点
│   └── ws/                     # WebSocket 订阅处理器与频道管理
├── tests/
│   ├── unit/                   # 单模块单元测试，覆盖 parser / cache / health
│   ├── integration/            # 端到端测试，含 mock 数据源与 Redis 容器
│   └── fixtures/               # 测试用样例响应数据
├── docs/                       # 完整文档，按用户手册、运维指南、开发参考分册
├── scripts/
│   ├── init_redis.sh           # 初始化 Redis 键空间与过期策略
│   └── gen_test_data.py        # 生成模拟赛事数据用于本地调试
└── requirements.txt            # 生产依赖锁定文件
```

## 贡献指南

欢迎以 PR 或 Issue 形式参与贡献。请遵循以下流程以确保代码质量和项目一致性：

1. 在 GitHub Issue 列表中认领或创建一个与变更相关的问题，并等待 maintainer 的确认标签，避免重复工作。
2. 克隆项目并创建以 `feature/` 或 `fix/` 为前缀的分支，例如 `feature/add-timeout-retry-policy`，确保分支从最新 `main` 拉出。
3. 编写或修改代码时，请同步更新对应的单元测试（位于 `tests/unit/`）和集成测试（位于 `tests/integration/`），保障覆盖率不低于 80%。
4. 所有面向用户的配置变更或新增模块，需在 `docs/` 下补充或更新相应文档，并在 PR 描述中引用文档路径。
5. 提交 PR 后，需通过 GitHub Actions 中的 lint、测试套件及构建检查。合并前至少需要一位 maintainer 进行 Code Review，并修复所有对话中的意见。

## 常见问题

**Q1：多个数据源返回的数据字段不一致，解析器应如何统一处理？**

项目内置了字段映射表（`config/field_mapping.yaml`），允许用户为每个数据源独立定义目标字段的提取表达式（支持 JSONPath 或 JMESPath）。若源结构频繁变动，可开启 `parser.strict_mode: false`，此时缺失字段将填充 `null` 而不中断整条记录。建议在测试环境先通过 `--validate` 模式验证映射结果。

**Q2：健康检查频繁误报，导致节点切换过于灵敏，如何调整敏感度？**

健康检查采用滑动窗口计数策略。您可以在 `config/sources.yaml` 中为每个源单独配置 `health_check.failure_threshold`（连续失败次数阈值）和 `health_check.success_threshold`（恢复所需成功次数）。此外，`health_check.timeout` 与 `health_check.interval` 也应结合数据源实际响应时间 P99 进行调整。建议先设置 `failure_threshold=5`，避免瞬时网络抖动引发切换。

**Q3：能否只运行 WebSocket 订阅服务而不启动调度器？**

可以。ScoreLink 支持独立模式运行。您可在 `run.py` 中指定 `--mode subscriber`，此时调度器不会启动，但订阅服务将依赖 Redis 中已有的缓存数据。若缓存为空，可配合 `--mode once` 执行一次性的数据预热拉取。此种部署方式适用于将推送服务与采集服务物理分离的场景。

## 许可证

MIT License。允许自由使用、修改、分发，仅需保留原始版权声明。详细信息请参阅项目根目录下的 LICENSE 文件。

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
