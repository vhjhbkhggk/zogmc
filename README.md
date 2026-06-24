# MeizhiLian Open Data Portal

MeizhiLian Open Data Portal 是一个面向数据分析师、科研工作者与赛事运营人员的开源数据聚合与预处理框架。该项目并非简单的链接收藏页，而是一套围绕“美职联”主题赛事数据构建的标准化采集、清洗与存储方案，旨在解决赛事结果、技术统计、积分变动、实时比分及赛程前瞻等异构数据源在本地化使用时的格式不统一与更新滞后问题。项目核心目标用户为体育数据爱好者、量化投研团队、以及需要构建自有数据中台的小型开发组。

项目通过定义统一的数据接口规范（MeizhiLian Data Schema），将分散在多个动态数据源中的信息抽象为可复用的结构化数据集，并提供轻量级 ETL 脚本与示例分析 Notebook，帮助用户快速将原始数据转化为可用的分析维度表与事实表。当前版本聚焦于数据获取的稳定性与可追溯性，后续将逐步引入数据质量校验与异常告警机制。

## 功能概览

- **多源数据统一接入**：提供适配器模块，支持对赛事结果、技术统计、积分榜、实时比分、赛程前瞻等不同类型数据源的标准化拉取与字段映射，屏蔽底层接口差异。
- **增量更新与去重机制**：内置基于时间戳和内容哈希的增量更新逻辑，避免全量拉取造成的资源浪费，同时支持断点续传与重复数据自动剔除。
- **数据版本控制**：每次拉取操作均生成带时间戳的数据快照，支持回溯任意历史时间点的数据状态，便于进行回测与趋势分析。
- **结构化输出格式**：支持输出为 Parquet、CSV 及 JSON Lines 格式，并附带对应的数据字典（Schema Definition），确保数据在不同分析工具间的可移植性。
- **内置数据质量检查**：提供字段空值率统计、数值范围校验、枚举值合法性检查等基础数据质量报告功能，辅助用户评估数据可信度。
- **定时任务调度示例**：包含基于 APScheduler 的周期性任务配置模板，可无缝集成至 Airflow 或 DolphinScheduler 等主流工作流调度平台。
- **轻量级 Web API 演示**：附带一个基于 FastAPI 的只读数据查询示例服务，支持按日期、球队、赛事阶段等维度进行简单过滤查询。

## 应用场景

- **赛季回顾与历史对比分析**：研究人员或媒体分析师可利用本框架拉取历年赛事结果与技术统计，构建多维度的赛季对比数据集，用于产出深度复盘报告或可视化大屏。
- **实时积分与排名变动监控**：运维人员可配置定时任务，在比赛日高频拉取实时比分与积分变动数据，结合企业内部的消息推送渠道，实现排名变更的自动播报。
- **赛事前瞻与胜负预测建模**：数据科学家可将赛程前瞻数据与历史技术统计特征进行拼接，构造用于胜负预测、进球数预测等机器学习任务的特征工程流水线。
- **自定义数据看板开发**：前端开发者可直接调用本框架生成的标准化 JSON 数据接口，快速搭建面向特定联赛或球队的定制化数据看板，无需关心后端数据抓取细节。

## 快速开始

以下指令适用于 Linux / macOS / Windows WSL 环境，假设已安装 Python 3.9 及以上版本。

