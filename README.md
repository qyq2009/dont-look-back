# 别回头 · 夜班跑酷 — 宣传网站

**NIGHTFALL** 品牌主页与《别回头 · 夜班跑酷》的宣传站，部署在 **GitHub Pages**，自定义域名 **nightfall.dpdns.org**（Altare 保留旧镜像）。

- 网站地址：https://nightfall.dpdns.org/
- 游戏官网：https://nightfall.dpdns.org/game/
- 最新公告：https://nightfall.dpdns.org/news/v1.14.0/
- Altare 站点：https://dont-look-back.go.altare.global/
- 下载 Android APK（当前主渠道）：https://dlb-online.go.altare.global/dlb-v1140.apk
- GitHub 备用下载：https://github.com/qyq2009/dont-look-back/releases/download/v1.14.0/dlb-v1140.apk
- 开发者文档（直接打开，无需先下载压缩包）：https://nightfall.dpdns.org/game/#developers
- 电脑网页版（浏览器直接玩）：https://nightfall.dpdns.org/play/
- 当前游戏版本：v1.14.0（Android 7.0+，约 65 MB；电脑网页版可在浏览器直接玩；支持 2–4 人联机竞速）

## 这是什么

一个第一人称 3D 夜班无尽跑酷：

- B3 走廊、B2 停尸间、B1 旧锅炉房、B4 废弃手术室每 500 米穿过一道钢闸门换场；
- 它会一直追在身后；按住回头能加分，但也会让它靠近；
- 镇静剂、肾上腺素、急救包三种道具；
- 移动障碍、连跳、在线排行榜、地图投稿与问题反馈；
- 自动/手动检查更新与公告（同版本下载链接、正文链接可点击）；
- 设置中导入 `.dlb` / `.json` 主题、地图、模组或组合包，创作者规则与提示词直接列在主页 `#developers`；
- 联机竞速（2–4 人、4 位房间码）、人机对局、好友 3D 虚影和创作工坊；
- 10 种玩法模式（v1.14.0）：无尽巡夜、限时冲刺、双倍速、镜像夜班、一击必杀、迷雾走廊、补给狂潮、失重走廊、永动冲刺、背水一战；
- 开场 15 秒短片，配乐来自 Kevin MacLeod（CC BY 4.0）。

## 页面内容

- `index.html`：NIGHTFALL 品牌主页（无外部依赖、无统计脚本、无广告脚本）；`game/index.html`：《别回头》官网
- `news/`：更新公告列表与 v1.14.0 公告详情页
- `assets/hero.jpg` 等：开场短片静帧；`assets/teaser.mp4` 为压缩后的 15 秒开场短片
- `assets/og.jpg`：社交分享图（1200×630）
- `assets/qr.png`：下载区二维码
- `assets/favicon.png`：站点图标
- `play/`：电脑网页版（浏览器直接玩）的构建文件与资源
- `developers/`：完整开发者文档与四份可导入示例（主页 `#developers` 直接展示核心规则和提示词）
- `robots.txt` / `sitemap.xml` / `.nojekyll`

画面素材来自《别回头》开场短片；游戏内使用实时生成的 3D 画面。完整游戏源码与制作说明不在本仓库中，`play/` 是编译后的网页版。

## 下载

Android APK（v1.14.0，正式签名，可直接覆盖 v1.12.10）：

- 直链（联机服务同域，当前主渠道）：<https://dlb-online.go.altare.global/dlb-v1140.apk>
- GitHub Release：<https://github.com/qyq2009/dont-look-back/releases/tag/v1.14.0>
- GitHub 固定版本附件：<https://github.com/qyq2009/dont-look-back/releases/download/v1.14.0/dlb-v1140.apk>
- 蓝奏云：账号激活后补充新链接与提取码
- 文件大小 65,312,393 字节（约 63 MB），SHA-256 `316e0eca71413abe1748fdb674160a3c693c4f78698240d4493d3c861a0f8208`

更新 Release 或蓝奏云附件时请同步修改页面、README 与下载区中的版本号、链接、提取码、附件文件名和哈希。

## 电脑网页版

电脑浏览器直接打开：<https://nightfall.dpdns.org/play/>

- 免安装，推荐使用 Chrome / Edge；手机版和网页版共用同一个邮箱账号。
- 键盘：A / D 换道，空格或 W 起跳，S 或 ↓ 滑铲，Q 按住回头，P 暂停。
- 与 Android APK 共用 Bmob 在线排行榜，登录后成绩会自动提交；可联机竞速与逛创作工坊。
- `play/index.html` 来自游戏项目的网页构建；页面使用 `intro.mp4`、`tip.png`、`map_style_b2.svg`、`map_style_b3.jpg`、`map_style_b4.svg`，以及 `music_b0.mp3`、`music_b2.mp3`、`music_b3.mp3`、`music_b4.mp3`、`music_run.mp3`、`music_title.mp3`。更新游戏版本时需要一并替换。

## 许可与署名

- 开场短片与图像素材：《别回头》项目素材。
- 配乐：Kevin MacLeod（incompetech.com）— “Lightless Dawn”、“Mistake the Getaway”、“The House of Leaves”、“Ice Demon”，按 Creative Commons: By Attribution 4.0 License 使用。
- 其余画面、纹理、模型、关卡与音效由游戏代码实时生成。

游戏含惊悚、追逐、闪烁灯光与突然出现的画面，建议 16 岁以上；光敏性癫痫患者请谨慎游玩。

## 部署记录

