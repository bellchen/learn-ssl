# 🔒 腾讯云SSL证书学习站

> 100个核心知识点，掌握腾讯云SSL证书的完整技术体系

## 简介

腾讯云SSL证书学习站是一个交互式知识学习网站，基于腾讯云SSL证书产品体系，系统梳理了 **100个核心知识点**。从加密原理到证书部署，帮助你系统学习 SSL/TLS 证书全生命周期管理能力。

## 功能特性

- **📖 系统学习** — 100个知识点按14大技术方向分类
- **🃏 闪卡复习** — 卡片式记忆法，高效巩固所学
- **📑 知识索引** — 按主题浏览，快速定位知识点
- **📊 学习进度** — 追踪学习状态，掌握学习节奏
- **📱 PWA支持** — 支持离线访问，随时随地学习

## 知识覆盖

涵盖 **14大技术方向**：SSL/TLS基础原理、CA与证书链、证书类型与域名类型、证书品牌选择、证书申请审核、多种服务器部署、国密标准证书、证书管理续期、自动化托管、计费价格、常见排错、安全最佳实践、行业合规、腾讯云生态集成。

## 技术栈

- 纯前端实现（HTML + CSS + JavaScript）
- ES6 模块化架构
- PWA（Service Worker + Manifest）
- 响应式设计，适配移动端

## 快速开始

```bash
# 克隆项目
git clone https://github.com/bellchen/learn-ssl.git

# 使用任意静态服务器启动
cd learn-ssl
npx serve .
```

## 项目结构

```
learn-ssl/
├── index.html          # 首页
├── learn.html          # 学习页
├── flashcard.html      # 闪卡复习页
├── roots.html          # 知识索引页
├── root-detail.html    # 索引详情页
├── progress.html       # 学习进度页
├── css/
│   └── minimal.css     # 样式文件
├── js/
│   ├── siteConfig.js   # 站点配置
│   ├── storage.js      # 本地存储管理
│   ├── wordData.js     # 数据入口
│   └── wordData_part*.js  # 知识点数据（4个分片）
├── manifest.json       # PWA配置
└── sw.js               # Service Worker
```

## 许可证

MIT
