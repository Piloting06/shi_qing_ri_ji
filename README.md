<p align="center">
  <img src="docs/images/app-icon.png" width="104" alt="拾晴日记" />
</p>

<h1 align="center">拾晴日记</h1>

<p align="center">简体中文 | <a href="README.en.md">English</a></p>

<p align="center">天气加心情。写下来，发给 Ta。</p>

「天气 × 心情」的手账日记 App。记下每一条心情时，当时的天气会一起被记住；每一天都是一张笺——节气、题跋、天色，随真实的天气变化。

**v2.21.0** ｜ Android（iOS 工程就绪）｜ Flutter + Node.js

<img src="docs/images/cards-4.jpg" width="760" alt="拾晴日记的心情卡片：同一条日记印在素笺、藕汤断、磯青、乌金四种纸上" />

<p align="center"><sub>心情卡片 · 笺谱风格（开发分支预览，尚未发布）</sub></p>

## 界面：笺谱

- **宣纸与笺谱**：宣纸纹理、装裱层级（裱绫 / 笺 / 毛边叠纸）；笺头画用木版套色，刷痕、错版、断续勾线都保留，题跋配古诗与节气
- **动态天色**：6 种天况 × 4 个时辰共 24 套水墨天，是首页与天气详情的底；云会漂、雨会落、雪会飘，只重绘雨雪层
- **刻石印与字体**：朱文 / 白文，带崩口与斑驳；界面宋体、内容楷体，展示用朱雀仿宋
- **自绘图标**：258 处 Material 图标全部换成自绘线性图标，转圈、下拉刷新、Toast、对话框一并主题化
- **主题**：素笺 / 磁青

## 记录

- 心情是国画颜料的八色，配标签与正文；在朱丝栏信笺上落笔，盖印保存
- 首页「今日笺」列出今天每一笔，「本周」颜料格看一周分布
- 那年今日：往年同一天写下的心情
- 素笺 · 故事：长文写作，按节气分章
- 时光胶囊：写给未来，到期本地通知 + 邮件提醒

## 天气与定位

- 首页与天气详情共用同一幅天色；「接下来 / 此刻」是逐时的细线列表
- 定位链：本地缓存 → GPS → IP 定位（服务端透传真实客户端 IP）→ 默认城市
- Open-Meteo 三天预报，服务端聚合缓存；每条心情写入时快照天气码

## 卡片

- 12 套卡片模板：经典笔记（晨光 / 夜航 / 薄荷 / 绯霞）、晴收集、胶片、车票、火焰、周历、节气、贴纸、极简
- 晴收集随当天真实天气换肤；心晴签按「天气 × 心情 × 历史」生成，每张卡都不重样
- 卡片册留存做过的每一张；1:1 与竖版导出，分享文案预填
- 笺谱风格的新模板（四种纸色，以及册页、折扇、信封、节气、周历）正在开发分支上重做

<img src="docs/images/cards-more.jpg" width="600" alt="笺谱风格的卡片：册页、折扇、信封、节气、周历" />

<p align="center"><sub>开发分支上的新模板：册页、折扇、信封、节气、周历</sub></p>

## 城迹与友人

- 城迹：地名笺配城名白文印，心晴榜竖排张榜——哪座城今天心情如何，只写数据
- 好友：加好友，授权 7 天内可见彼此心情；树洞匿名留言，敏感词过滤

## 技术栈

| 层 | 技术 |
|---|---|
| 客户端 | Flutter 3.x / Dart，Provider 状态管理 |
| 视觉 | 全部自绘：天色、笺头画、刻石印、线性图标；宋体 / 楷体 / 朱雀仿宋子集 |
| 服务端 | Node.js / Express 5，JWT 鉴权、Helmet、rate-limit、CORS 白名单 |
| 数据库 | SQLite（sql.js）——防抖合并落盘 + 原子 rename，每日双目录自动备份（保留 14 份） |
| 天气与定位 | Open-Meteo；geolocator + IP 定位（X-Forwarded-For 透传） |
| 通知与邮件 | flutter_local_notifications + timezone（精准闹钟降级策略）；Resend |

