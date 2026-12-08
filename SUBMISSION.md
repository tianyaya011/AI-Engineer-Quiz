# Keepstack 项目说明书

## 1. 项目背景

Keepstack 是一个开源数字素材管理系统，用于集中存储、整理和检索图片等数字素材。本仓库基于 Keepstack 改造，面向内容运营人员在日常工作中批量查找素材、整理结果清单的需求。

典型操作是在指定集合中搜索 `harbor`，只保留同时带有 `approved` 和 `campaign` 的素材，排除带有 `internal` 的素材，再按创建时间浏览结果并下载 CSV 清单。

系统由 FastAPI 同时提供 API 和静态页面。浏览器向 API 请求查询结果，后端用 SQLite 保存素材信息、标签和集合关系，并通过 FTS5 执行关键词检索。素材文件存放在本地文件存储中。

## 2. 技术栈

版本列为当前本地环境的实测版本。依赖最低要求以 [pyproject.toml](pyproject.toml) 为准。浏览器能力和 Python 标准库随运行环境提供。

| 层级 | 技术 | 版本 |
| --- | --- | --- |
| 后端语言 | Python | 本地 3.12.16，项目要求 ≥ 3.10 |
| 后端框架 | FastAPI | 0.165.2，项目要求 ≥ 0.115 |
| 应用服务器 | Uvicorn | 0.56.0，项目要求 ≥ 0.30 |
| 数据访问 | Python 标准库 `sqlite3`、参数化 SQL | 随 Python 提供 |
| 数据库 | SQLite | 3.54.1 |
| 全文检索 | SQLite FTS5 | 随 SQLite 提供 |
| 前端页面 | HTML、CSS、原生 JavaScript、Fetch API | 由浏览器提供，页面无需构建 |
| 文件上传 | python-multipart | 0.0.34，项目要求 ≥ 0.0.9 |
| 图像处理 | Pillow | 13.0.0，项目要求 ≥ 10.0 |
| CSV 导出 | Python 标准库 `csv` | 随 Python 提供 |
| 虚拟环境与依赖管理 | uv | 0.13.13 |
| 自动化测试 | pytest | 9.2.0，项目要求 ≥ 8.0 |

## 3. 项目目录结构

```text
keepstack-assignment/
├── keepstack/                 # Python 后端
│   ├── __main__.py            # 命令行入口，启动服务或生成示例数据
│   ├── app.py                 # FastAPI 路由、鉴权和 CSV 下载
│   ├── auth.py                # 密码校验、登录令牌和角色检查
│   ├── config.py              # 环境配置
│   ├── db.py                  # SQLite 连接、表结构和 FTS5 索引
│   ├── search.py              # 搜索条件、排序、分页和导出查询
│   ├── ingest.py              # 上传处理、素材入库与全文索引更新
│   ├── storage.py             # 素材文件存储
│   └── seed.py                # 示例数据生成
├── web/
│   ├── index.html             # 页面结构和筛选控件
│   ├── app.js                 # 页面交互、接口调用和下载
│   └── styles.css             # 页面样式
├── tests/
│   └── test_core.py           # 核心功能测试及临时测试数据
├── docs/                      # 项目文档、架构决策和截图
├── .github/workflows/         # 持续集成配置
├── pyproject.toml             # 项目元信息及依赖配置
├── ARCHITECTURE.md            # 系统架构
├── README.md                  # 作业要求
├── README.upstream.md         # 上游项目说明
├── SUBMISSION.md              # 本交付说明
└── PROJEC_SUBMISSION.md       # 项目说明原稿
```

本地运行会使用 `.venv/` 和数据目录。虚拟环境、数据库、上传文件及凭据应留在本机。

## 4. 本次任务要求实现的功能

