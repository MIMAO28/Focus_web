# FOCUS! 学习专注

一个按学习项目统计专注时长的 Web 应用：番茄钟、正计时、项目归档、数据分析、自习室、环境音与主题系统。

- 在线地址：<https://mimao28.github.io/Focus_web/>（GitHub Pages + Supabase）
- 代码托管：GitHub `MIMAO28/Focus_web` · Gitee `MIMAO28/shengchengshirengongzhineng`（本仓库为同步镜像）
- 课程：《生成式人工智能应用基础二》课程项目（2026-11-15 ～ 2026-11-29）
- 版本状态：功能开发在 `f06a007` 冻结，后续不再更新功能，仅保留此版本的完整说明与记录

## 一、项目简介

普通番茄钟不区分学习项目、不累计账号数据，倒计时与正计时也彼此割裂。FOCUS! 把「选项目 → 计时 → 按项目累计 → 看统计」做成一条闭环，并补上自习室、环境音、悬浮计时等陪伴型功能。

- 面向用户：需要按科目/项目统计学习时长的学生与自学者
- 目标：让每一分钟专注都能落到具体项目上，并能回看趋势
- 形态：纯前端单页应用 + 可选的三种数据后端（云端 / 浏览器本地 / 本机服务端）

## 二、功能总览

### 账号与资料

| 功能 | 说明 |
|---|---|
| 邮箱注册 | Supabase Auth；必须点邮件里的验证链接后才能登录，可重新发送验证邮件 |
| 登录 / 退出 | 会话持久化；登录后进入应用，退出回到登录页 |
| 个人资料 | 昵称（2–20 字）、简介、每日目标、默认专注时长 |
| 头像 | 12 个 emoji，或上传自己的照片（前端裁成 192×192 JPEG） |
| 数据隔离 | 每个账号只能读写自己的项目与记录（Postgres RLS） |

### 计时

| 功能 | 说明 |
|---|---|
| 倒计时 | 25 / 45 / 60 分预设，支持自定义 1–600 分钟，进度条，归零自动保存 |
| 正计时 | 自由计时，结束后手动保存 |
| 操作 | 开始 / 暂停 / 继续 / 重置；快捷键 `空格` 开始暂停、`R` 重置 |
| 续接 | 刷新或重开页面继续计时；切换页面不中断 |
| 绑定项目 | 计时开始时绑定项目，中途切换需先结束并保存当前记录 |
| 全屏专注 | 只显示主题配色的时间，退出登录自动收起 |
| 桌面悬浮窗 | Document Picture-in-Picture 小窗，切到其他软件也能看到并操作 |

### 项目与待办

| 功能 | 说明 |
|---|---|
| 项目 | 新建（6 色可选）、改名、归档（保留记录）、恢复、彻底删除（二次确认） |
| 项目详情 | 总时长、今天/本周/次数/占比、近 7 天柱状图、最近 10 条记录 |
| 项目选择器 | 自制下拉浮层，色点 + 当前项标记，替换原生 select |
| 待办 | 独立页面、卡片网格、勾选完成、重要标记、按账号本地保存 |

### 统计

| 功能 | 说明 |
|---|---|
| 汇总 | 今天 / 本周 / 累计 / 次数 |
| 近 7 天 | 每天分钟数柱状图，今天高亮，悬停显示数值 |
| 当天占比 | 各项目横条占比，按分钟降序 |
| 连续打卡 | streak 天数，今天无记录则从昨天倒推 |
| 热力图 | 近 8 周 56 格，5 档颜色，历史不足留空 |
| 最近记录 | 最多 1000 条，按时间倒序 |

### 专注体验

| 功能 | 说明 |
|---|---|
| 环境音 | 15 个 CC0 音源，按底噪/场景/细节三层分组，独立音量 + 总音量 |
| 混音预设 | 5 套内置（雨天咖啡馆、深夜图书馆、森林自习、壁炉夜读、海边放空）+ 自定义预设 |
| 自动播放 | 勾选后开始计时自动播放，切换页面音频不中断 |
| 自习室 | 6 位邀请码创建/加入，Realtime Presence 显示成员状态、项目与时长 |
| 主题 | 25 套配色（ColorHunt 24 套 + 经典 FOCUS），亮/暗模式，偏好持久化 |
| 反馈 | 页脚右上角入口，站内表单经 FormSubmit 发送到站长邮箱 |