## 项目结构

```text
lib/
  api/          # API 客户端（按域拆分模块）
  data/         # 题跋古诗、城市数据
  models/
  pages/        # 首页 / 心情 / 天气详情 / 城迹 / 故事 / 胶囊 / 树洞 / 好友 / 卡片册…
  services/     # 本地通知、心情写入队列、故事存储
  stores/       # Provider 状态
  theme/        # 色板、字体、装饰、纸纹、手绘
  utils/        # 心情洞察、心晴签、节气、故事分章、时间解析、天气码
  widgets/      # 天色、笺头画、刻石印；xq/ 组件库与自绘图标；mood_card/ 卡片模板
server/
  routes/       # Express 路由（auth/mood/city/friends/capsule/treehole…）
  middleware/   # 鉴权（用户 / 运营后台）
  db.js         # SQLite：防抖原子落盘 + 每日双备份
  scripts/      # restore.js 一键恢复（恢复前自动留底）
  admin/        # 运营后台静态页
docs/           # 5 篇架构决策记录（ADR）、范围与状态
test/           # 单元与回归测试
sqrj-landing/   # 官网落地页（Next.js 静态导出）
```

## 开始

```bash
# 客户端
flutter pub get
flutter analyze   # 应为 0 issue
flutter test      # 单元与回归测试
flutter run

# 构建
flutter build apk --release --target-platform android-arm64

# 后端
cd server && npm install && node index.js   # 端口 3001
```

### 部署要点

- nginx 反代需透传 `X-Forwarded-For` / `X-Real-IP`（IP 定位与限流依赖）
- Express 需 `app.set('trust proxy', 1)`（已内置）
- 数据库备份目录：`server/backups/` + `DB_BACKUP_DIR_EXTERNAL`（默认 `/root/db_backup`）

## 隐私原则

> 你的情绪数据只属于你自己。

- 心情/天气数据存于自有服务器，不接入任何第三方分析 SDK
- 好友查看心情需显式授权，授权 7 天自动过期
- 树洞/城墙留言匿名，敏感词过滤
- 卡片册仅存本地设备

## 质量基线

- `flutter analyze`：0 issue
- `flutter test`：34 项全过，覆盖天色逻辑、24 套天色与素笺 / 磁青色板的对比度、题跋选句、模板组件守卫、服务端时间解析、版本号一致性
- 服务端 API：隔离实例 36 项链路验证通过

## 版本里程碑

| 版本 | 里程碑 |
|---|---|
| v2.5 | 数据库安全落盘 + 每日双备份 + 限流/CORS 修复 |
| v2.6–2.8 | 卡片模板工厂（4→12 套）+ 天气联动 + 二维码拉新 |
| v2.9–2.9.3 | 首页/天气大卡/心情页 UI 改版 + 本周小结 |
| v2.10 | 卡片册 + 心晴签（内容差异化） |
| v2.11 | 那年今日 |
| v2.12 | 城迹·城市心晴榜 + 心情关联城市/天气 |
| v2.13 | 胶囊通知加固（Android 14+）+ 主题过渡 |
| v2.14 | 素笺默认主题 Token 层；客户端 IP 定位链升级（国内城市级优先） |
| v2.15 | 素笺 · 故事：长文写作 + 节气章节引擎；故事制卡 |
| v2.16 | 整体视觉重做 |
| v2.17 | Xq 组件库与自绘线性图标；字号 Token 七级收敛；回归测试与对比度断言 |
| v2.18 | 全 App 接入天色与暖色 |
| v2.19 | 层级与动态天色 |
| v2.20–2.21 | 笺谱：宣纸纹理、木版套色笺头画、刻石印，全量铺开 |

## 许可

个人作品，暂不开源许可。联系：[Piloting06](https://github.com/Piloting06)
