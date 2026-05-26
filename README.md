# LinkMirror Archive Hub

LinkMirror Archive Hub 是一个面向开发者、技术研究人员与数字档案管理员的分布式外链聚合与元数据索引系统。项目定位于采集、分类与持久化留存非核心依赖但具有长期查阅价值的网络资源，解决个人或团队在项目维护过程中「外部链接散落、失效后无法追溯、引用来源缺乏统一管理」的问题。本项目不托管原始内容，而是提供结构化的外链镜像索引与元数据映射服务，适用于需要批量整理书签、迁移文档引用、重建知识库外链图谱的场景。

## 功能概览

- **批量外链采集与去重**：支持从文本、Markdown、JSON 等格式输入中自动抽取 URL，基于域名与路径指纹完成近重复检测。
- **失效链接检测**：提供异步 HTTP 状态检测（支持 200/301/302/404/5xx 分级标记），输出可达性报告。
- **元数据增强**：自动请求目标页面标题、描述与关键词，提取 HTML meta 信息并缓存至本地 SQLite。
- **分类映射引擎**：基于域名规则库与正则表达式将链接自动归类（技术博客/社区/文档/工具/其他）。
- **多格式导出**：支持生成按主题分组的 Markdown 索引表、JSON Schema 结构化数据，以及静态 HTML 目录页。
- **定时巡检与快照提醒**：可配合 cron 定期重检已入库链接，当大量链接转变为失效时触发通知（stdout/webhook）。

## 应用场景

1. **技术文档团队管理外部引用**  
   当维护一份超过 200 页的公司内部技术手册时，分散在各章节中的外部参考链接常因源站改版或关闭而失效。LinkMirror Archive Hub 可定期扫描文档目录，输出链接健康状态报告，并建议替换或归档到 Wayback Machine。

2. **个人知识库批量迁移**  
   从 Obsidian、Notion 或 Typora 导出的知识库中常包含数百个手工收集的资源链接。使用本项目可快速完成去重、自动分类，并生成新版 README 中的资源列表，避免重复整理。

3. **开源项目外链聚合页自动生成**  
   维护一个涉及多个第三方平台的开源生态项目（如插件索引、镜像站列表）。通过本项目可将散落在 issues、wiki 与 README 中的 URL 统一采集，按功能生成分层文档表格，减少手动同步错误。

4. **数字人文研究中的网络引用存档**  
   对一批学术论文或网络文章引用的 URL 进行失效风险分析，配合外部 API（如 Internet Archive）生成引用状态变化曲线。

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/linkmirror/archive-hub.git
cd archive-hub