### 登录页

左侧为 Rive 互动插画海报：角色会跟随鼠标转头，点击任意位置投出一颗爱心飞进杯子；画面按当前主题统一调色，支持高分屏 2x 渲染。运行时资源（约 2MB 的 wasm）使用 Cache Storage 按构建版本持久缓存，二次访问几乎立即开始播放。

## 三、技术架构

### 一套前端，三种后端

前端只调用统一的 `/api/*` 接口，`api()` 按以下优先级自动选择实现：

1. `cloud-api.js` —— Supabase（线上版）：Auth + PostgREST 两张表 + Storage 头像桶 + Realtime Presence
2. `local-api.js` —— localStorage（纯静态兜底）：接口形状与服务端一致
3. FastAPI（`app/`）—— 本机/自建服务器：SQLite + Cookie 会话

### 目录结构

```
app/
  main.py              FastAPI 路由与接口
  db.py                SQLite 建表与统计查询
  auth.py              PBKDF2 密码哈希与会话令牌
  static/
    index.html         单页结构（登录页 + 计时/待办/统计/自习室/资料/环境音/反馈）
    styles.css         全部样式与主题变量
    app.js             前端主逻辑：登录、计时、项目、统计、待办、环境音、反馈
    theme.js           25 套配色 token 推导、亮暗模式、对比度校验
    room.js            自习室（Supabase Realtime Presence）
    auth-scene.js      登录页 Rive 插画（缓存加载、DPR、爱心跟随与飞行）
    character/         rive.js / rive.wasm / crispe-scene.riv / 静态图与墙面补丁
    audio/             15 个 CC0 环境音
deploy/
  build_pages.py       由 app/static 生成 site/，注入版本号，切换云端/本地
  static/cloud-api.js  Supabase 版接口实现（含本地快照缓存与请求去重）
  static/local-api.js  localStorage 版接口实现
  supabase/schema.sql  建表 + 索引 + 行级权限
  supabase/avatars.sql 头像存储桶 + 访问策略
  cloud-config.json    Supabase URL 与 publishable key（公开可见）
  pythonanywhere_wsgi.py  ASGI→WSGI 适配入口
.github/workflows/pages.yml   构建与发布（含部署失败重试）
docs/dev-log.md        脱敏开发日志
COURSEWORK.md          人机协作与过程记录规则
```

## 四、本地运行

### 1. 服务端版（FastAPI + SQLite）

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

打开 <http://127.0.0.1:8000>，注册邮箱账号即可使用；数据保存在 `data/focus.db`（已 gitignore）。

### 2. 纯静态版（浏览器本地数据）

```bash
python deploy/build_pages.py            # 生成 site/
python -m http.server 8021 --directory site
```

打开 <http://127.0.0.1:8021>；账号与数据存在当前浏览器（localStorage）。

> 构建时若 `deploy/cloud-config.json` 存在，会生成连接 Supabase 的云端版；不存在则生成 localStorage 版。`site/` 被本地服务占用时重新构建会失败，先停掉服务。

## 五、部署

### GitHub Pages（线上版）

- 仓库 push 到 `master` 后由 `.github/workflows/pages.yml` 自动构建并发布
- 构建脚本按提交 SHA 给 CSS / JS / 图片 / 插画资源注入 `?v=`，避免浏览器缓存旧文件
- 针对 Pages 间歇性的 `Deployment failed, try again later.`，工作流内置 30 秒 / 60 秒两次重试

### Supabase 配置

1. 新建项目，在 SQL Editor 执行 `deploy/supabase/schema.sql`（建表 + RLS）与 `deploy/supabase/avatars.sql`（头像桶）
2. Authentication → URL Configuration：Site URL 设为线上地址，Redirect URLs 添加同域通配
3. 把项目 URL 与 publishable key 写入 `deploy/cloud-config.json`
4. 重新构建发布；未配置时自动退回 localStorage 版

