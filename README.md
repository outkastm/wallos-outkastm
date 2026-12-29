# Wallos for TerraMaster TOS 7 (`wallos-outkastm`)

**Wallos** is an open-source, self-hostable personal subscription tracker designed to simplify managing recurring expenses, multi-currency budgets, renewal reminders, and spending statistics — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Subscription & Expense Tracking:** Organize recurring subscriptions with custom categories, payment methods, household members, billing cycles, and sorting views.
- **Multi-Currency & Exchange Rates:** Track subscriptions in multiple currencies with optional automatic currency conversion via the Fixer API.
- **Notifications & Reminders:** Receive upcoming payment and cancellation reminders via Email (SMTP), Discord, Pushover, Telegram, Gotify, or custom Webhooks.
- **Statistics, Mobile & Companion App:** Inspect monthly/yearly spending breakdowns, use the responsive mobile UI or native Wallos Android app (via API key), configure OIDC/OAuth sign-in, and optionally enable AI recommendations (OpenAI, Gemini, OpenRouter, or local Ollama).

## First-Time Setup & Login

1. Open **TOS App Center** and install **Wallos** (`wallos-outkastm`).
2. Launch Wallos from the TOS 7 desktop or navigate to `http://<NAS_IP>:3255`.
3. On first launch, no default password is pre-configured — SQLite database initialization and migrations run automatically, and you will be prompted on the **registration page** to create the initial administrator account and select your main currency.

## Port, Storage & Permissions

- **WebUI URL:** `http://<NAS_IP>:3255` (Host port `3255` -> Container port `80`, HTTP)
- **Container Image:** `bellamy/wallos:6.2.1` (multi-arch `linux/amd64` & `linux/arm64`)
- **Persistent Data Mounts:**
  - `/db` -> `/var/www/html/db:rw` (SQLite database `wallos.db`)
  - `/images` -> `/var/www/html/images/uploads/logos:rw` (Uploaded subscription logos and user avatars)
- **Runtime User:** Container startup maps `www-data` to `PUID=1000` / `PGID=1000` so Nginx workers, PHP-FPM, and mounted data files operate under UID/GID `1000:1000` (initial container entrypoint requires root briefly to bind internal port `80`, update `www-data` UID/GID, and start `crond` for scheduled reminders). Ensure mounted NAS folders grant read/write access to UID/GID `1000:1000`.

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`wallos-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch Docker image `bellamy/wallos:6.2.1` published by the **Wallos** project (`ellite/Wallos`). The maintainer does not modify the upstream container image, does not operate any backend servers for Wallos, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
Wallos runs locally on your TerraMaster NAS. All user accounts, subscriptions, categories, currencies, payment history, notification settings, and uploaded logos are stored exclusively in the local SQLite database (`/var/www/html/db`) and uploads directory (`/var/www/html/images/uploads/logos`).

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://<NAS_IP>:3255` (`/health.php`, WebUI) | Local LAN Inbound | Local web interface, API, and Docker health checks | Required (Local only) |
| GitHub Releases (`api.github.com/repos/ellite/Wallos`) | Outbound HTTPS | Periodic check (`checkforupdates.php`) to notify when a newer Wallos release is available | Automatic (read-only) |
| Fixer API / Exchange-Rate API | Outbound HTTPS | Optional daily currency exchange rate updates when an API key is configured | Optional (Opt-in) |
| Web Logo Search | Outbound HTTPS | Optional logo lookup when manually searching for subscription service logos | Optional (On-demand) |
| User-configured Notification, OIDC, or AI Providers (SMTP, Discord, Telegram, Pushover, Gotify, Webhooks, OIDC, OpenAI/Gemini/OpenRouter/Ollama) | Outbound | Only contacted if explicitly configured by the user in Wallos settings | Optional (Opt-in) |

No advertising SDKs, third-party analytics, or maintainer telemetry are included.

### 4. Data Retention & Deletion
All application data resides solely on your NAS storage. You may export backups or delete data inside Wallos at any time, or permanently remove all data by uninstalling the package and deleting its `DockerAppData` directories (`/db` and `/images`).

