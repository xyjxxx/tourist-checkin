一、项目概述
Permalink: 一、项目概述
拾光旅记 是一个全栈旅游打卡社交平台，灵感来自小红书/Instagram，支持用户在旅行中打卡、分享游记、规划行程、互动交流。项目包含三个子项目：Web 前端（Vue 3）、后端 API（Spring Boot）和微信小程序。
• 项目名称: 拾光旅记 - 旅游打卡系统
• 架构: 前后端分离 + 微信小程序
• Web 前端: Vue 3 + TypeScript + Vite + Element Plus + Tailwind CSS
• 微信小程序: 原生微信小程序框架
• 后端: Spring Boot 3.2.5 + MyBatis Plus + MySQL + Redis
￼
二、项目结构
Permalink: 二、项目结构
Tourist check-in/
├── tourist-checkin-backend/          # 后端 (Spring Boot + Maven)
│   ├── src/main/java/com/travel/
│   │   ├── TouristCheckinApplication.java   # 启动类
│   │   ├── config/                  # 配置类 (Web, Redis, MyBatis, WebSocket 等)
│   │   ├── controller/              # REST 控制器 (20 个)
│   │   ├── service/                 # 业务逻辑层 (19 个)
│   │   ├── mapper/                  # MyBatis Mapper 接口
│   │   ├── entity/                  # 数据库实体 (23 个)
│   │   ├── dto/                     # 请求数据传输对象
│   │   ├── vo/                      # 视图响应对象
│   │   ├── utils/                   # 工具类 (JWT, 文件存储等)
│   │   ├── endpoint/                # WebSocket 端点
│   │   ├── interceptor/             # 拦截器 (JWT 认证, WebSocket 认证)
│   │   └── exception/               # 自定义异常
│   ├── src/main/resources/
│   │   └── application.yml          # 主配置文件
│   ├── src/test/                    # 测试代码
│   └── pom.xml                      # Maven 依赖
│
├── tourist-checkin-frontend/         # Web 前端 (Vue 3 + Vite)
│   ├── src/
│   │   ├── api/                     # API 请求模块 (17 个)
│   │   ├── components/              # 公共组件 (13 个)
│   │   ├── views/                   # 页面视图 (23 个)
│   │   │   └── admin/               # 管理后台视图 (15 个)
│   │   ├── stores/                  # Pinia 状态管理 (7 个)
│   │   ├── composables/             # Vue Composition API 复用逻辑
│   │   ├── router/                  # 路由配置
│   │   ├── utils/                   # 工具函数 (日期, 图片压缩, WebSocket)
│   │   └── types/                   # TypeScript 类型定义
│   ├── .env.development             # 开发环境变量
│   ├── .env.production              # 生产环境变量
│   ├── vite.config.ts               # Vite 配置 (含 API 代理)
│   ├── tailwind.config.js           # Tailwind CSS 配置
│   └── package.json                 # NPM 依赖
│
├── tourist-checkin-miniprogram/      # 微信小程序
│   ├── pages/                       # 页面 (30 个页面)
│   │   ├── index/                   # 首页 (瀑布流打卡 Feed)
│   │   ├── explore/                 # 探索/关注页
│   │   ├── checkin/                 # 打卡发布
│   │   ├── checkin-detail/          # 打卡详情
│   │   ├── note-list/               # 游记列表
│   │   ├── note-create/             # 创建游记
│   │   ├── note-detail/             # 游记详情
│   │   ├── plan-list/               # 行程列表
│   │   ├── plan-create/             # 创建行程
│   │   ├── plan-detail/             # 行程详情
│   │   ├── profile/                 # 个人中心
│   │   ├── user-profile/            # 他人主页
│   │   ├── follow-list/             # 关注/粉丝列表
│   │   ├── notifications/           # 通知列表
│   │   ├── achievements/            # 成就墙
│   │   ├── points/                  # 积分历史
│   │   ├── topic-feed/              # 话题动态
│   │   ├── stats/                   # 数据统计
│   │   ├── merchants/               # 商家推荐列表
│   │   ├── merchant-detail/         # 商家详情
│   │   ├── search/                  # 搜索
│   │   ├── login/                   # 登录页
│   │   ├── forgot-password/         # 忘记密码
│   │   ├── share-poster/            # 分享海报生成
│   │   ├── shop-recommend/          # 美食推荐发布
│   │   ├── shop-recommend-list/     # 美食推荐列表
│   │   ├── notes-calendar/          # 游记日历视图
│   │   ├── hot-checkins/            # 热门打卡
│   │   └── collected-notes/         # 收藏游记
│   ├── components/                  # 公共组件
│   ├── custom-tab-bar/              # 自定义底部导航栏
│   ├── utils/                       # 工具函数 (API 封装等)
│   ├── assets/                      # 静态资源
│   ├── app.js                       # 小程序入口
│   ├── app.json                     # 小程序全局配置
│   └── app.wxss                     # 小程序全局样式
│
├── init_complete.sql                 # 完整数据库初始化脚本
├── MIGRATION_2026-06-05.sql          # 增量迁移脚本
└── PROJECT_REPORT.md                 # 本报告五、功能模块总览
Permalink: 
三、功能模块总览
功能模块
说明
前端
小程序
用户系统
注册/登录 (JWT + 微信)、个人资料、头像上传、忘记密码
✓
✓
打卡功能
基于地理位置的打卡、文字内容、多图上传
✓
✓
地点浏览
地点列表、分类筛选、高德地图展示
✓
✓
社交互动
点赞、评论、关注、通知推送 (WebSocket)
✓
✓
话题标签
#话题 创建与浏览、热门话题
✓
✓
成就系统
打卡里程碑达成成就徽章
✓
✓
积分系统
行为积分、积分流水、积分排行
✓
✓
游记功能
图文游记创建/编辑/浏览/收藏/日历视图
✓
✓
行程规划
多日行程规划、POI 添加、路线管理
✓
✓
商家推荐
商户入驻、位置标注、详情展示
✓
✓
美食推荐
用户自荐美食店铺、点赞互动
✓
✓
数据统计
打卡统计、图表可视化
✓
✓
搜索功能
用户/地点/打卡内容搜索
-
✓
分享海报
生成打卡分享海报 (含二维码)
-
✓
管理后台
用户/内容/举报/审核管理 (15 个子模块)
✓
-
内容审核
敏感词过滤 (DFA)、图片审核、举报机制
✓
✓
实时通知
WebSocket 推送 + 通知列表
✓
✓
热门推荐
热门打卡/热门游记/热门话题
✓
✓