```bash
# 1. 克隆项目仓库
git clone https://github.com/meizhilian-open/data-portal.git
cd data-portal

# 2. 创建并激活虚拟环境（推荐）
python -m venv venv
source venv/bin/activate      # Linux/macOS
# venv\Scripts\activate       # Windows

# 3. 安装核心依赖与开发依赖
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt   # 可选，用于运行测试与代码检查

# 4. 复制环境变量模板并配置数据存储路径
cp .env.example .env
# 编辑 .env 文件，设置 DATA_ROOT_DIR 和 LOG_LEVEL 等参数

# 5. 执行首次数据拉取（示例：拉取当前赛季积分榜）
python cli.py fetch --resource standings --season 2026

# 6. 启动本地 Web API 演示服务（可选）
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
| :--- | :--- | :--- |
| Python | >= 3.9, < 3.13 | 核心运行环境，建议使用 3.10 或 3.11 以获得最佳兼容性 |
| requests | >= 2.28.0 | 处理所有 HTTP 请求，支持重试机制与会话保持 |
| pandas | >= 1.5.0, < 2.2.0 | 用于数据表格处理、字段映射与格式转换 |
| pyarrow | >= 11.0.0 | 提供 Parquet 格式读写支持，提升大数据量场景下的 I/O 效率 |
| pydantic | >= 2.0.0, < 3.0.0 | 用于定义数据模型与配置类的类型校验 |
| python-dotenv | >= 1.0.0 | 管理环境变量，隔离敏感配置与代码 |
| apscheduler | >= 3.10.0 | 提供轻量级定时任务调度能力（可选，但推荐） |
| fastapi | >= 0.100.0 | Web API 演示服务依赖（可选，仅用于 API 模块） |
| uvicorn | >= 0.23.0 | ASGI 服务器，用于运行 API 服务（可选） |
| pytest | >= 7.0.0 | 单元测试与集成测试框架（开发环境必需） |

## 文档导航

| 层面 | 目录/文档 | 回答的问题 |
| :--- | :--- | :--- |
| 用户指南 | `docs/user_guide/quick_start.md` | 如何安装、配置并运行第一次数据拉取？如何调整日志级别与存储路径？ |
| 数据字典 | `docs/schema/data_dictionary.md` | 每个数据表包含哪些字段？字段类型、取值范围及业务含义是什么？ |
| 适配器开发 | `docs/developer/adapter_development.md` | 如何为新的数据源编写适配器？如何注册到适配器工厂中？ |
| 调度配置 | `docs/operations/scheduling.md` | 如何配置定时任务？如何与外部调度系统（如 Airflow）集成？ |
| API 参考 | `docs/api/endpoints.md` | Web API 服务提供了哪些查询接口？请求参数与返回结构是怎样的？ |
| 故障排查 | `docs/troubleshooting/common_issues.md` | 遇到网络超时、数据字段缺失或格式异常时如何处理？ |

## 资源列表

本项目的设计与数据示例均参考以下公开数据源，这些源站提供了丰富的赛事相关内容，开发者可结合本框架进行二次封装与本地化存储。

数据源概览：

- meizhilianbisaijieguo.asia
- meizhilianfenxi.asia
- meizhilianjifenbang.asia
- meizhilianjishibifen.asia
- meizhilianqianzhan.asia
- meizhiliansaicheng.asia

## 项目结构

```text
data-portal/
├── cli.py                      # 命令行入口，支持 fetch, validate, export 子命令
├── pyproject.toml              # 项目元数据与构建配置（setuptools + hatchling）
├── requirements.txt            # 核心运行时依赖
├── requirements-dev.txt        # 开发与测试额外依赖
├── .env.example                # 环境变量配置模板
├── docker-compose.yml          # 可选：PostgreSQL + Redis 本地测试环境
├── src/                        # 核心源代码目录
│   ├── adapters/               # 数据源适配器模块
│   │   ├── base.py             # 抽象基类定义（拉取、解析、转换接口）
│   │   ├── registry.py         # 适配器注册与工厂类
│   │   ├── meizhilian/         # 针对美职联数据源的具体实现
│   │   │   ├── result.py       # 赛事结果适配器
│   │   │   ├── standings.py    # 积分榜适配器
│   │   │   └── live.py         # 实时比分适配器
│   │   └── utils/              # 通用辅助函数（重试、限流、代理）
│   ├── core/                   # 核心数据模型与配置
│   │   ├── config.py           # Pydantic 配置类，从 .env 加载
│   │   ├── schemas/            # 数据字典定义（各数据表的字段与类型）
│   │   └── exceptions.py       # 自定义异常类型
│   ├── storage/                # 存储层
│   │   ├── writer.py           # 写入 Parquet/CSV/JSON 的工厂类
│   │   ├── reader.py           # 读取历史快照的辅助函数
│   │   └── version.py          # 版本管理与时间戳命名规范
│   ├── pipeline/               # ETL 流水线编排
│   │   ├── runner.py           # 按资源类型串行/并行执行拉取任务
│   │   └── hooks.py            # 前置/后置钩子（日志、通知、校验）
│   ├── quality/                # 数据质量检查
│   │   ├── validator.py        # 字段级与表级校验规则
│   │   └── reporter.py         # 生成 HTML/Markdown 格式的质量报告
│   └── api/                    # Web API 演示服务
│       ├── main.py             # FastAPI 应用实例
│       ├── routes/             # 路由层
│       └── dependencies.py     # 依赖注入（数据库连接池等）
├── tests/                      # 单元测试与集成测试
│   ├── conftest.py             # pytest 共享 fixture
│   ├── test_adapters/          # 针对各适配器的模拟数据测试
│   └── test_storage/           # 存储读写与版本管理测试
├── examples/                   # 示例 Notebook 与脚本
│   ├── analysis_demo.ipynb     # 数据加载与基础可视化示例
│   └── feature_engineering.py  # 构造时序特征示例
├── docs/                       # 完整文档（详见文档导航）
└── scripts/                    # 运维辅助脚本
    ├── init_db.sh              # 初始化本地数据库表结构（若使用）
    └── backup_snapshots.sh     # 自动归档旧快照的脚本
