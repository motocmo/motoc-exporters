# MOTOC Exporters

Official upstream host exporter links and setup guides for MOTOC CloudOps.
MOTOC CloudOps 主机采集器官方上游链接与接入说明。

**This repository hosts no third-party binaries.** It contains only links and documentation.
Every download comes directly from the official upstream GitHub Releases page of the project
that publishes it. Nothing here redistributes, mirrors or repackages any exporter.

**本仓库不托管任何第三方安装包**，只提供链接和说明文档。所有下载均直接来自各项目官方的
GitHub Releases 页面，本仓库不二次分发、不镜像、不重新打包任何采集器。

## Exporter index / 采集器索引

| Pack / 可观测包 | Collector / 采集器 | Official repository / 官方仓库 | Official releases / 官方下载 | Version referenced by MOTOC CloudOps / 产品参照版本 |
|---|---|---|---|---|
| `linux` | node_exporter | [prometheus/node_exporter](https://github.com/prometheus/node_exporter) | [Releases](https://github.com/prometheus/node_exporter/releases) | `v1.12.1` |
| `linux-categraf` | Categraf | [flashcatcloud/categraf](https://github.com/flashcatcloud/categraf) | [Releases](https://github.com/flashcatcloud/categraf/releases) | `v0.5.18` |
| `windows` | windows_exporter | [prometheus-community/windows_exporter](https://github.com/prometheus-community/windows_exporter) | [Releases](https://github.com/prometheus-community/windows_exporter/releases) | `v0.31.9` |
| `mysql` | mysqld_exporter | [prometheus/mysqld_exporter](https://github.com/prometheus/mysqld_exporter) | [Releases](https://github.com/prometheus/mysqld_exporter/releases) | `v0.21.0` |
| `nvidia-dcgm` | dcgm-exporter | [NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) | [Releases](https://github.com/NVIDIA/dcgm-exporter/releases) | not pinned; pack unverified |

The referenced version is the upstream release whose metric names MOTOC CloudOps documents and
checks. A newer upstream release may rename or drop metrics; prefer the referenced version unless
your deployment's documentation says otherwise.

参照版本是 MOTOC CloudOps 文档和校验所依据的上游版本。更新的上游版本可能改名或移除指标，
除非部署文档另有说明，建议优先使用参照版本。

## How host metrics reach MOTOC CloudOps / 主机指标如何进入系统

Each exporter exposes metrics in Prometheus text format on the host, normally on loopback only.
An OpenTelemetry Collector on the same host scrapes that endpoint, keeps only the metric names
the host ingest accepts, adds the `ident` label that names the host, and sends OTLP over HTTPS to
`https://<ingest-host>/ingest/otlp/v1/metrics` with a host token. Categraf can also push by remote
write. A metric name or label outside the accepted list makes the ingest refuse the whole request,
so filter at the collector.

每个采集器在主机上以 Prometheus 文本格式暴露指标，通常只监听本机回环地址。同一主机上的
OpenTelemetry Collector 抓取该端点，只保留主机接入允许的指标名，加上标识主机的 `ident` 标签，
再携带主机令牌通过 HTTPS 以 OTLP 发送到 `https://<接入地址>/ingest/otlp/v1/metrics`。
Categraf 也可以通过 remote write 推送。允许列表之外的指标名或标签会让接入拒绝整个请求，
因此请在采集端过滤。

Keep the host token in a secret store or environment variable. Never write it into a committed file.

主机令牌请放在密钥存储或环境变量中，不要写进会提交到仓库的文件。

## 1. Linux - node_exporter (`linux`)

1. Download the archive for your platform from
   [node_exporter Releases](https://github.com/prometheus/node_exporter/releases) (referenced: `v1.12.1`).
2. Extract it and run `./node_exporter`. The default listen address is `:9100`.
3. Check locally: `curl -s http://127.0.0.1:9100/metrics | head`.
4. Point the host's OpenTelemetry Collector scrape at `127.0.0.1:9100` and keep the seven
   node-exporter names the `linux` pack reads.

1. 从 [node_exporter Releases](https://github.com/prometheus/node_exporter/releases) 下载对应平台的压缩包（参照版本 `v1.12.1`）。
2. 解压后运行 `./node_exporter`，默认监听 `:9100`。
3. 本机检查：`curl -s http://127.0.0.1:9100/metrics | head`。
4. 让主机上的 OpenTelemetry Collector 抓取 `127.0.0.1:9100`，只保留 `linux` 包读取的七个 node-exporter 指标。

## 2. Linux - Categraf (`linux-categraf`)

1. Download the archive for your platform from
   [Categraf Releases](https://github.com/flashcatcloud/categraf/releases), or use the container image
   `flashcatcloud/categraf:v0.5.18` (referenced: `v0.5.18`).
2. Enable the built-in `cpu`, `mem` and `disk` inputs.
3. Send the readings with the `ident` label set to the host name. Without `ident` the host ingest
   does not accept the points.

1. 从 [Categraf Releases](https://github.com/flashcatcloud/categraf/releases) 下载对应平台的压缩包，或使用容器镜像
   `flashcatcloud/categraf:v0.5.18`（参照版本 `v0.5.18`）。
2. 启用内置的 `cpu`、`mem` 和 `disk` 输入。
3. 上报时把 `ident` 标签设为主机名；缺少 `ident` 时主机接入不会接受这些数据点。

## 3. Windows - windows_exporter (`windows`)

1. Download the installer or binary from
   [windows_exporter Releases](https://github.com/prometheus-community/windows_exporter/releases).
   MOTOC CloudOps pins the metric names to **`v0.31.9`**; later releases renamed some metrics
   (for example a Windows name from a later release is not accepted by the host ingest).
2. The default listen port is `9182`.
3. **Allowlist-only scraping:** the collector scrape must keep only the windows_exporter names the
   host allowlist accepts and only the labels declared for them (`ident`, `core`, `mode`, `volume`,
   `nic`). Any other name or label refuses the whole request.
4. The supported shape is an OpenTelemetry Collector on the Windows host scraping windows_exporter
   on loopback and exporting OTLP with a host token.

1. 从 [windows_exporter Releases](https://github.com/prometheus-community/windows_exporter/releases) 下载安装包或可执行文件。
   MOTOC CloudOps 的指标名固定对应 **`v0.31.9`**；后续版本改名了部分指标，后续版本中的新名称不会被主机接入接受。
2. 默认监听端口 `9182`。
3. **只抓取允许列表内的指标：** 采集端抓取时只保留主机允许列表接受的 windows_exporter 指标名，
   并且只保留为其声明的标签（`ident`、`core`、`mode`、`volume`、`nic`）。其他指标名或标签会导致整个请求被拒绝。
4. 推荐方式是在 Windows 主机上运行 OpenTelemetry Collector，抓取本机回环地址上的 windows_exporter，
   并携带主机令牌以 OTLP 上报。

## 4. MySQL - mysqld_exporter (`mysql`)

1. Download the archive from [mysqld_exporter Releases](https://github.com/prometheus/mysqld_exporter/releases)
   (referenced: `v0.21.0`).
2. Give the exporter a MySQL account with the minimum privileges it needs, through its configuration
   file or environment, never on a command line that ends up in shell history.
3. Run it on the database host. The default listen address is `:9104`.
4. The collector scrape keeps only the four MySQL names the `mysql` pack reads and sets `ident`.

1. 从 [mysqld_exporter Releases](https://github.com/prometheus/mysqld_exporter/releases) 下载压缩包（参照版本 `v0.21.0`）。
2. 通过配置文件或环境变量给采集器配置一个仅具最小权限的 MySQL 账号，不要写在会留在命令历史里的命令行上。
3. 在数据库主机上运行，默认监听 `:9104`。
4. 采集端抓取时只保留 `mysql` 包读取的四个 MySQL 指标，并设置 `ident`。

## 5. NVIDIA GPU - dcgm-exporter (`nvidia-dcgm`)

The `nvidia-dcgm` pack is **unverified**: no real dcgm-exporter has sent a reading to MOTOC CloudOps
yet. Treat this section as setup guidance, not as verified support.

1. The host needs an NVIDIA GPU, a supported driver and DCGM.
2. Download from [dcgm-exporter Releases](https://github.com/NVIDIA/dcgm-exporter/releases), or use the
   upstream container image listed there.
3. The listen address is set by the upstream flags; see the upstream command reference. `dcgm-exporter --collectors` selects optional metrics beside the
   default ones.

`nvidia-dcgm` 包目前**尚未验证**：还没有真实的 dcgm-exporter 向 MOTOC CloudOps 上报过读数。
本节仅作为接入参考，不代表已验证支持。

1. 主机需要 NVIDIA GPU、受支持的驱动和 DCGM。
2. 从 [dcgm-exporter Releases](https://github.com/NVIDIA/dcgm-exporter/releases) 下载，或使用该页面列出的上游容器镜像。
3. 监听地址由上游参数决定，详见上游命令参考。`dcgm-exporter --collectors` 可在默认指标之外选择可选指标。

## Trademarks and licences / 商标与许可

All exporters named here are published by their upstream projects under their own licences.
Their names identify the upstream software only; this repository is not affiliated with or
endorsed by those projects. The documentation in this repository is licensed under Apache-2.0
(see [LICENSE](LICENSE)).

本文提到的所有采集器均由各自上游项目按其自身许可证发布。名称仅用于指代上游软件，本仓库与这些项目
没有隶属或背书关系。本仓库文档采用 Apache-2.0 许可证（见 [LICENSE](LICENSE)）。
