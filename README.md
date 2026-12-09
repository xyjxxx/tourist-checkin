# 🧭 拾光旅记

<p align="center">
  <img src="tourist-checkin-miniprogram/assets/logo-travel.jpg" alt="拾光旅记" width="160" />
</p>

<p align="center"><b>旅游打卡社交平台 · Web 与微信小程序</b></p>

<p align="center">
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue-3-42b883" />
  <img alt="Spring Boot 3.2.5" src="https://img.shields.io/badge/Spring%20Boot-3.2.5-6db33f" />
  <img alt="微信小程序" src="https://img.shields.io/badge/WeChat-Mini%20Program-07c160" />
</p>

**拾光旅记**是一个全栈旅游打卡社交平台。你可以在地图上标记旅途中的地点，用照片和文字记录见闻，也可以在出发前规划多日行程。项目包含基于 **Vue 3 + TypeScript** 的 Web 前端、原生微信小程序，以及使用 **Spring Boot + MyBatis Plus** 的后端 API。

---

## ✨ 功能特性

- **地图打卡**。查找附近地点，在高德地图上浏览旅行足迹，发布带位置的图文打卡。
- **图文游记**。撰写、编辑和收藏游记，也可以按日期回顾旅行记录。
- **多日行程**。按天安排行程，添加景点和其他地点。
- **社交互动**。点赞、评论、关注其他旅行者，浏览热门话题并接收互动通知。
- **旅行发现**。查看热门打卡、商家和美食推荐，发现下一站。
- **成就与分享**。解锁成就徽章、查看打卡统计，在微信小程序中生成分享海报。
- **内容管理**。Web 管理后台提供用户管理、内容审核和举报处理。

---

## 📋 软件与环境要求

| 项目 | 要求 |
| --- | --- |
| 后端 | JDK 17、Maven 3.8+ |
| Web 前端 | Node.js 18+、npm |
| 数据服务 | MySQL 8.0+、Redis 7.0+ |
| 微信小程序 | 微信开发者工具，使用微信登录时需配置自己的小程序 AppID 和 AppSecret |
| 地图功能 | 高德地图开发者凭据 |

---

## 🚀 启动项目

### 1. 下载项目并初始化数据库

```bash
git clone https://github.com/xyjxxx/tourist-checkin.git
cd tourist-checkin
mysql --default-character-set=utf8mb4 -u root -p
```

在 MySQL 客户端执行以下命令，创建 `tourist_checkin` 数据库和初始表。

```sql
SOURCE init_complete.sql;
```

### 2. 启动后端

启动 MySQL 和 Redis。在运行 Maven 的终端中设置 `DB_PASSWORD`、`JWT_SECRET`、`WX_APPID` 和 `WX_SECRET`。数据库用户名默认为 `root`，可通过 `DB_USERNAME` 修改。JWT 签名密钥至少需要 32 字节，微信凭据用于小程序登录。

默认连接本机的 MySQL（3306）和 Redis（6379）。Redis 或地图服务的配置可参考 [application.yml](tourist-checkin-backend/src/main/resources/application.yml)。

```bash
cd tourist-checkin-backend
mvn spring-boot:run
```

后端默认监听 `http://localhost:8080`。

### 3. 启动 Web 前端

在另一个终端中，从仓库根目录运行以下命令。

```bash
cd tourist-checkin-frontend
npm ci
npm run dev
```

打开 `http://localhost:5173`。开发服务器会将 `/api` 和 `/uploads` 请求转发到本地后端。使用高德地图时，参考 [.env.example](tourist-checkin-frontend/.env.example)，在前端目录的 `.env.development.local` 中配置 `VITE_AMAP_KEY` 和 `VITE_AMAP_SECURITY_CODE`。

### 4. 运行微信小程序

1. 在微信开发者工具中导入 [tourist-checkin-miniprogram](tourist-checkin-miniprogram/) 并配置自己的 AppID。
2. 在 [app.js](tourist-checkin-miniprogram/app.js) 中，将 `globalData.baseUrl` 改成小程序可访问的后端地址，请求工具会自动拼接 `/api`。
3. 如需加载 Lottie 动画，在小程序目录运行 `npm ci`，然后在微信开发者工具中选择「工具 → 构建 npm」。

---

## 📦 构建项目

在后端目录打包后，运行生成的 JAR。

```bash
mvn clean package -DskipTests
java -jar target/tourist-checkin2.1.jar
```

在 Web 前端目录执行 `npm run build`，产物位于 `dist/`。部署 Web 前端时，将 `/api` 和 `/uploads` 路由转发到后端。

---

## 📁 项目结构

| 路径 | 作用 |
| --- | --- |
| [tourist-checkin-backend/](tourist-checkin-backend/) | Spring Boot 后端 API、数据访问和实时通知 |
| [tourist-checkin-frontend/](tourist-checkin-frontend/) | Vue 3 Web 前端和管理后台 |
| [tourist-checkin-miniprogram/](tourist-checkin-miniprogram/) | 微信小程序客户端 |
| [init_complete.sql](init_complete.sql) | MySQL 数据库初始化脚本 |
| [PROJECT_REPORT.md](PROJECT_REPORT.md) | 项目报告，包含数据库结构、API 和页面路由 |

---

## ❓ 常见问题

| 问题 | 排查方法 |
| --- | --- |
| 后端启动时报数据库连接错误 | 确认 MySQL 正在运行，已导入初始化脚本，且数据库账号密码正确。 |
| Web 页面打开后请求失败 | 确认后端正在监听 8080 端口，并通过 Vite 开发服务器访问页面。 |
| 地图无法显示 | 检查高德 Key、安全密钥及其域名配置，修改后重启 Vite。 |
| 小程序无法请求后端 | 检查 `baseUrl` 是否可达。真机或发布环境应使用已在微信公众平台配置的 HTTPS 请求域名。 |

---

## 📄 项目文档

更多技术细节见 [拾光旅记项目报告](PROJECT_REPORT.md)。
