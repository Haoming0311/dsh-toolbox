# dsh-toolbox

[![npm version](https://img.shields.io/npm/v/@hao0311/dsh-toolbox)](https://www.npmjs.com/package/@hao0311/dsh-toolbox)
[![npm downloads](https://img.shields.io/npm/dm/@hao0311/dsh-toolbox)](https://www.npmjs.com/package/@hao0311/dsh-toolbox)
[![license](https://img.shields.io/npm/l/@hao0311/dsh-toolbox)](https://github.com/Haoming0311/dsh-toolbox/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Haoming0311/dsh-toolbox)](https://github.com/Haoming0311/dsh-toolbox)
[![dsh plugin](https://img.shields.io/badge/dsh-plugin-4B32C3)](https://awesome-dsh-plugin.com/p/Haoming0311/dsh-toolbox/)

> 英文版在本文末尾（[English](#english)），也可单独看 [README.en.md](README.en.md)。
DSH Web GUI 里的工具箱：左侧导航（手机上在抽屉里）多一行「工具箱」，点开是一个右侧抽屉
（手机端全屏，可随时退出、任务在后台继续）。

桌面端打开抽屉时**主页面自动往左让位**：面板多宽，主内容就让出多宽，不会压住聊天；
窗口较窄（让位后主内容不足约 640px）时会顺手把左侧导航收成图标轨，关面板后自动恢复。
面板宽度随窗口自适应：424px ~ 340px。

## 你可能正卡在这几件事上

- 模型说「网络慢」的时候，你分不清是模型慢、代理慢还是 Wi-Fi 差，只能靠猜。
- 想验证就得另开测速站、抓包工具，再把结论手动贴回对话。

## 装上之后

- 侧栏一行「工具箱」：连接状态（局域网 / Tailscale / 外网、Wi-Fi 频段信道速率信号）、一键体检、测速、质量监控都在一个抽屉里。
- 测速由服务端计时、四路并发，关掉面板任务继续跑，回来还能看曲线。
- 结果一键生成中文总结复制进对话，模型不用再猜「到底哪一段慢」。
- 桌面端打开时主页面自动让位，不压住聊天；手机端全屏。

**预期省时**：一次「到底是模型慢、代理慢还是 Wi-Fi 差」的排查，以前要分别开测速站、抓包工具、再看命令行，来回切换加整理结论常见要 15–30 分钟；现在打开工具箱 → 一键体检 / 测速 → 一键复制总结，预期把这段机械排查压到 2–5 分钟，省下 **约 80%**。后台巡检还会留下质量曲线，事后不用靠回忆复现。

## 功能

| 功能区 | 做什么 |
|---|---|
| 连接状态 | 打开面板自动刷新：局域网 / 本机回环 / Tailscale / 外网、客户端 IP、本机地址、公网出口、Wi-Fi 频段·信道·速率·信号 |
| 一键体检 | 打面板自动跑一次**轻量**检查（约 1~2 秒，只发小请求）；点按钮跑**完整**体检（含网关 ping、DNS、公网出口），给「良好 / 一般 / 较差」结论和建议 |
| 测速 | 快速 20MB / 标准 100MB / 极限 500MB / 持续 30 秒 / 自定义（下载、上传、时长自选）。服务端计时、4 并发流、实时曲线；关掉面板继续跑 |
| 质量监控 | 30 秒 / 1 分钟 / 3 分钟低流量采样（每 0.3 秒一个小请求），给延迟曲线、丢包和卡顿尖峰——查「卡」而不是查带宽 |
| 历史记录 | 体检 / 测速 / 监控自动存本机（localStorage，最近 40 条），测速结果和上一次对比 |
| 自动巡检 | 页面开着时每 3/5/10 分钟做 3 次轻探测；网络变差时导航入口亮红点，并在面板里提示 |
| 分享 / 报告 | 生成一段中文总结（连接方式、体检结论、测速、监控、建议），一键复制发人 |

## 实现

- **宿主端** `index.js`：`ctx.connection.fetch.register` 注册 `/api/toolbox/net/*`
  路由（下载流 / 上传流 / 信息 / 诊断 / 服务端计时 / 状态），并通过官方
  `webserver/index-inject` 把 `client.css`、`client.js` 内联进 `index.html`。
  宿主只在**启动时**读一次本文件；CSS / JS 是每次页面加载现读，所以改界面不用重启。
- **客户端** `client.js`：纯 DOM 注入，不依赖 React、不改 DSH 布局。
  测量引擎与面板解耦：关掉面板任务照跑，重新打开能看到实时状态；
  入口行的小圆点 / 顶部 2px 进度线表示后台任务。
- **鉴权**：路由都挂在 `/api` 下，走 connection 层统一的 Host/Origin + cookie 校验。

## 测速原理

| 项目 | 做法 |
|---|---|
| 下载 | `GET /api/toolbox/net/download?mb=N` 流式返回 N×1MiB 随机数据，客户端流式读取计数；数字以**服务端计时**为准 |
| 上传 | `POST /api/toolbox/net/upload`，浏览器发随机 Blob，服务端边收边计数，返回首字节→末字节耗时 |
| 延迟 / 抖动 / 丢包 | 连续小请求 `/api/toolbox/net/info`，超时算丢包 |

> 电脑本机上打开会走回环，数字会虚高到 GB/s 级别，面板会标「本机回环」提醒。

## 安装 / 更新

```sh
dsh plugin --profile web add github:Haoming0311/dsh-toolbox
```

> npm 上有 ldchao 的同名包 `dsh-toolbox`（股票盯盘 + 小说阅读器，不是本插件），
> `dsh plugin add dsh-toolbox` 会装错；npm 直装请用 scoped 名 `@hao0311/dsh-toolbox`，
> 或用上面的 `github:` 来源。

开发时用本目录的同步脚本：把本目录同步到 `~/.dsh/profiles/web/node_modules/dsh-toolbox/`，
并在 `cordis.patch.yml` 的标记块里加入 `insert:` 条目（幂等，重复跑不会重复写）。

```powershell
powershell -NoProfile -File .\install.ps1
```

- **只改 `client.js` / `client.css`**：跑 install.ps1 后浏览器刷新即可，**不用重启 DSH**。
- **改了 `index.js`**：需要重启 DSH（插件只在启动时装载）：
  用你平时的方式重启 `dsh web`

> 注意：用 PowerShell 5.1 读写本目录的中文文件时别用 `Get-Content`/`Set-Content` 改内容
> （默认按 ANSI 读会把 UTF-8 中文写坏）；改文件用编辑器或 Node 脚本。

## 加新工具

```js
window.DSHToolbox.register({
  id: 'my-tool',          // 唯一
  title: '我的工具',
  hint: '一句话说明',      // 可选
  render(container) {     // 自己画 UI，container 是一个普通 DOM 节点
    container.textContent = 'hello';
  },
});
```

注册顺序即面板底部「更多工具」里的显示顺序。

## 自检

- 页面源码里搜 `__DSH_TOOLBOX__`（宿主注入的 global，报告注入行数与路由状态）。
- 直接请求 `/api/toolbox/net/info`，应返回 `{ ok: true, ip, host, ... }`。
- 本地验证脚本：`.cdp-verify/cdp-toolbox.js`（桌面/手机截图）、
  `.cdp-verify/cdp-toolbox-func.js`（点按钮、跑体检/测速/监控、验证后台继续）。

---

## 反馈与 Star

连接信息、测速或体检结果不对，欢迎到 [Issues](https://github.com/Haoming0311/dsh-toolbox/issues) 附上报错和环境信息；如果它省下了你排查网络的时间，点个 [⭐ Star](https://github.com/Haoming0311/dsh-toolbox) 让更多人看到它。

# English

> Also available as a standalone file: [README.en.md](README.en.md).

A toolbox inside the DSH Web GUI: one more row in the left navigation (inside the drawer on phones) that opens a right-side drawer — full screen on phones, closable at any time, with measurements continuing in the background.

On desktop the main page **makes room**: the drawer takes width, the chat content shifts left instead of being covered. In narrow windows (content under ~640 px after shifting) the left navigation also collapses into an icon rail, and restores when the panel closes. The drawer width adapts between 424 px and 340 px.

## Catalog permission scan explained

Catalog scan flags "shell commands / write files / read files / network access": `index.js` runs local read-only diagnostics via `execFile` (no shell) and reads/writes local log and freeze state; `client.js` fetches same-origin `/api/toolbox/*`; the speed test optionally queries public IP endpoints `myip.ipip.net` / `ipwho.is`.

## 目录权限扫描说明

目录静态扫描标出「Shell 命令 / 写文件 / 读文件 / 网络访问」：`index.js` 通过 `execFile` 跑本机只读诊断命令（不经 shell）、读取/写入本机日志与冻结状态；`client.js` 只 `fetch` 同源 `/api/toolbox/*`，测速功能会请求公开 IP 查询接口 `myip.ipip.net` / `ipwho.is`。


## The friction this removes

- When the model says "the network is slow", you cannot tell whether it is the model, a proxy, or your Wi-Fi — so you guess.
- Verifying means opening a speed-test site and a packet tool in another tab, then pasting the conclusion back into the chat.

## After installing

- One sidebar row: connection type (LAN / Tailscale / public, Wi-Fi band, channel, rate, signal), one-click health check, speed test and quality monitor in a single drawer.
- Speed tests are server-timed with four concurrent streams; closing the drawer does not stop them, and the chart is there when you return.
- Results are summarised and copied into the conversation in one click, so the model no longer has to guess which hop is slow.
- On desktop the page makes room instead of being covered; on phones the drawer is full screen.

**Expected savings:** diagnosing "is it the model, the proxy or my Wi-Fi?" used to mean opening a speed-test site, a packet tool and a terminal, then pasting the conclusion back — commonly 15–30 minutes of switching and note-taking. The toolbox turns that into open drawer -> health check / speed test -> copy summary: expect 2–5 minutes, about **80% less** of the mechanical work. The background patrol also keeps the quality history so you do not have to reproduce a hiccup from memory.

## Features

| Area | What it does |
|---|---|
| Connection | Refreshed on open: LAN / loopback / Tailscale / public, client IP, local address, public egress, Wi-Fi band, channel, rate and signal |
| One-click check | Opening the panel runs a **light** check (~1–2 s, small requests only); the button runs a **full** check (gateway ping, DNS, public egress) and grades it good / fair / poor with suggestions |
| Speed test | Quick 20 MB / standard 100 MB / extreme 500 MB / 30 s continuous / custom (download, upload, duration). Server-side timing, 4 concurrent streams, live chart — keeps running after you close the panel |
| Quality monitor | 30 s / 1 min / 3 min low-traffic sampling (a small request every 0.3 s) producing a latency chart, packet loss and stall spikes — for "it feels laggy", not for bandwidth |
| History | Checks, speed tests and monitors are stored locally (localStorage, last 40), and each speed test is compared with the previous one |
| Auto patrol | While the page is open, 3 light probes every 3/5/10 minutes; a red dot on the nav entry and an in-panel hint when the network degrades |
| Share / report | Builds a short summary (connection type, check result, speed, monitor, advice) with one-click copy |

## Implementation

- **Host `index.js`** registers `/api/toolbox/net/*` through `ctx.connection.fetch.register` (download stream, upload stream, info, diagnostics, server timing, status) and inlines `client.css` / `client.js` into `index.html` via the official `webserver/index-inject` hook. The host reads this file once at startup; CSS and JS are read on every page load, so UI changes need no restart.
- **Client `client.js`** is pure DOM injection — no React dependency, no layout changes to DSH. The measurement engine is decoupled from the panel: close the panel and the job keeps running; reopen it and you see live state. A dot on the nav row and a 2 px progress line at the top indicate a background job.
- **Auth**: routes live under `/api` and inherit the connection layer's Host/Origin + cookie checks.

## How measurement works

| Item | Method |
|---|---|
| Download | `GET /api/toolbox/net/download?mb=N` streams N × 1 MiB of random data; the client counts as it reads, and the number is **server-timed** |
| Upload | `POST /api/toolbox/net/upload`; the browser posts a random Blob, the server counts bytes and returns first-byte → last-byte duration |
| Latency / jitter / loss | Repeated small requests to `/api/toolbox/net/info`; timeouts count as loss |

> Running it on the same machine goes over loopback, where numbers inflate to GB/s levels — the panel labels that case as "local loopback".

## Install / update

```sh
dsh plugin --profile web add github:Haoming0311/dsh-toolbox
```

> npm hosts a **different, same-named** package `dsh-toolbox` (stock tracking + novel reader). `dsh plugin add dsh-toolbox` installs the wrong one; use the `github:` source above, or the scoped npm name `@hao0311/dsh-toolbox`.

For development, this directory ships a sync script that copies it into `~/.dsh/profiles/web/node_modules/dsh-toolbox/` and adds an `insert:` entry inside a marker block of `cordis.patch.yml` (idempotent):

```powershell
powershell -NoProfile -File .\install.ps1
```

- **Only `client.js` / `client.css` changed**: run install.ps1 and reload the page — no DSH restart.
- **`index.js` changed**: restart DSH (plugins load at startup).

## Adding your own tool

```js
window.DSHToolbox.register({
  id: 'my-tool',          // unique
  title: 'My tool',
  hint: 'one line',       // optional
  render(container) {     // draw into a plain DOM node
    container.textContent = 'hello';
  },
});
```

Registration order is the order shown under "more tools" at the bottom of the panel.

## Self-check

- Search the page source for `__DSH_TOOLBOX__` (the host-injected global reporting injected lines and route status).
- Request `/api/toolbox/net/info` directly; it should return `{ ok: true, ip, host, ... }`.
- Local verification scripts: `.cdp-verify/cdp-toolbox.js` (desktop/mobile screenshots) and `.cdp-verify/cdp-toolbox-func.js` (click through checks, speed test, monitor, background continuation).

## License

MIT
