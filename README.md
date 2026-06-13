# 湖南高职单招教育资讯自动化工作流

本项目用于追踪湖南省高职单招相关教育资讯，优先关注湖南省教育厅、湖南省教育考试院、湖南省招生考试信息港等权威渠道，以及最近 5 年参加过高职单招学校的官网、招生栏目和微信公众号更新。

项目当前处于早期规划与脚手架阶段，重点是先建立可追踪、可验证、可持续迭代的信息源导入与自动化工作流基础。

## 项目目标

系统最终需要自动完成：

- 采集权威官方渠道、学校官网、招生栏目和微信公众号更新。
- 对通知、网页、PDF、附件和图片内容进行解析、去重、分类和摘要。
- 对专业、报名、录取、招生计划、考试安排、成绩查询、资格审核、志愿填报等单招关键内容进行特别提醒。
- 生成每日教育资讯文章，并保留完整来源链接。
- 生成文章配图、提醒卡片、时间线图和学校更新卡片。
- 生成 1 分钟简讯、3 分钟中讯、5 分钟长讯视频文案。
- 使用本地开源 TTS 与 `ffmpeg` 完成配音和视频渲染。

稳定性和可追溯性优先于成本控制；任何必要数据获取失败都不能静默编造或猜测。

## 当前状态

- 当前开发周期：第 1 周期 - 计划落盘与外部源库导入设计。
- 当前运行环境：本地 Windows 验证。
- 目标部署环境：宝塔面板 Linux 服务器。
- Python 版本：见 `.python-version`，当前为 Python 3.13。
- 依赖管理：必须使用 `uv`。
- 数据基础设施：云端 PostgreSQL、Redis、PGMQ 已规划用于后续存储、缓存、锁、队列和重试。
- 当前阻塞：外部已有抓取整理项目路径尚未填写，源注册表和学校库暂不能实际导入。

## 仓库结构

```text
.
├── AGENTS.md                  # 项目 AI 协作约束与长期记忆
├── README.md                  # 项目入口文档
├── pyproject.toml             # Python 项目元数据
├── .python-version            # 本地 Python 版本约束
├── config/
│   └── project_sources.toml   # 外部源库导入配置
└── docs/
    └── DEVELOPMENT_PLAN.md    # 开发计划、状态、风险与验收标准
```

## 快速开始

### 1. 安装 uv

请先安装 `uv`，后续所有 Python 依赖、脚本和测试命令都应通过 `uv` 执行。

```powershell
uv --version
```

### 2. 同步项目环境

```powershell
uv sync
```

如果本地 `uv` 缓存目录创建失败，可先设置可写缓存目录后重试：

```powershell
$env:UV_CACHE_DIR = "$PWD\.uv-cache"
uv sync
```

### 3. 配置外部源库路径

编辑 `config/project_sources.toml`：

```toml
[external_source_project]
external_source_project_path = "D:/path/to/external/source/project"
external_source_docs_glob = "docs/**/*.md"
source_import_mode = "docs_first"
required_for_bootstrap = true
```

外部源库用于导入权威官方源、学校官网、微信公众号和最近 5 年高职单招学校清单。当前阶段要求优先从已有文档导入，不重复抓取。

## 开发约束

- 项目文本文件默认使用 UTF-8，读取中文资料前需要确认编码正确。
- Python 项目必须使用 `uv`，不要使用裸 `pip`、临时 virtualenv 或直接 `python` 执行项目任务。
- 数据库、Redis、PGMQ 等连接信息只能通过 `.env` 或部署环境变量提供，不写入仓库。
- 网络数据获取按“已有插件或技能、`curl`、`uv run` Python 脚本”的顺序降级尝试。
- 必要数据获取失败时必须中断或显式标记待补全，不能编造缺失来源。
- 每次实现、修复或文档状态变化后，需要同步维护 `docs/DEVELOPMENT_PLAN.md`。
- 完成有意义的变更后需要创建中文 git commit。

## 外部源库导入规则

`config/project_sources.toml` 是外部源库导入入口。当前配置要求：

- `external_source_project_path`：已有抓取整理项目的本地路径，默认留空。
- `external_source_docs_glob`：相对外部项目路径的文档匹配规则。
- `source_import_mode = "docs_first"`：优先从外部项目文档导入。
- `required_for_bootstrap = true`：源注册表和学校库是后续采集器开发的必要依赖。

导入数据需要保留来源文档路径、解析时间、可信度和待人工确认状态。字段缺失时标记为待确认，不允许静默补猜。

## 后续计划

下一阶段将围绕外部源库导入脚本与数据模型设计展开：

- 读取 `config/project_sources.toml`。
- 检查外部项目路径和中文文档编码。
- 扫描并解析外部项目文档。
- 整理权威官方源、学校官网、微信公众号和近 5 年单招学校库。
- 设计 PostgreSQL 表结构草案。
- 输出导入报告并标记缺失字段、重复来源和待人工确认项。

详细排期见 `docs/DEVELOPMENT_PLAN.md`。