| 任务 | 验收要求 |
| --- | --- |
| 组合筛选 | 关键词沿用原全文检索字段和分词方式，空白表示不限关键词。集合可选，保留素材类型筛选。必须包含所有指定标签，命中任一排除标签即剔除。标签按完整名称匹配，沿用大小写处理，重复输入不影响结果，同一标签同时包含和排除时结果为空。页面显示生效条件并支持修改、清除 |
| 排序与分页 | 有关键词时也遵循创建时间升降序。提供上一页、下一页和匹配总数。同时间数据在稳定分页中无重复遗漏。筛选或排序变化时回到第一页，快速切换时以最新条件为准。合理处理空结果、加载失败、非法分页和特殊字符 |
| 导出全部匹配结果 | 在搜索页下载 CSV，筛选及顺序与列表一致，包含 `uuid`、`title`、`description`、`filename`、`media_type`、`tags`、`created_at`。支持中文、逗号、引号及换行，零条结果仍有表头。沿用现有登录鉴权，下载失败时有提示，只导出信息清单 |
| 编辑后的结果 | 通过现有素材详情入口修改标题、描述或标签后，下一次搜索和 CSV 导出均反映修改 |
| 测试与交付 | 自动化测试覆盖组合筛选、多页、相同创建时间、导出一致性和编辑后的查询。提供可复现的数据生成方式、Fork 链接、分支、最终 commit SHA 和 `SUBMISSION.md`，保留开发提交历史 |


## 5. 已实现功能

| 来源 | 功能 | 当前实现 |
| --- | --- | --- |
| 原项目 | 登录和角色权限 | 用户登录后可按角色访问对应页面和接口 |
| 原项目 | 素材上传和维护 | 支持上传、查看素材、编辑标题和描述、增删标签及管理集合 |
| 本次改造 | 组合筛选 | 标题和描述支持连续片段匹配。关键词、集合、素材类型、包含标签和排除标签取交集，返回 `active` 素材。页面支持修改和清除筛选，并显示当前条件 |
| 本次改造 | 排序和分页 | 创建时间可正序或倒序，同一时间以素材 ID 固定顺序。每页 12 条，显示匹配总数并提供翻页控件 |
| 本次改造 | 搜索状态 | 筛选或排序变化后回到第一页，过时请求不会覆盖最新结果。页面显示空结果或加载失败提示 |
| 本次改造 | CSV 导出 | 使用当前筛选和排序下载全部匹配素材。CSV 使用带 BOM 的 UTF-8，`tags` 列用按名称排序的 JSON 数组，例如 `["approved","campaign"]` |

最近一次全量测试为 **30 项通过、2 项跳过、0 项失败**，有 2 条 FastAPI 弃用警告。跨页导出和 CSV 字段使用自动化测试验证。已在 Microsoft Edge 使用独立示例库验证跨页下载及标签增删后的查询和导出。运行命令和测试方法见第 6 节。

## 6. 启动与测试

### 本地启动

在项目根目录打开 Git Bash。首次运行时创建虚拟环境、安装依赖并生成演示数据。

```bash
uv venv --python 3.12
uv pip install -e '.[dev]'
export KEEPSTACK_AI_ENABLED=false
export KEEPSTACK_OCR_ENABLED=false
uv run --no-sync python -m keepstack seed
uv run --no-sync python -m keepstack
```

保持启动窗口开着，访问 http://localhost:8000，使用 `seed` 打印的演示账号登录。再次启动时，进入项目目录，执行两条 `export` 和最后一条启动命令即可。新建本地数据库时才需要再次运行 `seed`。

### 自动化测试与实测结果

在项目根目录另开一个 Git Bash 窗口，执行：

```bash
uv run --no-sync python -m pytest -q
```

如果已安装 Node.js，可以额外执行 `node --check web/app.js` 检查 JavaScript 语法。

本次复测 **30 项通过、2 项跳过、0 项失败**，有 2 条 FastAPI 弃用警告。JavaScript 语法检查通过。自动化测试自行在临时目录生成数据，覆盖标签增删后搜索和导出、组合标签筛选、跨页结果、相同创建时间、导出与列表一致性、编辑后标题和描述的检索，以及 CSV 对中文、引号、逗号和换行的处理。

## 7. 实现选择与限制