- 平台：GitHub Pages（免费，公开仓库；需要 HTTPS 时自动开启）
- Altare：`qyq2009/dont-look-back` 的 `main` 分支，静态站点，push 自动部署；`serve.json` 禁用 cleanUrls，网页版入口直接使用 `/play/index.html`。Altare 的 `serve -s` 会把目录入口回退到主页，因此根页面的内联脚本会把旧的 `/play/` 入口转到 `/play/index.html`。
- 仓库：https://github.com/qyq2009/dont-look-back
- 站点：https://nightfall.dpdns.org/（旧地址 https://qyq2009.github.io/dont-look-back/ 自动跳转）
- Pages 来源：`main` 分支，根目录 `/`，`.nojekyll` 关闭 Jekyll 处理
- 管理员账号：GitHub `qyq2009`
- APK：直链为主，GitHub Release `v1.14.0` 附件 `dlb-v1140.apk` 为备用。
- 日常更新：把本目录的 `index.html`、`README.md`、`assets/`、`play/`、`developers/`、`robots.txt`、`sitemap.xml` 推到 `main`，Pages 会自动重建；更新 APK 则新建 Release 或替换附件（版本号与站点按钮链接也要一起改）
- 本次站点首次上线：2026-12-25
- 2026-12-26：站点首屏、下载区、FAQ 与页脚加入蓝奏云镜像（提取码 `7zq2`）；GitHub Release 发布说明也同步加入镜像链接。
- 2026-12-26：新增电脑网页版 `/play/`（同一份 Web 构建与资源），入口加入导航、首屏、下载区、FAQ 与页脚；网页版与安卓版共用在线排行榜。
- 2026-12-26：更新到 v1.12.0，加入 B1 旧锅炉房（B3 → B2 → B1 循环）、标题页公告与更新按钮；PC 网页版同步替换为 v1.12.0，新增公告 FAQ 和下载区提示；蓝奏云镜像重新上传（新链接提取码 `3czb`）。
- 2026-12-26：更新到 v1.12.1，修复反馈：排行榜按账号去重、只显示每人最佳；压低 B1 旧锅炉房地板高光/锅炉点光并轻微收敛整体地板反光。同步替换 APK、PC 网页版和宣传站下载链接；蓝奏云镜像新链接提取码 `hwfu`。
- 2026-12-26：更新到 v1.12.2，公告正文里的 http(s) 链接自动变成可点击链接（Android 系统浏览器 / 网页版新标签页）；FAQ 同步说明；蓝奏云镜像新链接提取码 `eqck`。
- 2026-12-26：更新到 v1.12.3，标题页「起始场景」改成聚光卡片轮播（参考夏夏 AI 灵感动效库第 23 期「聚光人像轮播」的交互），三张场景卡用游戏自己的程序化纹理绘制；点侧卡 / 圆点 / 左右拖动 / ← → 键切换，选择会记住；标题页排版避开顶部按钮。蓝奏云镜像新链接提取码 `5vvm`。
- 2026-12-26：更新到 v1.12.4，开始按钮换成胶囊按钮并加入黑洞过渡（按钮收缩 → 黑洞、吸积盘、旋入粒子 → 约 0.65 秒后进入走廊），新增独立音效；操作说明同步补充。蓝奏云镜像新链接提取码 `5prn`。
- 2026-12-26：更新到 v1.12.5，新增启动片头「光标烟花聚字」：18 枚彩色指针、粒子聚成「别回头」标题、眼睛圆标与朱红小十字落款，约 2 秒后淡出进入标题/登录；新增启动音效。蓝奏云镜像新链接提取码 `eqjm`。
- 2026-12-27：更新到 v1.12.8，画面对比度调整（B2 停尸间提亮、障碍更醒目、地面反光收敛），WebView 渲染优化（强制硬件加速/渲染进程优先级/关闭安全浏览与 Cookie），启动动画加速约 1.25 倍。APK 为加固后版本；蓝奏云镜像已更新为 v1.12.8（提取码 `eqjm`）。
- 2026-12-26：更新到 v1.12.6，新增 B4 废弃手术室（冷绿瓷砖、频闪无影灯、手术帘、血袋箱），每 500 m 换场（B3→B2→B1→B4 循环），标题页可直接选 B4 开局；启动动画整体加速约 1.25 倍；新增按钮按压反馈（金尘/音效/安卓震动）与隐藏层 B0 · 镜廊；结算页方向揭幕。APK 为加固后版本；蓝奏云镜像已更新为 v1.12.8（提取码 `eqjm`）。
- 2026-12-27：发布 v1.12.10。新增设置内文件导入（`.dlb` / `.json` 自动识别主题、地图、模组与组合包，确认后应用；安卓通过系统文件选择器读取 UTF-8，最多 32KB），地图行布局、雾色浓度、模组倍率和主题配色；含地图或模组的配置按练习模式不计正式成绩。新增自动/手动版本检查、同版本下载链接筛选与登录失效后的补传；宣传主页加入完整开发者文档、AI 提示词与四份示例，网页版和 APK 同步更新。
- 2026-12-31：官网和发布说明首选蓝奏云（提取码 `938t`），GitHub 备用。两个渠道下载的 v1.12.10 安装包已核验，SHA-256 一致。
- 2027-01-01：更新到 v1.14.0（10 种玩法模式、2–4 人联机竞速、人机对局、好友虚影、创作工坊、发布包加固），同步新网页版与开发者文档；GitHub Release `v1.14.0` 已补充附件 `dlb-v1140.apk`（SHA-256 已核验）。蓝奏云尚未更新。
- 2027-01-01：官网新增公开公告板 `/news/` 与 v1.14.0 公告详情页 `/news/v1.14.0/`，主页、游戏官网与页脚加入入口。
