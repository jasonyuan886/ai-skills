---
name: native-social-app-scheduling
description: |
  用手机端各平台的后台 App，把已经确认的视频做原生定时发布：TikTok Studio、Meta Business Suite（Facebook + Instagram Reel）、YouTube 主 App。
  适用场景：
  - 用户要求“用后台 APP 做定时发布”，不想再走旧的 ADB 点击脚本或 GeeLark RPA 任务
  - 屏幕里有 Scheduled 字样，但还要证明到底排了没有、有没有重复
  - 视频需要在平台服务器上排期，排完就能关掉按分钟计费的云手机
  核心：平台 App 里有原生 Schedule，排期是平台托管的；排期成功≠已经发布，到点后必须用平台事实核验。
  2026-12-26 FreshLock Video 001 四平台后台 App 实测（TikTok Studio / Meta Business Suite / YouTube App）。
---

# 原生后台 App 定时发布（TikTok Studio / Meta Business Suite / YouTube App）

适用对象：GeeLark US02 这一类已登录社媒账号的 Android 云手机。
本技能是 2026-12-25/26 实测 FreshLock Video 001 的流程和坑。第一次成功样本与截图：
`D:\DeepSeek\reports\freshlock-001-schedule-20261226\REPORT.md`

**实测状态（2026-12-26 03:36 北京时间复核完成）：TikTok、Facebook、Instagram Reel、YouTube Shorts 四处都从 Scheduled 变成已公开。**
到点后的证据：TikTok Studio Manage 首条显示 `10:24 AM`、2 views、无 Scheduled 徽标；Meta Content → Posts → Published 与 Reels → Published 顶部出现该视频；YouTube API 返回 `privacyStatus=public`、`publishedAt=2026-12-25T19:30:04Z`、uploadStatus=processed（视频 ID `rRZyuTtqVvE`）。排期只是上半程，到点验证这套流程真的是闭环。

## 0. 先决定走哪条路，只留一条

- 用户说“后台 APP / Studio 排期”，就用 TikTok Studio 独立 App、Meta Business Suite、YouTube 主 App 的 **Schedule** 功能。
- 旧的 ADB 直发脚本（`tiktok_adb_flow.py`）和 GeeLark RPA task 都可能和 App 排期造成重复。
  本次先试过 API 和 RPA，后改 App：API 初稿 `9ERD4QBwHso` 已删；RPA task `652112753686751475` 已取消（status=7）。
  **换路线前先取消/删除旧排期，或确认它没执行。**
- 原生排期由平台服务器托管，到点**不需要云手机开着**；GeeLark RPA 的 `scheduleAt` 只是预约执行任务，到点通常要云手机在点开机，别混为一谈。
- 最终视频、标题、描述、hashtags 必须提前确认；每个平台可以复制自己的 caption，不要把一个平台的文案无脑贴到所有平台。

## 1. 开始前：状态、时间、证据

1. 先用安全列表查询确认 US02：`geelark-api.mjs list` → `status=0` 才是运行中，`status=2` 已关机。
2. 开机可用 `geelark-cli phone start --ids <US02> --energy-saving-after-minutes 0`，等设备就绪后再 ADB connect + `glogin`。
   **不能因为它写了 0=disabled 就假设不会停**：本次实测手机仍会在一段长时间运行后自动关机/掉线。每个关键动作之间先看状态，别在没确认 `status=0` 时盲点。用完手动 `phone stop` 并复核 `status=2`。
3. 手机时区是 **America/Los_Angeles（12 月为 PST，UTC-8）**；页面写 `Local Time` 全是 PST，不是北京时间。
   北京时间 = PST + 16 小时。例：12/25 10:24 AM PST = 12/26 02:24 北京时间。
   设排期前在报告里写清 PST、UTC、北京时间三个值，防跨日错误。
4. 用截图确认账号和画面，不要把脚本的 `published_hint` 当平台事实。
5. 排期页面的 Scheduled 是“预约”，不是“已发布”。到点后按第 5 节核验。