- 列表和导出共用筛选和排序规则。分页只作用于列表，CSV 返回全部匹配记录。
- 每页 12 条。创建时间相同时按素材 ID 固定顺序，在数据不变时避免重复或遗漏。
- 保留现有全文搜索，同时允许对标题和描述做连续片段匹配，支持不加空格的中文单字和末尾数字查询。
- CSV 使用带 BOM 的 UTF-8，标签按名称排序后保存为 JSON 数组。导出在请求期间同步生成，CSV 内容暂存在内存中。结果量越大，生成时的内存用量越高。

## 8. Review 说明

### 实际自动化测试样例

| 场景 | 输入或操作 | 测试断言 |
| --- | --- | --- |
| 组合筛选 | 在 `Search fixture` 集合搜索 `Harbor`，素材类型选 `image`，包含 `APPROVED`、`campaign` 和重复的 `approved`，排除 `internal`、`private` | 匹配 3 条。只带 `campaign-extra`、不在集合或已删除的素材被排除。把 `campaign` 同时填入包含和排除条件时，匹配 0 条 |
| 同时间跨页 | 3 条匹配素材中有 2 条的创建时间是 `2026-01-01`，另一条是 `2026-02-01`。升序时先取 1 条，再从偏移量 1 取 2 条 | 合并后得到预期的 3 个 UUID，无重复或遗漏。切换降序后，2 月创建的素材排在最前 |
| 非法分页 | 分别传入 `limit=0`、`limit=201` 和 `offset=-1` | 三个非法参数均被接口参数校验拒绝 |
| CSV 一致性 | 将含中文、逗号、双引号和换行的描述写入测试素材，然后导出全部匹配项 | CSV 的 UUID 顺序与两页列表拼接后完全一致，读回的描述和原文一致。切换到无匹配的素材类型时，CSV 只有表头 |
| 编辑标题和描述 | 保存标题 `验收标题8123` 和描述 `内部描述4567`，分别用单字、连续片段、`8123`、`4567` 或完整文字查询 | 均可找到修改后的素材。按描述片段搜索时，列表和 CSV 的 UUID 顺序一致 |
| 增删标签 | 给测试素材添加 `REVIEWTAG8123`，用小写 `reviewtag8123` 搜索和筛选，再移除标签 | 添加后匹配 1 条且 CSV 含该标签。移除后，关键词查询、标签筛选和 CSV 均为 0 条 |

### 测试结构列表

测试集中在 [tests/test_core.py](tests/test_core.py)。运行时自动生成临时数据库和图片，不需要手动导入本地素材。

- **数据准备**
  - `combined_search_assets` 生成 9 条素材和 1 个集合，包含匹配项、同一时间创建的素材和各种应排除的素材。
- **查询和分页测试**
  - `test_combined_search_and_stable_pagination` 检查组合条件、正倒序、跨页稳定性和空结果。
  - `test_assets_rejects_invalid_pagination` 检查 3 组非法分页参数。
- **CSV 测试**
  - `test_csv_export_matches_all_pages_and_preserves_fields` 检查全量导出、顺序、字符转义和空结果表头。
  - `test_csv_export_route_has_authentication_and_precedes_asset_detail` 检查导出路由挂载登录鉴权，并优先于素材详情路由匹配。
- **编辑后的查询与导出测试**
  - `test_title_and_description_substring_search_and_export` 检查编辑后的标题与描述搜索，以及描述搜索结果的导出。
  - `test_tag_edits_refresh_search_and_csv` 检查添加、移除标签后，关键词搜索、标签筛选和 CSV 是否同步更新。

### 示例素材的实际标签

示例数据中的 `Heritage building facade`（历史建筑外立面）实际带有 `heritage`（文化遗产）、`architecture`（建筑）、`history`（历史）、`green`（绿色）和 `portrait`（竖幅）标签。它的替代版本 `Heritage building facade (alt)` 也带有 `heritage`、`architecture` 和 `history`，另有 `black`、`dark` 和 `landscape` 标签。

