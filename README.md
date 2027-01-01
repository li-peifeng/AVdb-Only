<p align="center">
  <a href="https://peifeng.li"><img width="184" alt="AVDB logo" src="public/logo.svg" /></a>
</p>
<p align="center">
  <a href="https://hub.docker.com/r/leolitaly/avdb"><img src="https://img.shields.io/docker/pulls/leolitaly/avdb?color=%2348BB78&logo=docker&label=pulls" alt="Docker pulls" /></a>
</p>

# Avdb

Avdb 是面向个人影视资源管理的全流程自动化系统，覆盖「站点采集 → 规则筛选 → 下载入库 → Emby 联动 → 消息通知 → 可视化管理」。

**[Docker Hub 的 `leolitaly/avdb:latest`](https://hub.docker.com/r/leolitaly/avdb/tags) 已切换为 Go 正式版**，支持 Linux AMD64 和 ARM64，内置网页和程序启动器。正在使用 Python 版的用户请先阅读[迁移步骤](#从-python-版迁移)，再重建容器。

## 近期更新

[Avdb Go `20270101-1846`](https://github.com/li-peifeng/Avdb-OTA/releases/tag/go-20270101-1846) 要求 Docker 镜像至少为 `20270101-0000`。[升级步骤](https://github.com/li-peifeng/AVdb-Only/wiki/镜像自更新#已使用-go-版) · [完整更新日志](https://github.com/li-peifeng/AVdb-Only/wiki/更新日志)

- **访问令牌取链**　用 [`include_pending=true` 查找待取链原帖](https://github.com/li-peifeng/AVdb-Only/wiki/API接口#按番号查询资源)，确认可能扣费后提交一次取链。用 `post_tid` 查询进度，再用返回的文件 ID [单独或批量下载](https://github.com/li-peifeng/AVdb-Only/wiki/API接口#手动下载与批量进度)。
- **Jasna 分集**　[资源页显示整帖合计](https://github.com/li-peifeng/AVdb-Only/wiki/TG监控#jasna-原帖大小与分集)，[订阅逐个核对文件大小](https://github.com/li-peifeng/AVdb-Only/wiki/订阅规则#jasna-分集大小与文件数)。查看已公布的大小不会消耗取链额度。
- **演员订阅**　在「订阅管理 → 默认规则」设置[演员类别过滤](https://github.com/li-peifeng/AVdb-Only/wiki/设置-规则#演员类别过滤与同步)。新建订阅自动带入，是否覆盖已有演员可单独选择。
- **资源取链**　在「LTX破解」按[已取链或未取链](https://github.com/li-peifeng/AVdb-Only/wiki/资源库#按需提取链接)筛选。Jasna 私聊已经收到链接时，先[补查回复](https://github.com/li-peifeng/AVdb-Only/wiki/TG监控#补查回复或补取历史链接)。补取历史链接会发出新请求，可能扣费。
- **资源迁移**　手动导入只接受[授权保护的 V2 `.avdb` 资源包](https://github.com/li-peifeng/AVdb-Only/wiki/设置-数据库#导入资源库数据)。请从原实例重新导出，设置备份仍用加密 ZIP。
- **订阅与网络**　[订阅命中后自动取链](https://github.com/li-peifeng/AVdb-Only/wiki/订阅规则#订阅命中后自动取链)默认关闭。AVBASE 可选 Trawl 或 FlareSolverr，[R18 全量更新](https://github.com/li-peifeng/AVdb-Only/wiki/设置-网络#r18-更新使用代理)可单独开启代理。

## 新安装

将 [docker-compose.yml](docker-compose.yml) 保存到独立目录，在该目录执行以下命令。

```sh
docker compose pull avdb
docker compose up -d avdb
```

访问 `http://服务器地址:8000` 创建管理员。默认使用 SQLite，数据保存在 `./data`。如需 PostgreSQL，请先设置数据库密码，在 `./data/app.env` 配置 `DATABASE_URL`，并确认数据库已就绪。标准模板可用 `docker compose --profile postgres up -d postgres` 启动可选数据库。

[全套模板](all-docker-compose.yml) 使用已有的 `avdb_net` 网络，包含 PostgreSQL、TRAWL 和 Redis。首次部署前请在项目的 `.env` 设置 `POSTGRES_PASSWORD`，然后执行 `docker compose -f all-docker-compose.yml up -d`。Avdb 数据目录为 `./avdb`，其中的 `app.env` 可用 `DATABASE_URL` 指定其他数据库。使用此模板时，将下文的 `docker compose` 换为 `docker compose -f all-docker-compose.yml`。

## 从 Python 版迁移

1. **先停旧服务，保留原容器。** 备份数据库、完整数据目录和密钥，保留 `app.env`、`.credential.key` 或原来的 `AVDB_CREDENTIAL_KEY`。旧示例中的 `sqlite:///./data/avdb.db` 是相对路径。请确认备份中有实际使用的数据库。若数据库在容器可写层，须先导出主库和配套日志，再删除或重建容器。
2. 将备份恢复到独立目录，完整挂载到可写、可执行的 `/data`。SQLite 使用 `sqlite:////data/avdb.db`，建议额外预留约两倍原库大小的空间。**PostgreSQL 请先恢复到独立库**，在副本的 `app.env` 中将 `DATABASE_URL` 指向该库。向导会直接升级所连的库。核对 Compose 与容器环境变量，避免覆盖副本配置。
3. 保留原端口、媒体挂载和时区，镜像改为 `leolitaly/avdb:latest`。服务就绪后后台调度始终运行，`AVDB_SCHEDULER_ENABLED=0` 和 `AVDB_RECOVER_TASKS=0` 已失效。迁移前请关闭不需要的采集、订阅下载和发布任务，试运行副本时隔离外部服务和正式媒体目录。执行 `docker compose pull avdb` 和 `docker compose up -d --no-deps avdb`，只重建 Avdb 服务。
4. 用 `docker compose logs avdb` 查看本次启动的「Avdb Go 迁移确认码」，打开网页按向导操作。迁移完成后用原账号登录，核对资源、下载记录、订阅和任务，再按需开启各项任务。SQLite 迁移后使用 `/data/avdb-go/avdb.db`，以后请继续备份完整的 `/data`，包括原库、迁移记录和密钥。

**回退到 Python 版**时，先停止 Go 服务并另存新数据，再用 `leolitaly/avdb:20261217-0921` 和迁移前的备份恢复旧实例。Go 版新增的数据不会自动同步回旧库。请勿同时运行两个实例操作同一数据库或账号会话。

## 后续更新

**先看镜像版本，再看程序版本。** [Avdb Go `20270101-1846`](https://github.com/li-peifeng/Avdb-OTA/releases/tag/go-20270101-1846) 要求 Docker 镜像至少为 `20270101-0000`。如果镜像更旧、无法识别，或检查更新时提示「Go 升级清单含未知或重复字段」，请备份数据库和整个数据目录，沿用原挂载和数据库连接[拉取镜像并重建容器](https://github.com/li-peifeng/AVdb-Only/wiki/镜像自更新#用-docker-更新-go-镜像)。Python 版请先[用副本迁移](#从-python-版迁移)。

此后，在「关于程序 → 系统更新」可安装 [GitHub Latest 的 Go 正式版](https://github.com/li-peifeng/Avdb-OTA/releases/latest)，标签为 `go-YYYYMMDD-HHMM`。程序与内置网页一起更新，无需挂载 Docker 套接字。

**[Go 版 `20261223-1500`](https://github.com/li-peifeng/Avdb-OTA/releases/tag/go-20261223-1500)** 支持用 AVBASE 发现作品，并按优先级匹配本地资源和 JavDB 网页磁力。升级前请先备份。新版已移除 X1080X，启动时会清理该站资源和下载记录，保留已经下载的文件。[升级后检查站点与任务](https://github.com/li-peifeng/AVdb-Only/wiki/任务计划#x1080x-移除说明)

## 核心特色

### 资源采集与订阅

- 色花堂支持按游标增量采集与全量回填。LTX、LTXJAV 可从 Telegram 会话或资源包导入。
- 在「设置 → 规则 → 订阅」选择 JavDB 或 [AVBASE](https://github.com/li-peifeng/AVdb-Only/wiki/订阅规则#使用-avbase-发现作品)。使用 AVBASE 时，在网络设置中选择 Trawl 或 FlareSolverr 并保存对应地址。
- 支持版块过滤、并发控制、异常重试与采集后资源库导出。
- 同帖多条资源链接可一次复制或下载，资源包中的 Telegram 原图会按需加载。

### 规则驱动自动下载

- 按版块、分类、关键字和时间窗口筛选资源。
- 规则可指定下载器与保存目录，任务触发后自动提交下载。
- 支持下载记录追踪与快捷下载模式。

### 多下载器统一接入

- 支持 qBittorrent、Transmission、迅雷、CloudNAS / CloudDrive 与 115。
- 下载器配置可即时更新，无需重启整套服务。

### 通过访问令牌查询、取链和下载

在「访问令牌」创建独立令牌。将 `AVDB_BASE_URL` 设为服务地址（末尾不加 `/`），`AVDB_API_TOKEN` 设为令牌，替换示例番号后可先只读查询。

~~~bash
curl -sSG "$AVDB_BASE_URL/api/v1/articles/torrents" \
  -H "X-API-Key: $AVDB_API_TOKEN" \
  --data-urlencode 'num=TEST-123' \
  --data-urlencode 'include_pending=true'
~~~

- 已有链接时，用文件 `id` 或 `download_url` [直接提交下载](https://github.com/li-peifeng/AVdb-Only/wiki/API接口#手动下载与批量进度)。三个手动下载接口均支持 `manual`，原有 `manul` 继续可用。
- `link_status=pending` 时，核对原帖及额度后再[提交取链](https://github.com/li-peifeng/AVdb-Only/wiki/API接口#按原帖取链)。取链成功只更新资源库。用原帖 `id` 单独查询 `GET /api/v1/articles/torrents?post_tid=原帖ID`，从 `ready` 结果中选择所需的文件 ID。
- 已排队时只查进度。失败、超时或返回空列表时，先核对 TG 取链记录与余额，避免重复扣费。

### Emby 深度联动与演员管理

- 支持媒体库匹配、Webhook、自动刷新和快捷播放入口。
- 可补齐演员头像、简介、性别、TMDB ID 等资料。
- 提供演员搜索、重名检测、头像管理、重命名、删除与映射表维护工具。

### 可观测任务调度

- 支持五字段 Cron 定时任务，可新增、编辑、启停、立即执行与追踪运行状态。
- 支持资源库自动导出、在线更新检查与运行日志查看。

### 通知中心

- 支持 Telegram / 企业微信通知、模板消息和事件开关。
- 下载完成与 Emby 媒体新增、删除事件均可联动推送。

### 前后端一体化与移动端适配

- 后端直接托管前端构建产物，统一访问入口。
- 支持图片代理与缓存、登录页海报墙、图片预览与下载、PWA 移动端适配。

## 文档与指南

Emby 插件 Magic Tools `2026.12.23.237` 将刮削菜单和联动设置统一改名为 Yori。升级后原有设置会保留。多选视频后，在「更多」中点击「使用 Yori 刮削」即可批量提交。[插件下载](https://github.com/li-peifeng/AVdb-Only/tree/main/Avdb-Magic-Tools) · [Yori 刮削联动](https://github.com/li-peifeng/AVdb-Only/wiki/Emby插件#yori-刮削联动) · [STRM 截图和预览图](https://github.com/li-peifeng/AVdb-Only/wiki/Emby插件#strm-截图和预览图)

如需沿用 Yori 中的演员显示名，请在 Avdb 创建独立访问令牌，再从 Yori 的自定义映射表选择「导出到 AVDB」。[演员映射同步](https://github.com/li-peifeng/AVdb-Only/wiki/演员管理#yori-自定义演员映射) · [Yori 联动配置](https://github.com/li-peifeng/Yori/wiki/Emby与Magic-Tools联动刮削)

| 文档 | 内容 |
| --- | --- |
| [Avdb 使用指南](https://github.com/li-peifeng/AVdb-Only/wiki) | 全部页面、功能说明与使用路径。 |
| [安装与部署指南](https://github.com/li-peifeng/AVdb-Only/wiki/安装与部署) | Docker Compose、容器作用、端口、数据卷与部署检查。 |
| [访问令牌](https://github.com/li-peifeng/AVdb-Only/wiki/访问令牌) | 创建令牌、查看开放范围和请求示例。 |
| [Go 版联动接口](https://github.com/li-peifeng/AVdb-Only/wiki/API接口#go-版联动接口) | 查询资源、确认取链、手动下载、查询批量进度及排错。 |
| [更新日志](https://github.com/li-peifeng/AVdb-Only/wiki/%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97) | 版本更新历史。 |

**AVDB by LeoLi** · [Telegram：@avdb_chat](https://t.me/avdb_chat) ☕️ [爱发电](https://ifdian.net/a/leoavdb)