## 2. TikTok Studio（独立 App，@freshlocksealer）

### 2.1 入口与登录
- 独立 App 包名 `com.ss.android.tt.creator`，GeeLark app store 搜 **TikTok Studio**（不是 TikTok 内置的 Studio 页面）。
  本次通过 GeeLark app store 安装 44.6.3；启动入口 splash 会进 MainActivity。
- 首次打开选 **Continue as freshlocksealer**。可能出现 `Verify identity`：可以选 Password 或邮箱验证码。登录后可以尝试保存登录态。
- 用户或另一个会话如果还在用 US02，先让出/核实，不要抢手机。
- 用 `am start -W -n com.ss.android.tt.creator/com.ss.android.ugc.aweme.splash.SplashActivity` 显式拉起，比 monkey 更稳。

### 2.2 发布路径
1. 底部 **Create** → 黑色 **Upload** → 允许照片/视频权限。
2. 选 **Videos** 分类 → 选 00:17 的最终视频（本次有多份同片副本，选任意同片；最上面那份是最新推的）→ 预览页右上 **Select** 勾选 → 底部 **Next**。
3. 这时进的是短视频编辑页（Add sound / Aa / filters…），右下的 **Next** 才能到文案/发布页。旧的 ADB 脚本缺这一步，容易误以为“找不到文案框”。
4. 点 `Add description...` → 输入完整 caption（标题 + 换行 + 正文 + 恰好 5 个 hashtags）。用 `social_adb_common.type_text` 这类按行输入的方式，输完 dump 回读确认。
5. hashtag 建议面板会盖住底部。点与最后一个 tag 精确一致的 `#KitchenTips` 建议项（点在文字中间，约 x=100；点 x=200 可能落空）；关闭后可以 `input keyevent 4` 收键盘。**不要连续按 back**，容易退回编辑页/丢草稿。
6. 下方点 **Schedule post** → 出现日期/时间轮。默认是“Today + 下一个整点”，本次可滑小时轮选 Today 11:08 或直接接受更晚时间。点粉色 **Done**。
   - 本次验收：回到详情页看到 `Schedule post` 右侧出现 `Dec 25, 10:24`（示例当时选择的时刻），才算时间已写入。
   - 若 Done 点了没反应，多半是时间还太近或轮还没选中；把时间往后滑再按 Done。
7. **关键：必须勾选 `I accept the Music Usage Confirmation` 左侧的小圆圈**。
   点文字会打开一个只有说明的页面（有返回键，勾不了）；要按屏幕最左的小圆圈（约 x=35, y=1221，以当时截图为准）。
   勾选后圆圈变粉，确认勾上再继续。
8. 点右下角粉色 **Post / Schedule**。成功后 App 会自己跳到 **Manage** 帖子列表。
9. 列表可能有缓存：**下拉刷新**；本次刷新后首条显示视频缩略图 + 标题 “Where does the extra marinade go? Not into the motor…” + 蓝色 **Scheduled** + `10:24 AM`，才算成功。截屏存证。

### 2.3 检查与坑
- 直接 TikTok App 的录制/发布页不是本路径；本次内部 ADB 流程在 Music Usage 弹窗处被卡，并没有发出去。`tiktok_adb_flow_dsh.py` 只是调试副本，不要当主路。
- 账号一旦验证成功，TikTok Studio App 会保存会话；下次可从 Create 直接开始。
- 时间/状态以 Studio Manage 刷新后的 Scheduled 为准，不信 toast/hint。
- 如果先选了发布页但未提交，手机停机/App 被杀可能丢状态；提交后才是服务器排期。

## 3. Meta Business Suite（Facebook Page + Instagram @freshlocksea）

包名 `com.facebook.pages.app`。本次主页看到 FreshLock（FB）和 @freshlocksea（IG）同时登录/绑定。

