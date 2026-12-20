# Sky Courier — Ring Run

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/landzc/sky-courier-ring-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/landzc/sky-courier-ring-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

原创飞行游戏：驾驶邮政小飞机穿过山谷上空的金色光环送信。单文件、离线可玩、无任何网络请求与外部素材，美术与音效均为代码原创绘制/合成。

## 怎么玩

- 打开 `game/index.html`（桌面 Chrome 直接打开即可，无需服务器）。
- 操作：方向键 / WASD 转向爬升俯冲；鼠标拖动或触摸拖动也可操控；Shift 加速，P 暂停，M 静音，R 重开，Enter 开始/再来一局。
- 规则：120 秒一班次，穿环得分（越接近环心分越高，连穿有 combo 加成）；漏环扣机体 7 点，撞鸟扣 11 点，贴地飞行持续掉血；每穿 8 环升一级——环变小、风变强、速度提升，机体修复 8 点。时间到或机体归零结算并评级（S/A/B/C/D）。
- 画面：追尾视角，飞机在画面内（机翼航行灯闪烁、座舱仪表辉光、邮包挂载）；可辨认地形（雪山、河流、村庄、农田、带灯光的跑道）；HUD 显示高度、速度、航向带、机体、风力、分数、连击、等级与倒计时。
- 截图摆拍：`game/index.html?demo=1` 为自动驾驶演示模式，打开即自动穿环，方便截取飞行中画面。

## 官方规则核对（2026-12-20 上午核对官网与 requirements 接口）

- 比赛：Make the best flight game，https://make.fun/bounty/best-flight-game-20261219-1200
- 截止：2026-12-20 12:00 UTC = **北京时间今晚 20:00**。
- 奖金：共 $100 USDC，50 个名额（第 1 名 $20，第 2 名 $11，第 3 名 $7，第 4 名 $5，第 5 名 $3，6–14 名各 $2，15–50 名各 $1），已锁入 Solana 托管账户；获奖后从托管领取到自己的 Solana 钱包（USDC）。
- **报名费：$0**。官方 requirements 中 `entry_fee` 为空、报名费检查不适用于本赛。
- 提交形式（比单文件复杂，务必看清）：
  1. 公开 GitHub 仓库（自己账号、比赛开始后创建、OSI 许可证如 MIT），或 source bundle；仓库根目录需 `main.ts`（Node 22 运行，Node ≥22.18）。
  2. `vendor/makefun-game.ts`：从官方 kit 的 starter 原样复制、不得改动，`main.ts` 用它生成 dossier。
  3. `game/`：静态文件，`game/index.html` 在桌面 Chrome 打开能玩（本作品已满足：单文件 21KB，零外部引用）。
  4. `screenshots/`：3–4 张游戏真实运行截图。
  5. 构建本作品的 AI 编程会话记录 bundle（用 kit 的 CLI 打包；会话时间须在比赛开始后）。
  6. 提交需 make.fun 账号 + Solana 钱包签名；每账号每天最多 10 次、总共 20 次，截止前最后一次提交为最终作品。
- 原创与离线：须原创想法/美术/音效/名称，静态文件、无网络请求、键盘+鼠标可玩——本作品按此设计。

## 当前状态与自测

- 已完成：`game/index.html` 完整可玩（开始/暂停/结束/重开、计分连击、难度递进、键盘+鼠标+触摸、音效开关）。
- 自测两遍通过（Node 无头模拟完整一局 7201 帧 + 重开 + 菜单/游戏画面渲染调用）：无语法错误、无外部 URL/素材引用、穿环计分升级结算全跑通。2026-12-20 中午补齐：官方 kit 已下载核对（kit.json 与官网 API 哈希一致，vendor 原样复制哈希一致）；根目录 main.ts 已按 starter 写好并本地跑通生成 dossier.json（484KB）；用 Playwright Chromium 真实渲染 ?demo=1 截 4 张图入 screenshots/（1280×720，各 <100KB）；kit 本地 check：license/entrypoint/screenshot_caps/entry_vendor/snapshot/competition_open 均 pass，仅 transcripts_present fail（会话 bundle 待主会话在本子会话结束后补 usage rows 再生成），repo_public/repo_owner 等为 submission 阶段项。本地已 git init 并提交（非 GitHub）。

## 提交前核对清单（全部需石川确认后才动手）

- [ ] 石川确认参赛，并确认报名费 $0（已核对，见上）。
- [ ] 准备 GitHub 账号并新建公开仓库（或走 source bundle），放 MIT LICENSE（本目录已附）。
- [x] 下载官方 kit，复制 `vendor/makefun-game.ts` 原样入仓（哈希一致），按 starter 写 `main.ts` 生成 dossier；本地 Node 24 跑通。
- [x] 真实渲染 `game/index.html?demo=1` 截 4 张图放入 `screenshots/`（追尾视角、光环、HUD 仪表齐全，石川可再目视确认）。
- [ ] 用 kit CLI 打包构建会话记录：dry-run 已找到 3 个真实会话（主会话+建游戏子会话+打包子会话）并自动脱敏；还缺 provider/effort/MCP 声明与 usage rows 附加，须主会话在本子会话结束后生成 bundle 再跑 check（注意脱敏手机号等个人信息）。
- [ ] 注册/登录 make.fun 并绑定 Solana 收款钱包（收款为 Solana USDC，需石川自己的钱包）。
- [ ] 20:00 前提交，提交后核对状态为已接收；如被拒按提示修正重交（每天上限 10 次）。

## 文件

- `game/index.html` — 游戏本体（单文件）
- `screenshots/` — 4 张真实渲染截图
- `main.ts` / `vendor/makefun-game.ts` — dossier 入口与官方库（原样）
- `LICENSE` — MIT
- `README.md` — 本说明