1. 清除现有筛选，在搜索框填写 `Heritage building facade`。
2. 在 **Include all tags** 中分别输入 `heritage` 和 `history`，每行一个。在这次验收的独立示例库中，两张素材都匹配。
3. 在 **Exclude any tag** 输入 `portrait`，结果只剩 `Heritage building facade (alt)`。
4. 把排除标签改为 `history`。由于 `history` 同时出现在包含和排除框中，结果应为零条。

### 浏览器实测

使用 Microsoft Edge 在独立的 24 条示例素材库上走查。从第 2 页点击 **Export CSV**，下载得到 24 条不重复记录，包含两页的素材。添加 `qaedge8123` 后，页面和 CSV 均匹配 1 条且 CSV 包含新标签。移除该标签后，页面显示无匹配，CSV 只保留表头。

## 9. CSV 导出结果

以下表格来自实际下载的 `keepstack-assets (2).csv`。在素材详情中添加测试标签 `qaedge8123` 后，用该标签搜索并筛选，再点击 **Export CSV**。导出文件只有 1 条匹配记录，且该行的 `tags` 包含新标签，用于验证标签修改后查询与导出同步更新。

| uuid | title | description | filename | media_type | tags | created_at |
| --- | --- | --- | --- | --- | --- | --- |
| db569607-8ba8-4a7d-8f6a-da9df6cb7c6f | Heritage building facade (alt) |  | heritage_building_facade_2.jpg | image | ["architecture","black","dark","heritage","history","landscape","qaedge8123"] | 2026-12-08T07:47:45.129135+00:00 |

### 第 2 页导出的完整表格

以下内容来自实际下载的 `keepstack-assets (1).csv`。在独立的 24 条示例素材库中，保留默认排序和全部素材范围，翻到第 2 页后点击 **Export CSV**。文件包含两页共 24 条不重复的记录，表格按原导出顺序展示，用于验证 CSV 不受当前页限制。