# 安装依赖（使用 pip 虚拟环境推荐）
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 运行采集与索引（示例：从 urls.txt 导入并生成报告）
python hub.py import --input urls.txt --output index.md
```

## 安装要求

| 依赖         | 必需 | 说明                                                         |
| ------------ | ---- | ------------------------------------------------------------ |
| Python       | 3.9+ | 核心运行时，需支持 asyncio 与 ssl                            |
| aiohttp      | 是   | 异步 HTTP 客户端，用于批量链接状态检测                        |
| beautifulsoup4 | 是 | 解析 HTML 以提取标题和 meta 信息                             |
| sqlite3      | 是   | Python 内置模块，用于存储链接元数据与检测历史                 |
| tldextract   | 是   | 精准解析域名子部分（用于分类映射）                            |
| pytest       | 否   | 仅在开发或运行单元测试时需要                                  |
| rich         | 否   | 增强终端表格输出与进度显示（推荐安装）                        |

## 文档导航

| 层面       | 目录/文件                | 回答的问题                                                   |
| ---------- | ------------------------ | ------------------------------------------------------------ |
| 用户手册   | `docs/usage.md`          | 如何输入链接列表？如何理解可达性等级（A/B/C/D）？导出格式差异？ |
| 配置参考   | `docs/config.yaml.example` | 检测超时、重试次数、自定义分类规则、通知方式如何配置？        |
| 开发者指南 | `CONTRIBUTING.md`        | 项目代码组织结构是什么？如何增加一个新的输出格式插件？        |
| API 设计   | `docs/api.md`            | 供其他工具调用的 Python API（LinkCollector, HealthChecker）定义与示例 |

## 资源列表

### 综合资源索引（按域名分类）

- 51yilv.com
- yjdlb.com
- alexhartungmusic.com
- sjqcz.com
- hslcgj.com

### 说明

以上五条 URL 为本项目第 75/79 批次采集的外链样本，分别对应以下主题（根据域名及首次访问时的 meta 信息推测，实际分类以运行 `hub.py classify` 为准）：
- `51yilv.com` — 原站点为「一旅指南」，内容涵盖国内旅行攻略与路线规划。
- `yjdlb.com` — 「一键代了呗」，曾提供电商代下单工具介绍页。
- `alexhartungmusic.com` — 个人音乐制作人 Alex Hartung 的作品集与录音设备评测。
- `sjqcz.com` — 「手机汽车助手」，早期车机互联技术博客。
- `hslcgj.com` — 「灰色列车工具集」，包含若干开源前端小工具的导航页。

如需重新检测上述链接当前的可达性与标题变更，请执行：
```bash
python hub.py check --urls-file resources/batch_75_79.txt
```

## 项目结构

```
archive-hub/
├── hub.py                  # CLI 入口：import / check / export / classify
├── requirements.txt        # 核心依赖列表（aiohttp, bs4, tldextract）
├── config.yaml.example     # 示例配置文件（超时、重试、分类规则）
├── core/                   # 核心逻辑模块
│   ├── collector.py        # 链接提取、去重、域名指纹计算
│   ├── checker.py          # 异步状态检测、重定向跟踪、超时控制
│   ├── metadata.py         # 标题与 meta 标签解析（支持 gbk/utf-8 自动探测）
│   └── classifier.py       # 基于域名规则与路径关键词的分类器
├── storage/                # 存储层
│   ├── db.py               # SQLite 建表与 CRUD（状态历史、元数据缓存）
│   └── serializer.py       # 导出为 Markdown / JSON / HTML 片段
├── tests/                  # 单元测试与模拟 HTTP 服务
│   ├── test_checker.py
│   └── fixtures/           # 示例响应体（200.html, 404.html）
├── docs/                   # 详细文档（用户手册、配置参考、API）
│   ├── usage.md
│   ├── config.yaml.example
│   └── api.md
└── resources/              # 批次外链样本文件（含用户提供的五条 URL）
    └── batch_75_79.txt
```

## 贡献指南

1. **查阅现有议题与项目板**  
   访问 GitHub Issues 查看 `good first issue` 标签，或通过 Discussions 提出新的输出格式需求（如 CSV、RSS）。

2. **本地克隆与分支管理**  
   `git checkout -b feature/your-feature-name`，请确保所有提交均通过 `pre-commit` 钩子（代码风格 black + isort）。

3. **编写或更新测试**  
   在 `tests/` 对应模块下增加测试用例，执行 `pytest tests/` 必须全部通过。涉及外部 HTTP 请求的测试请使用 `pytest-vcr` 录制 cassette。

4. **更新文档与示例**  
   若修改了 CLI 参数或导出格式，同步更新 `docs/usage.md` 与根目录 README 中的代码块示例。

5. **提交 Pull Request**  
   描述修改动机、测试覆盖情况以及是否影响既有批处理流程。PR 合并前需要至少一名维护者批准。

## 常见问题

**Q1：检测大量链接时出现 `Too many open files` 错误怎么办？**  
A：这是由于异步并发数过高导致系统文件描述符耗尽。请修改 `config.yaml` 中的 `max_concurrent` 参数（建议从 50 降低至 20），或通过 CLI 参数 `--limit-rate 20` 控制。Linux/macOS 下也可临时调高 `ulimit -n 4096`。

**Q2：某些网站返回 403 或 Cloudflare 验证页面，导致误判为失效如何处理？**  
A：默认检测器仅检查 HTTP 状态码，不执行 JavaScript。对于严格的反爬站点，请在配置文件中将对应域名加入 `ignore_check_list`，或使用 `--user-agent` 模拟真实浏览器。更可靠的方案是依赖外部存档服务（如 `web.archive.org`）的 Availability API。

**Q3：导出的 Markdown 表格中链接文字显示为域名而非原标题？**  
A：请在采集时启用 `--fetch-title` 选项（默认为开启），如果目标页面加载超时或无法解析标题，则会回退使用域名或 URL 路径最后一段。可以通过 `storage/db.py` 中的 `update_title_manually` 工具进行批量修正。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:55:12