1. 打开 App → 底部 Home → 蓝色 **Create post** → 进入 New post；顶部默认选中 `FreshLock, freshlocksea` 两个身份。
2. 点 `Write something…` 输入共享 caption（本次用了 `captions.facebook` 版，5 hashtags、约 254 字）。打字后可能出现 hashtag 下拉；可以直接在键盘里按一次 back 收起键盘，再点 Next。（如需真正平台原生文案，可在 Review 页的 “Customize your Facebook reel → Edit caption” 微调。）
3. 点 **Photo/video** → 进入 Select media → 在 Gallery 大量截图中找本次的 00:17 视频（本次在相册右下格；点后出现蓝色 `1`）→ **Done**。
4. 会弹 `Instagram video posts will be shared as reels` → 点 **OK**。
5. 回到 New post → 底部蓝色 **Next** → 进入 **Review**。
6. 选 **Schedule for later** → 弹窗 `Schedule post` 显示 `Today 9:27 AM`（默认下一个可行时刻）和告示：有权限管理业务的人也能看到排期。
   - 可接受默认，也可根据需要调整日期/时间；本次接受默认 Today 9:27 AM PST。
   - 点弹窗的 **SCHEDULE** → 回到 Review，页面出现 `Scheduled for Today at 9:27 AM`，底部按钮从 Publish/灰色变蓝成 **Schedule**。
7. **再点底部蓝色的 Schedule**。成功提示 toast：**“Facebook post and Instagram reel scheduled.”**，随后会进 Planner。
8. 验证：
   - Home banner：`You have one scheduled post. It will be published today at 9:27 AM. See details`（可点击看详情）。
   - **Content → Posts → 状态选 Scheduled**：显示 Facebook 图标、缩略图、标题、Dec 25 2026 9:27 AM、`Scheduled`。
   - **Content → 顶部 Reels → 状态选 Scheduled**：显示 Instagram 图标、同一缩略图、Dec 25 缩略图 overlay。
   - 两个要分别看到，别只看 toast。Planner 列表可能刷新滞后；抓这两个列表作证据。
9. 坑：Planner 有 Google Play 评分弹窗，点 **Not now** 即可；`Schedule for later` 选后记得再点底部变蓝的 Schedule，不是点一次弹窗就结束。
10. 共享 caption 同时发 FB 和 IG；若后续需要差异文案，在 Review 用每个身份各自的 Edit caption，或分开发。

## 4. YouTube（YouTube 主 App，FreshLock Sealer）

### 4.1 入口选择
- `studio.youtube.com` 的 Chrome 登录要 Google 两步验证：本次密码已过，但要求 authenticator / 已登录 Pixel 7a 的 Tap Yes / 尾号••01短信验证码。没有验证码过不了；不要反复试密码。
- GeeLark app store 搜不到 YouTube Studio 独立 App（本次只看到 YouTube 主 App）。
- **YouTube 主 App 已登录 FreshLock Sealer（@FreshLocksealer），走主 App 的上传即可。**
- YouTube Data API 可作为**只读复核**（OAuth `social_api_youtube.get_credentials()` 有效）；但用户要求“后台 App”时，不要用 API 上传作最终交付。若之前误上传了 API 初稿，先 `videos().delete()` 删掉，再 App 上传，避免重复。

### 4.2 上传路径
1. 打开 YouTube 主 App → 底部中间的 **+** → 进入摄像界面，底部切到 **Video**（不要用默认的 Short 摄像）→ 自动进入 `Upload from gallery` / `Videos` 列表。
2. 选 00:17 的视频 → 进入裁剪页（Video 裁剪，不是 Shorts 裁剪），右下 **Next**。
   - 注意截图坐标系：Next 实际是白色圆角按钮中心，约 `(643,1305)`（当时 720×1440 截图）；点 1267 可能点在按钮上方没用。**用截图量按钮中心**，不要靠肉眼文字行猜。