### 5. Security Measures
- Runs without `privileged` mode or `host` networking, and maps the web/PHP runtime (`www-data`) to unprivileged UID/GID `1000:1000` via `PUID`/`PGID`.
- Nginx configuration explicitly denies direct HTTP access to `*.db`, `/.tmp/`, `/includes/`, and PHP execution inside uploaded logo directories.
- Database and uploaded media are isolated within the persistent `/db` and `/images` mounts.

## Part 2: Upstream Open-Source Software License

Wallos is free and open-source software licensed under the **GNU General Public License v3.0 (`GPL-3.0-only`)**.

- **Copyright:** Copyright (C) Henrique / Wallos contributors (`ellite/Wallos`)
- **License Text:** <https://github.com/ellite/Wallos/blob/main/LICENSE>
- **Source Code:** <https://github.com/ellite/Wallos>

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License v3.0 for more details.

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/wallos-docker>
- **Upstream Project & Issue Tracker:** <https://github.com/ellite/Wallos>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`wallos-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于 **Wallos** 上游项目（`ellite/Wallos`）发布的官方多架构镜像 `bellamy/wallos:6.2.1` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
Wallos 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有用户账号、订阅记录、分类、币种、历史账单、通知配置及上传的服务图标均仅保存在本地持久化挂载目录（`/var/www/html/db` 的 SQLite 数据库及 `/var/www/html/images/uploads/logos`）中。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://<NAS_IP>:3255`（`/health.php`、WebUI） | 局域网本地入站 | 本地网页界面、API 与容器健康检查 | 必需（仅本地） |
| GitHub Releases（`api.github.com/repos/ellite/Wallos`） | 出站 HTTPS | 定时检查 Wallos 新版本更新提醒（`checkforupdates.php`） | 自动（只读） |
| Fixer 汇率 API | 出站 HTTPS | 仅在用户主动填写 API Key 后用于定期获取汇率换算 | 可选（需手动开启） |
| 在线图标搜索 | 出站 HTTPS | 添加订阅时手动搜索服务商图标时按需请求 | 可选（按需） |
| 用户自行配置的通知渠道 / OIDC / AI 服务（SMTP、Discord、Telegram、Pushover、Gotify、Webhook、OIDC、OpenAI/Gemini/OpenRouter/Ollama） | 出站 | 仅在用户于设置中主动配置并启用后才会连接 | 可选（需手动开启） |

本应用不包含任何广告 SDK、第三方统计分析或维护者遥测组件。

### 4. 数据保留与删除
所有数据均完全由您掌控并保存在您的 NAS 存储中。您可随时在 Wallos 内导出备份或删除记录，或通过卸载应用并清理其 `DockerAppData` 持久化目录（`/db` 与 `/images`）来彻底删除全部数据。

### 5. 安全措施
- 容器不启用 `privileged` 特权模式，不使用 `host` 网络模式，并通过 `PUID=1000` / `PGID=1000` 将 Nginx 工作进程与 PHP-FPM 映射为非特权用户运行。
- 内置 Nginx 配置默认禁止直接通过 HTTP 访问 `*.db` 数据库文件、`/.tmp/`、`/includes/` 及上传目录中的 PHP 执行。
- 数据库与上传资源严格隔离在持久化挂载卷中。

## 第二部分：上游开源软件许可

Wallos 为自由开源软件，采用 **GNU 通用公共许可证 v3.0（`GPL-3.0-only`）** 发布。

- **版权归属：** Copyright (C) Henrique 及 Wallos 贡献者（`ellite/Wallos`）
- **完整许可证文本：** <https://github.com/ellite/Wallos/blob/main/LICENSE>
- **上游源代码仓库：** <https://github.com/ellite/Wallos>

本程序按“原样”发布，不附带任何明示或暗示的担保，详情请参阅 GNU General Public License v3.0 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/wallos-docker>
- **上游项目与问题反馈：** <https://github.com/ellite/Wallos>
