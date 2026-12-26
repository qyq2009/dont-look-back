# 别回头 · 夜班跑酷 — 宣传网站

《别回头 · 夜班跑酷》的静态宣传页，部署在 **GitHub Pages**（免费）。

- 网站地址：https://qyq2009.github.io/dont-look-back/
- 下载 Android APK：https://github.com/qyq2009/dont-look-back/releases/tag/v1.11.0
- 蓝奏云镜像（下载端免登录、不限速；提取码 `7zq2`）：https://wwaqq.lanzoum.com/imHUL4kthc2f
- 当前游戏版本：v1.11.0（Android 7.0+，约 55 MB）

## 这是什么

一个第一人称 3D 夜班无尽跑酷：

- B3 走廊与 B2 停尸间每 1000 米穿过一道钢闸门换场；
- 它会一直追在身后；按住回头能加分，但也会让它靠近；
- 镇静剂、肾上腺素、急救包三种道具；
- 移动障碍、连跳、在线排行榜、地图投稿与问题反馈；
- 开场 15 秒短片，配乐来自 Kevin MacLeod（CC BY 4.0）。

## 页面内容

- `index.html`：单文件主页（无外部依赖、无统计脚本、无广告脚本）
- `assets/hero.jpg` 等：开场短片静帧；`assets/teaser.mp4` 为压缩后的 15 秒开场短片
- `assets/og.jpg`：社交分享图（1200×630）
- `assets/qr.png`：下载区二维码
- `assets/favicon.png`：站点图标
- `robots.txt` / `sitemap.xml` / `.nojekyll`

画面素材来自《别回头》开场短片；游戏内使用实时生成的 3D 画面。完整制作说明和游戏本体不在本仓库中。

## 下载

Android APK 有两种下载方式：

- GitHub Release 附件（固定版本）：<https://github.com/qyq2009/dont-look-back/releases/tag/v1.11.0>
- 蓝奏云镜像（下载端免登录、不限速；提取码 `7zq2`）：<https://wwaqq.lanzoum.com/imHUL4kthc2f>

站点下载区同时提供 GitHub 与蓝奏云入口。更新 Release 附件时，如继续使用蓝奏云镜像，请重新上传 APK，并同步更新站点中的镜像链接与提取码。

## 许可与署名

- 开场短片与图像素材：《别回头》项目素材。
- 配乐：Kevin MacLeod（incompetech.com）— “Lightless Dawn”、“Mistake the Getaway”、“The House of Leaves”、“Ice Demon”，按 Creative Commons: By Attribution 4.0 License 使用。
- 其余画面、纹理、模型、关卡与音效由游戏代码实时生成。

游戏含惊悚、追逐、闪烁灯光与突然出现的画面，建议 16 岁以上；光敏性癫痫患者请谨慎游玩。

## 部署记录

- 平台：GitHub Pages（免费，公开仓库；需要 HTTPS 时自动开启）
- 仓库：https://github.com/qyq2009/dont-look-back
- 站点：https://qyq2009.github.io/dont-look-back/
- Pages 来源：`main` 分支，根目录 `/`，`.nojekyll` 关闭 Jekyll 处理
- 管理员账号：GitHub `qyq2009`
- APK：GitHub Release `v1.11.0` 附件 `dont-look-back-night-shift-run-v1.11.0.apk`
- 日常更新：把本目录的 `index.html`、`assets/`、`robots.txt`、`sitemap.xml` 推到 `main`，Pages 会自动重建；更新 APK 则新建 Release 或替换附件（版本号、站点按钮链接和蓝奏云镜像也要一起改）
- 本次站点首次上线：2026-12-25
- 2026-12-26：站点首屏、下载区、FAQ 与页脚加入蓝奏云镜像（提取码 `7zq2`）；GitHub Release 发布说明也同步加入镜像链接。