| uuid | title | description | filename | media_type | tags | created_at |
| --- | --- | --- | --- | --- | --- | --- |
| 26fc73ee-e941-454a-930a-ea1130c0f3ad | Library reading room (alt) |  | library_reading_room_2.jpg | image | ["black","culture","dark","interior","landscape","library"] | 2026-12-08T07:47:45.774905+00:00 |
| cac47f2d-96a5-4601-9795-c5fbe9f98f16 | Library reading room |  | library_reading_room_1.jpg | image | ["black","culture","dark","interior","landscape","library"] | 2026-12-08T07:47:45.727675+00:00 |
| ef2f514f-5604-44c1-8672-ca2a964ae317 | Road maintenance notice (alt) |  | road_maintenance_notice_2.jpg | image | ["green","notice","portrait","public-works","roads"] | 2026-12-08T07:47:45.679672+00:00 |
| a6f7e97a-72a7-4bac-8023-beed5be892bb | Road maintenance notice |  | road_maintenance_notice_1.jpg | image | ["black","dark","notice","public-works","roads","square"] | 2026-12-08T07:47:45.628188+00:00 |
| 76af4af1-3a5e-43ef-a81d-7523423716d0 | Municipal logo mark (alt) |  | municipal_logo_mark_2.jpg | image | ["black","brand","civic","dark","landscape","logo"] | 2026-12-08T07:47:45.573683+00:00 |
| cc64142a-a6c9-460b-b6e1-7ad8d2c10554 | Municipal logo mark |  | municipal_logo_mark_1.jpg | image | ["brand","brown","civic","dark","logo","portrait"] | 2026-12-08T07:47:45.511015+00:00 |
| 207eedae-c716-405b-a316-0a132ea7a403 | River watershed diagram (alt) |  | river_watershed_diagram_2.jpg | image | ["brown","dark","diagram","environment","square","water"] | 2026-12-08T07:47:45.447639+00:00 |
| c7c2a194-b6d2-4d60-983b-9747d73c35ff | River watershed diagram |  | river_watershed_diagram_1.jpg | image | ["black","dark","diagram","environment","square","water"] | 2026-12-08T07:47:45.404830+00:00 |
| 1064a999-7c50-4db9-8bff-79ae1f734e6d | Census infographic (alt) |  | census_infographic_2.jpg | image | ["black","census","dark","data","infographic","portrait"] | 2026-12-08T07:47:45.336115+00:00 |
| d5c84142-3b2d-43e3-bae5-6fa8593e8cdd | Census infographic |  | census_infographic_1.jpg | image | ["census","dark","data","green","infographic","landscape"] | 2026-12-08T07:47:45.289014+00:00 |
| 1f009f52-c9d0-4b18-862b-1a39dcda1007 | Park event banner (alt) |  | park_event_banner_2.jpg | image | ["black","community","dark","event","park","portrait"] | 2026-12-08T07:47:45.241100+00:00 |
| 67ca999e-4f43-4b60-bd24-0c37e3cffab3 | Park event banner |  | park_event_banner_1.jpg | image | ["black","community","dark","event","park","square"] | 2026-12-08T07:47:45.193285+00:00 |
| db569607-8ba8-4a7d-8f6a-da9df6cb7c6f | Heritage building facade (alt) |  | heritage_building_facade_2.jpg | image | ["architecture","black","dark","heritage","history","landscape"] | 2026-12-08T07:47:45.129135+00:00 |
| a4e0b4c8-78c0-4b1b-93ec-c854e25f8605 | Heritage building facade |  | heritage_building_facade_1.jpg | image | ["architecture","green","heritage","history","portrait"] | 2026-12-08T07:47:45.081103+00:00 |
| 90a6a89e-8720-403d-9b45-5f90bbb69489 | Coastal survey photo (alt) |  | coastal_survey_photo_2.jpg | image | ["black","coast","dark","environment","landscape","survey"] | 2026-12-08T07:47:45.032988+00:00 |
| 5152b673-5a9c-4f43-8369-edc061324863 | Coastal survey photo |  | coastal_survey_photo_1.jpg | image | ["black","coast","dark","environment","square","survey"] | 2026-12-08T07:47:44.969960+00:00 |
| dd2577be-cf6c-4d5d-a9d2-7bd6613bd7d4 | Public transit poster (alt) |  | public_transit_poster_2.jpg | image | ["black","civic","dark","portrait","poster","transit"] | 2026-12-08T07:47:44.922384+00:00 |
| 6a0dde5f-10a2-4d26-8a53-5f162e969af8 | Public transit poster |  | public_transit_poster_1.jpg | image | ["brown","civic","dark","poster","square","transit"] | 2026-12-08T07:47:44.869260+00:00 |
| efc06742-1a02-408c-8bd5-dbbda58c1781 | Quarterly report cover (alt) |  | quarterly_report_cover_2.jpg | image | ["black","dark","document","finance","landscape","report"] | 2026-12-08T07:47:44.811671+00:00 |
| dc076413-fb35-4f46-85b8-dd0a9d54f427 | Quarterly report cover |  | quarterly_report_cover_1.jpg | image | ["brown","dark","document","finance","landscape","report"] | 2026-12-08T07:47:44.747981+00:00 |
| ebd81d34-d87c-4e13-8e29-819bcad52e1e | Mountain trail map (alt) |  | mountain_trail_map_2.jpg | image | ["black","dark","landscape","map","outdoors","terrain"] | 2026-12-08T07:47:44.699907+00:00 |
| f28099e1-917d-4905-a8f7-82c34a7825c4 | Mountain trail map |  | mountain_trail_map_1.jpg | image | ["black","dark","landscape","map","outdoors","terrain"] | 2026-12-08T07:47:44.652139+00:00 |
| 92b697c3-f7d0-40c3-b2cc-bea42e73655d | City skyline at dusk (alt) |  | city_skyline_at_dusk_2.jpg | image | ["architecture","black","city","dark","landscape","skyline"] | 2026-12-08T07:47:44.604525+00:00 |
| 56002e91-b206-4c93-b3ba-4d0bfe43674c | City skyline at dusk |  | city_skyline_at_dusk_1.jpg | image | ["architecture","blue","city","portrait","skyline"] | 2026-12-08T07:47:44.540608+00:00 |