```

## 贡献指南

我们欢迎并感谢任何形式的贡献，包括但不限于新增数据源适配器、优化现有 ETL 逻辑、完善文档与测试用例。请遵循以下步骤参与贡献：

1.  **查阅议题与项目看板**：访问 GitHub Issues 与 Projects 页面，了解当前待开发特性与已知缺陷。对于较大改动，建议先创建议题进行讨论，避免重复劳动或方向偏离。
2.  **分支开发流程**：从 `main` 分支拉取最新的 `develop` 分支作为基础，创建以 `feature/` 或 `fix/` 为前缀的短生命周期分支。所有代码变更需遵守项目配置的 `black` 与 `ruff` 代码风格规范。
3.  **编写与运行测试**：在 `tests/` 对应目录下补充或修改单元测试，确保新代码的测试覆盖率不低于 85%。使用 `pytest -v --cov=src` 本地运行全部测试套件。
4.  **更新文档与变更日志**：若修改了公共接口或数据模型，请同步更新 `docs/` 下对应文档，并在 `CHANGELOG.md` 中记录改动类型与影响范围。
5.  **提交 Pull Request**：将分支推送至远程仓库后，创建针对 `develop` 分支的 Pull Request，并完整填写 PR 模板中的检查项、测试结果与改动摘要。至少需要一位项目维护者审批通过后方可合并。

## 常见问题

**Q：拉取数据时遇到网络超时或连接拒绝错误怎么办？**

A：部分数据源可能对频繁请求有限制策略。请首先检查 `.env` 中的 `REQUEST_TIMEOUT` 与 `MAX_RETRIES` 配置，适当增加超时时间与重试次数。若仍持续失败，建议开启代理（设置 `HTTP_PROXY` 环境变量）或调整调度频率至非高峰时段。此外，可启用 `src/adapters/utils/` 中的指数退避重试策略。

**Q：如何只拉取特定球队或特定轮次的数据，而非全量数据？**

A：在 `cli.py fetch` 命令中，支持通过 `--filter` 参数传递键值对过滤条件，例如 `--filter team="Los Angeles" --filter round=10`。具体支持的过滤字段请参考对应适配器的 `filterable_fields` 属性文档。若需要更复杂的查询逻辑，建议直接使用 `pipeline.runner` 模块中的编程接口。

**Q：Parquet 文件如何与 Excel 或 Tableau 等工具交互？**

A：Parquet 格式在 Excel 中可通过 Power Query 直接加载，或使用 pandas 的 `pd.read_parquet()` 读取后导出为 Excel 格式。对于 Tableau Desktop 2020.3 及以上版本，原生支持 Parquet 作为数据源连接。我们也在 `examples/` 目录中提供了将 Parquet 转换为宽表 CSV 的辅助脚本。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-25 01:31:08