### Gitee 镜像

代码同时推送到 Gitee 仓库 `shengchengshirengongzhineng`，内容与 GitHub 一致；Gitee 仅作备份与课程提交，不参与线上发布。

### 服务端部署（可选）

`app/` 版本可部署到 PythonAnywhere（免费版即可）或云主机 + Nginx，步骤见 `deploy/pythonanywhere_wsgi.py` 与历史 README 说明；HTTPS 下需设置 `FOCUS_SECURE_COOKIE=1`。

## 六、数据与安全

- 密码：PBKDF2-SHA256 加盐（服务端 20 万次、静态版 15 万次），不存明文
- 会话：服务端 30 天 Cookie（HTTPS 带 `Secure`）；云端使用 Supabase JWT + refresh token
- 权限：Postgres RLS 限制 `auth.uid() = user_id`；头像桶路径限定本人 uid
- 渲染：所有用户内容使用 `textContent`，避免 XSS
- 仓库：只包含源码、配置示例与脱敏日志；不含任何密钥、真实 `.env`、私人截图与过程记录
- `deploy/cloud-config.json` 中的 publishable key 为 Supabase 设计上可公开的客户端密钥，数据安全依赖 RLS

## 七、开发过程

开发按轮次（P01、P02…）推进，每轮记录目标、用户指令原文、实际操作、测试结果、问题与提交号：

- 脱敏开发日志：`docs/dev-log.md`（P01–P49）
- 协作与记录规则：`COURSEWORK.md`
- 完整过程记录（含逐轮提示词原文、截图编号）：保存在本机 Word 与 `课程记录/`，不进入仓库
- 提交信息统一带轮次编号，可在 `git log` 中按 P 编号检索

主要阶段：

| 阶段 | 轮次 | 内容 |
|---|---|---|
| 立项与规则 | P01–P05 | 仓库基线、过程记录规则、选题调整 |
| 基础版 | P06 | FastAPI + SQLite + 原生前端，账户/项目/计时/统计 |
| 公网化 | P09–P15 | GitHub Pages 静态版、local-api、Supabase 同步、邮箱验证 |
| 视觉重构 | P23–P28 | Growth Haus 风格、25 套主题与暗色模式 |
| 核心体验 | P29–P36 | 数据分析、热力图、全屏、项目归档、待办、站内弹窗 |
| 多窗口与多人 | P37–P42 | 悬浮窗、项目选择器、自习室、资料页、头像上传 |
| 环境音与反馈 | P43–P47 | 15 音源混音、响度标准化、增删弹窗、意见反馈 |
| 首页尝试与回退 | P48–P49 | 求星场景实验，评估后整体回退 |
| 登录页与性能 | P49 之后 | Rive 插画海报、主题适配、去掉杯身爱心、登录与动画启动提速 |

## 八、已知限制

- 首次访问需下载约 2MB 的 Rive 运行时（之后走浏览器缓存，几乎秒开）
- 刷新页面会重置「正在计时」的读数，已保存记录不受影响
- 自习室依赖 Supabase Realtime，邀请码仅在有人在线时有效
- 环境音为随站点部署的音频文件，未做流式播放
- 反馈通道依赖 FormSubmit 激活状态，失败时提供 mailto 兜底
- 未做 CSRF 防护与请求限流，定位为课程作业与个人使用

## 九、素材与许可

- 登录页 Rive 场景：Crispe / Chris Phillips《Begging for Likes on Instagram》，CC BY 4.0（来源与许可见 `app/static/character/rive-LICENSE.txt` 与源码注释）
- 配色参考：ColorHunt 热门调色板
- 环境音：Freesound CC0 预览音源，经 ffmpeg 统一响度与滤波后使用
- 字体：Changa One / Instrument Serif / Inter / ZCOOL QingKe HuangYou 等（在线字体，网络不可达时回退系统字体）