3. 会进入 YouTube 的编辑页（Add sound / Aa / 滤镜，底部一个白色 Next 在约 `(535,1298)`）→ 点它 → 进入 **Add details**。
4. 点 `Caption your Short` → 输入标题（本次 33 字 `Where does the extra marinade go?`）。键盘收掉后可继续展开。
5. 点 **Show more** → `Add description` → 输入描述（本次 218 字含 5 hashtags）→ 返回 Add details。
6. 点 **Select audience** → 选 **No, it's not made for kids** → 返回。页面应显示 `Audience / No, it's not made for kids`。
7. 点 **Visibility**（当时显示 Public）→ 进 Set visibility → 展开 **Schedule** → 点日期框 → 日期选择器（默认 Dec 26 2026）→ 点 **25**（不是默认蓝圈 26）→ **OK** → 弹出时间输入框（默认 12:00 AM）。
8. 点时间输入框下方的键盘图标进入文本输入：设 **hour=11, minute=30, AM**。设法：先点 hour 字段→删掉原值→输入；键盘出现后对话框会上移，按新截图坐标点 minute。确认顶部蓝区显示 `11:30 AM` → 点 OK。
   - 回 Set visibility 应见 **`Dec 25, 2026, 11:30 AM Local Time`**。返回 Add details 后应见 **`Visibility • Scheduled / Dec 25, 2026, 11:30 AM`**。
9. 点黑色 **Upload Short**。随后到频道页面（本次自动到 FreshLock Sealer 的 Shorts 网格），目标缩略图应带 **Scheduled** 徽标。
10. **只读 API 复核**：用同一 OAuth 调 `youtube.videos().list(part='snippet,status', id=...)`，看到
    `privacyStatus=private`（排期中的正常私有状态）+ `publishAt=2026-12-25T19:30:00Z`（=11:30 PST / 北京 12-26 03:30）+ `uploadStatus=processed` + `madeForKids=false`。
    此时视频公开页还不可见是正常的，到点后才会 public。
- 本次最终 YouTube ID：`rRZyuTtqVvE`。别和已删除的 API 初稿 `9ERD4QBwHso` 搞混。

## 5. 到点后的成功核验（不能省）

1. 排期确认容易，**“排期”不是“发布成功”**。把每个平台的 PST/UTC/北京时间写进交接，等到时间过去再核对。
2. 到点后：
   - TikTok：US02 打开 TikTok Studio Manage / 个人主页第一格，或公开主页 `@freshlocksealer`。首条出现该视频即可。若没出现，不要直接重发，先在 Studio 的 Scheduled 列表看是否还在。
   - Facebook/Instagram：Meta Business Suite → Content → Posts → Published 看 FB；Reels → Published 看 IG；或手机端主页。若仍留在 Scheduled，检查是否到点/时区对错，再从详情页 Reschedule。
   - YouTube：`youtube.videos().list` 看是否已从 private 转 public、publishAt 到时；公开页/频道 Shorts、或 RSS 搜索标题。未到点前 `private` + `publishAt` 是预期。
3. 只有平台事实（真实主页/后台 Published 列表/API 状态）才算验证。`published_hint`、脚本 exit 0、toast 都不能作为已公开的证据（toast 只能证明排期受理）。
4. 若失败：保留证据，别重复排同片；先查状态/恢复。失败/未确认的平台在交接里标出。

## 6. 最小证据清单（每帖）

- 定时时间（Local + UTC + 北京）和账号名。
- Scheduled 列表截图（TikTok Studio Manage；Meta Posts+Reels；YouTube Shorts 网格）。
- 详情页截图（标题、audience、visibility/scheduled 时间）。
- YouTube API status 字段（只读）；Meta toast 和业务 suite banner。
- 到点后的 Published 证据或未成功截图。
- US02 最终 `status=2` 截图/列表输出，避免烧钱。

本次完整证据（排期阶段 + 到点实发）在：
`D:\DeepSeek\reports\freshlock-001-schedule-20261226\REPORT.md` + `evidence\`。
文件夹里 `tiktok-published.png`、`meta-facebook-published.png`、`meta-instagram-reels-published.png` 是到点后的实发截图。
