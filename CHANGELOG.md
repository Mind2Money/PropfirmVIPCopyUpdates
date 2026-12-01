# 更新日志 · Changelog

## v2.3.0 (2026-12-01)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v2.3.0**！

📦 **停用 Vest 和 BetterVest**
✅ 两种旧接入不再维护，程序不再附带或加载 BetterVest 扩展。旧版止盈止损触发后关联多张执行单时的同步问题未修复
✅ 旧连接设置、账户、跟单组、订单映射和浏览器配置历史仅保留在本机，不再启用，不迁移到官网
⚠️ 更新不会向 Vest 下单、撤单或平仓。请确认旧工具已停止跟单，在 Vest 官网逐户核对挂单和持仓，再使用官网自带的跟单

🛠️ **跟单与延迟**
✅ 任意来源模式把一笔入场单并发发往各目标账户，收齐结果后再处理下一笔；并发不保证同价或同时成交
✅ 跟随账户已有止损时，也能复制主账户后加的止盈限价单和市价减仓单；启用同步平仓时，主账户全平仍会一次性按市价平掉每户余仓
✅ 券商持仓支持减仓、本地成交记录却不支持时，程序须先排除在途请求和归属不明的成交，才按券商持仓放行并记录差异
✅ 日志记录暂缓出场的原因及未发就结束的出场单；「订单对照」列出占用持仓的订单
✅ 同一 Tradovate 登录的账户共享新合约查询；日志记录查询耗时，以及从收到主单到发出首个跟随请求超过 1 秒的延迟

🛠️ **Rithmic 订单与连接**
⚠️ **仍不建议用 Rithmic 实盘跟单。** 本版跟单修复仅经模拟验证，未在真实 Demo、Paper 或实盘账户验收。停组不等于撤单，请在 R | Trader 逐户核对挂单和持仓
✅ 分笔止盈止损逐张记录、改撤；关系或数量不明时不做整组改撤。括号单不支持指定的保护有效期时整笔拒绝，不发送
✅ 平仓时各笔撤单独立发送，一笔无回执不阻塞其余撤单；核实订单终态、成交和剩余持仓后才发平仓单
✅ 下单后断线或回执丢失，只核对原请求，不因挂单列表缺行重发；累计成交量缺失不算零，迟到回报不覆盖已核实状态
✅ 登录和重连须三项服务同时在线并核实账户数据；在线核对的快照不触发跟单，缺行不代表已撤单或已空仓
✅ 主动退出即停止相关跟单组，重登不会自动恢复；并行登录时同一账户只归一个连接，不同系统可用同一用户名
✅ 任意来源模式不把复制生成的保护单传回原账户；归属不明的暂不复制，独立手动保护单仍可跟随

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「立即更新」，软件自动下载、替换并重启，`data` 文件夹保持不变。跟单组运行中不能更新，请先停止
2️⃣ 没有「立即更新」按钮的旧版本（或更新失败时）点「前往下载」手动更新。Windows：关闭软件，把 zip 解压到旧版 EXE 所在的文件夹（已是 zip 版的，解压到上次解压的位置），运行解压出的 `PropFirmVIP-Tradovate` 文件夹里的 `PropFirmVIP-Tradovate.exe`。**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ macOS 手动更新：打开 dmg，把程序拖入「应用程序」
4️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v2.3.0**!

📦 **Vest and BetterVest retired**
✅ Both modes are discontinued; VIP Copy no longer ships or loads the extension. This does not fix the old sync failure when one stop or target triggered multiple orders
✅ Old settings, accounts, groups, order mappings and browser profiles stay on this computer, inactive. Nothing migrates to Vest
⚠️ Updating does not place or cancel Vest orders or close positions. Stop the old copier and check each account's working orders and positions on Vest's website before using its built-in copying

🛠️ **Copying and delays**
✅ Any-source groups send each entry to its targets in parallel, then wait for all results before the next entry. Fill times and prices can still differ
✅ A working stop no longer blocks a leader's later targets or partial market exits. With flat sync on, a full leader close still closes each follower's remainder once at market
✅ If only the broker's position supports a reduction, the app can use it once it rules out pending requests and unexplained fills. It logs the discrepancy
✅ The log records why exits wait and which ended unsent. The order board names the orders reserving the position
✅ Accounts on one Tradovate login share new contract lookups. The log times those lookups and flags a delay over one second from leader event to first follower request

🛠️ **Rithmic orders and connections**
⚠️ **Live Rithmic copying is still not recommended.** This release's copy fixes passed simulation only, not tests on real Demo, Paper or live accounts. Stopping a group is not a cancellation: check each account's working orders and positions in R | Trader
✅ Split stops and targets are tracked, changed and cancelled individually. Group changes require verified links and sizes. Brackets with unsupported protection durations are refused before sending
✅ A flatten sends cancels independently even if one reply is lost. The exit waits for final order states, fills and the remaining position to be verified
✅ After a lost reply or disconnect, the app checks the original request. Absence from working orders never justifies resending it. A missing fill total is not zero; late reports cannot undo verified state
✅ Sync requires three connected services and verified account data at login or reconnect. Refresh snapshots do not trigger copies; missing rows do not prove a cancellation or a flat position
✅ Signing out stops affected groups; signing back in does not restart them. Concurrent logins cannot claim the same account; different systems can use the same username
✅ Any-source groups do not copy generated protection back or copy protection of uncertain origin. Independent manual stops and targets remain eligible

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Update: the app downloads, replaces itself and restarts, and the `data` folder stays as it is. Updating is unavailable while copy groups run; stop them first
2️⃣ On an older version without the Update button, or after a failed update, use Open download and update by hand. Windows: close the app, extract the zip into the old EXE's folder (with a zip version already, where you extracted it last time) and run `PropFirmVIP-Tradovate.exe` in the `PropFirmVIP-Tradovate` folder it creates. **Keep the data folder** (back it up first); connections, groups and settings are kept
3️⃣ macOS by hand: open the dmg and move the app to Applications
4️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v2.2.0 (2026-11-10)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v2.2.0**！

🛠️ **问题修复**
✅ BetterVest 窗口从第二次打开起扩展被 Edge 停用，现在每次打开都会自动启用
✅ 电脑已安装 Google Chrome，登录时却提示未找到 Chrome

🆕 **Vest 扩展界面汉化**
✅ BetterVest 模式的 better-vest 扩展界面改为中文，软件语言为英文时仍是英文原版
✅ 扩展跟单引擎自己的状态和失败原因、Vest 网页本身保持英文，因为扩展依靠这些英文工作
⚠️ 汉化版扩展还没在真实账户上完整跑过跟单；遇到异常时，把软件语言改为英文，关闭所有 BetterVest 窗口后重新打开，即可换回英文原版

🆕 **设置里可选登录浏览器**
✅ 「设置 → 登录浏览器」可选自动、Microsoft Edge 或 Google Chrome，切换后需要在新浏览器里重新登录一次
✅ BetterVest 窗口始终使用 Edge，因为 Chrome 已不支持加载扩展

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「立即更新」，软件自动下载、替换并重启，`data` 文件夹保持不变。跟单组运行中不能更新，请先停止
2️⃣ 没有「立即更新」按钮的旧版本（或更新失败时）点「前往下载」手动更新。Windows：关闭软件，把 zip 解压到旧版 EXE 所在的文件夹（已是 zip 版的，解压到上次解压的位置），运行解压出的 `PropFirmVIP-Tradovate` 文件夹里的 `PropFirmVIP-Tradovate.exe`。**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ macOS 手动更新：打开 dmg，把程序拖入「应用程序」
4️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v2.2.0**!

🛠️ **Fixes**
✅ From its second start Edge turned the extension off in the BetterVest window; the window now turns it on every time
✅ Signing in said Google Chrome was not found although it was installed

🆕 **The Vest extension in Chinese**
✅ The better-vest extension in BetterVest mode now shows Chinese; with the app in English it stays the English original
✅ Its copy engine's own status lines and failure reasons, and Vest's website, stay in English, because the extension relies on those words
⚠️ The Chinese extension has not yet run a full copy cycle on a real account; if anything looks wrong, switch the app's language to English, close every BetterVest window and open it again to get the English original

🆕 **Choose the sign-in browser in Settings**
✅ Settings → Sign-in browser offers Automatic, Microsoft Edge or Google Chrome; after a switch, sign in once more in the new browser
✅ BetterVest windows always use Edge, because Chrome can no longer load an extension

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Update: the app downloads, replaces itself and restarts, and the `data` folder stays as it is. Updating is unavailable while copy groups run; stop them first
2️⃣ On an older version without the Update button, or after a failed update, use Open download and update by hand. Windows: close the app, extract the zip into the old EXE's folder (with a zip version already, where you extracted it last time) and run `PropFirmVIP-Tradovate.exe` in the `PropFirmVIP-Tradovate` folder it creates. **Keep the data folder** (back it up first); connections, groups and settings are kept
3️⃣ macOS by hand: open the dmg and move the app to Applications
4️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v2.1.0 (2026-11-07)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v2.1.0**！这份日志汇总自 v1.8.2 以来的全部更新（含 v2.0.0）。

🚨 **特别提醒：Rithmic 跟单没有经过任何真实测试，请谨慎使用**
⚠️ 下单、改单、撤单、平仓和仓位同步从未在真实 Rithmic 账户上运行过，只在程序自带的模拟环境里跑过；真实账户上只试过 Paper Trading 的登录和资金读取
⚠️ 可能漏单、错单或平不掉仓。不要直接用于实盘、考试或资金账户；确需试用时先用 Rithmic Test 或 Paper Trading 小手数核对，并全程盯住账户

🆕 **全新桌面程序**
✅ 程序改为跨平台版本，支持 Windows（x64）和 Apple Silicon 芯片的 macOS，页面、文字和操作与之前一致；窗口可以随意调整大小，页面自动适配
✅ Windows 版改为 zip 包，解压后运行其中的 `PropFirmVIP-Tradovate.exe`；解压到旧版 exe 所在文件夹时继续使用原来的 `data` 数据；macOS 版为 dmg 安装包
✅ 交易引擎由 Node.js 重写为 Kotlin，程序不再包含 Node.js，功能、操作和 `data` 数据不变
⚠️ 新引擎内存占用由约 85 MB 增加到约 155 MB，单次跟单事件的处理时间约为原来的两倍（中位数约 4 毫秒）
⚠️ macOS 版尚未在真实 Mac 上用真实账户验证（新引擎、钥匙串、网页登录、系统通知、行情）；此版本未经 Apple 公证，第一次打开需在「系统设置 → 隐私与安全性」中选择「仍要打开」

🆕 **一键更新**
✅ 「设置 → 关于与更新」发现新版本后点「立即更新」：软件自动下载、核对、替换程序文件并重启，`data` 文件夹保持不变；有跟单组运行、实盘授权或全平任务时不能更新
⚠️ 这个版本本身仍要手动下载一次，之后的版本才能一键更新；macOS 的一键更新尚未在真实 Mac 上验证

🆕 **Rithmic 跟单（见上方特别提醒）**
✅ 新增 Rithmic 连接：选择环境，填写用户名和密码后直接登录，账户可与 Tradovate 账户混在同一个跟单组；密码可选择在本机加密保存
✅ 合约按同名自动对应（如 MESZ6 对应 MESZ2026）；市价、限价、止损单、带止盈止损的入场单、改单、撤单和平仓都会跟单
⚠️ 暂不提供图表、自选列表、Pine 行情和每日盈亏上限；独立 OCO 下单与挂单括号腿的单独撤销会被拒绝

🆕 **Vest 跟单（实验性）**
✅ 新增 Vest 网页连接：在独立窗口正常登录，一次列出全部账户，账户之间可以互相跟单，所有品种自动跟单，不用设置
✅ 分两种模式：纯净 Vest 打开原版网页，由本程序跟单；BetterVest 打开加载 better-vest 扩展的窗口，由扩展跟单，程序只显示账户
⚠️ 跟单期间必须保持登录窗口运行；Vest 账户不受“每单最多合约数”限制，主账户的大单会全量复制；不能与 Tradovate、Rithmic 账户同组；手动下单、Webhook、图表、自选列表和每日限额不可用
⚠️ Vest 官方文档写明 Funded、Evaluation 和 Live 账户不提供 API 交易；开仓、改止盈止损、平仓和止盈止损触发已在真实账户验证

🆕 **账户回撤监控**
✅ 账户页新增“可回撤额度”和“危险度”进度条：按 Tradovate 账户模块的爆号线（Drawdown Auto Liq Level）计算，随行情更新，TDD 和 EOD 账户都适用；爆号线已在真实账户核对
✅ Rithmic 账户，以及 Vest 的 Evaluation、Funded 账户同样显示
⚠️ Rithmic EOD 账户没有上报爆号线时由程序计算，尚未与券商核对，亏损日之后额度会偏大，请以券商后台或 R | Trader 为准

🛠️ **问题修复**
✅ 修复带止盈止损的未成交挂单在“全平当前组”时提示“交易请求被拒”：现在只撤入场单，止盈止损由券商随之撤销
✅ 修复网络较慢时“全平当前组”以 TIMEOUT 失败并跳过后续检查
✅ 券商服务器在连接时返回 5xx 错误不再要求重新登录，程序自动重试（行情和图表连接同样处理）
✅ 账户快照较慢时最多等待 60 秒，不再中途放弃后重新请求
✅ 修复 Windows 版解压后文件修改时间显示为 1980 年
⚠️ 以上修复已通过模拟环境验证，尚未在真实 Demo 或实盘账户验证

🗑️ **移除**
🗑️ 删除“核对账户身份”和启动时的“使用前核对”：账户身份变化后程序自动沿用，启动跟单组不再被它拦住

🧾 **日志**
🧾 导出日志新增：券商拒绝请求的原文和目标订单、全平各步骤结果、日盈亏上限平仓的成交价与触发报价对比、行情和账户连接中断的原因与时长、账户快照耗时和大小

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「立即更新」，软件自动下载、替换并重启，`data` 文件夹保持不变。跟单组运行中不能更新，请先停止
2️⃣ 没有「立即更新」按钮的旧版本（或更新失败时）点「前往下载」手动更新。Windows：关闭软件，把 zip 解压到旧版 EXE 所在的文件夹（已是 zip 版的，解压到上次解压的位置），运行解压出的 `PropFirmVIP-Tradovate` 文件夹里的 `PropFirmVIP-Tradovate.exe`。**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ macOS 手动更新：打开 dmg，把程序拖入「应用程序」
4️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v2.1.0**! These notes cover everything since v1.8.2, v2.0.0 included.

🚨 **Important: Rithmic copying has had no real testing at all. Use it with caution**
⚠️ Placing, changing, cancelling and closing orders and position sync have never run on a real Rithmic account, only in the app's own simulation; on a real account only sign-in and reading funds have been tried, on Paper Trading
⚠️ Orders may be missed or wrong, and positions may fail to close. Do not go straight to live, evaluation or funded accounts; if you must try it, start with Rithmic Test or Paper Trading at a small size and watch the account the whole time

🆕 **New desktop app**
✅ The app is now cross-platform, for Windows x64 and Apple Silicon macOS, with the same pages, wording and actions as before; the window resizes freely and pages adapt
✅ Windows downloads are now a zip: extract it and run `PropFirmVIP-Tradovate.exe` inside; extracted into the old exe's folder it keeps using that `data`; macOS installs from a dmg
✅ The trading engine moved from Node.js to Kotlin and the program no longer contains Node.js; features, operation and the `data` folder stay the same
⚠️ The new engine uses about 155 MB of memory instead of about 85 MB, and takes about twice as long per copied event (a median of about 4 ms)
⚠️ The macOS version has not yet been verified on a real Mac with real accounts (new engine, Keychain, browser login, system notifications, market data); this build is not notarized by Apple, so allow its first launch under System Settings → Privacy & Security → Open Anyway

🆕 **One-click update**
✅ When Settings → About & updates finds a new version, click Update: the app downloads it, checks it, replaces its program files and restarts, and the `data` folder stays as it is; updating is unavailable while a copy group, a live authorization or a flatten task is active
⚠️ This version itself still needs one manual download; later versions update with the one click. One-click update has not yet been verified on a real Mac

🆕 **Rithmic copying (see the warning above)**
✅ New Rithmic connections: choose the environment and enter the username and password to sign in directly; the accounts share a group with Tradovate accounts, and the password may be kept encrypted on this computer
✅ Contracts match by name (MESZ6 is MESZ2026); market, limit and stop orders, entries with a stop and target, modifications, cancels and flattens are copied
⚠️ No chart, watchlist, Pine data or daily P&L limits yet; standalone OCO orders and cancelling one bracket leg of a pending entry are refused

🆕 **Vest copying (experimental)**
✅ New Vest web connections: sign in normally in an isolated window, one sign-in lists all your accounts, they copy each other, and every symbol copies with nothing to set
✅ Two modes: Plain Vest opens Vest's own website and this app copies; BetterVest opens a window with the better-vest extension, which does the copying, while the app only shows the accounts
⚠️ Keep the sign-in window running while copying; Vest accounts are outside the per-order contract limit, so a large leader order copies in full; they cannot share a group with Tradovate or Rithmic accounts; manual tickets, Webhook orders, chart, watchlist and daily limits are unavailable
⚠️ Vest's documentation says API trading is unavailable for Funded, Evaluation and Live accounts; opening, changing a TP/SL, closing and a TP/SL triggering have been verified on real accounts

🆕 **Account drawdown monitor**
✅ The Accounts page now shows the drawdown room and a danger bar, from the Tradovate Accounts module's Drawdown Auto Liq Level; they follow the market, on TDD and EOD accounts alike, and the line has been checked on a real account
✅ Rithmic accounts show them too, as do Vest Evaluation and Funded accounts
⚠️ When a Rithmic EOD account reports no line, the app computes one; it has not been checked against the broker and reads too large after a losing day, so go by the broker's dashboard or R | Trader

🛠️ **Fixes**
✅ Fixed "Flatten this group" reporting a rejected request for resting orders with a target and stop: it now cancels the entry, and the broker cancels the target and stop with it
✅ Fixed "Flatten this group" failing with TIMEOUT on a slow connection and skipping its remaining checks
✅ A 5xx error from the broker's server while connecting no longer asks for a new login; the app retries by itself, on quote and chart connections too
✅ A slow account snapshot is waited for up to 60 seconds instead of being abandoned and requested again
✅ Fixed unpacked Windows files showing a modified date of 1980
⚠️ These fixes have passed simulation checks; they have not yet been verified on a real Demo or live account

🗑️ **Removed**
🗑️ The account identity review and the startup reminder are gone: the app follows a changed identity by itself, and it no longer holds up a group start

🧾 **Log**
🧾 The exported log now adds the broker's own text and target for a refused request, each flatten step's result, daily-limit close fills against the triggering quote, the cause and length of quote and account stream outages, and each snapshot's wait and size

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Update: the app downloads, replaces itself and restarts, and the `data` folder stays as it is. Updating is unavailable while copy groups run; stop them first
2️⃣ On an older version without the Update button, or after a failed update, use Open download and update by hand. Windows: close the app, extract the zip into the old EXE's folder (with a zip version already, where you extracted it last time) and run `PropFirmVIP-Tradovate.exe` in the `PropFirmVIP-Tradovate` folder it creates. **Keep the data folder** (back it up first); connections, groups and settings are kept
3️⃣ macOS by hand: open the dmg and move the app to Applications
4️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v2.0.0 (2026-11-05)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v2.0.0**！全新的跨平台桌面程序，首次支持 macOS。

🆕 **全新桌面程序**
✅ 桌面程序改为跨平台版本，同时支持 Windows（x64）和 Apple Silicon 芯片的 macOS，页面、文字和操作与之前一致
✅ 窗口可以随意调整大小，页面自动适配，小窗口不再整体缩小显示
✅ Windows 版改为 zip 包，解压后运行其中的 `PropFirmVIP-Tradovate.exe`；解压到旧版 exe 所在文件夹时继续使用原来的 `data` 数据；macOS 版为 dmg 安装包
⚠️ macOS 版尚未在真实 Mac 上用真实账户验证（钥匙串、网页登录、系统通知、行情）；此版本未经 Apple 公证，第一次打开需在「系统设置 → 隐私与安全性」中选择「仍要打开」

🛠️ **连接修复**
✅ 券商服务器在连接时返回 5xx 错误，不再要求重新登录，程序会自动重试（行情和图表连接同样处理）
✅ 账户快照较慢时最多等待 60 秒，不再中途放弃后重新请求
⚠️ 以上修复已通过模拟环境验证，尚未在真实 Demo 或实盘账户验证

🆕 **日志**
🧾 日盈亏上限自动平仓后，日志记下平仓成交价，并与触发时的报价对比；行情连接的中断与恢复（含中断时长）、券商拒绝提供行情的合约也写入日志（不推送微信）
🧾 账户数据连接每种失败卡在哪一步、原因是什么，以及每次账户快照的耗时和大小，都写入日志，便于分清是网络问题还是券商问题

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「前往下载」
2️⃣ Windows：关闭软件，把 zip 解压到旧版 EXE 所在的文件夹（已是 zip 版的，解压到上次解压的位置），运行解压出的 `PropFirmVIP-Tradovate` 文件夹里的 `PropFirmVIP-Tradovate.exe`。**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ macOS：打开 dmg，把程序拖入「应用程序」
4️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v2.0.0**! A new cross-platform desktop app, on macOS for the first time.

🆕 **New desktop app**
✅ The desktop app is now cross-platform, for Windows x64 and Apple Silicon macOS, with the same pages, wording and actions as before
✅ Windows can be resized freely and pages adapt; small windows no longer shrink the whole layout
✅ Windows downloads are now a zip: extract it and run `PropFirmVIP-Tradovate.exe` inside; extracted into the old exe's folder it keeps using that `data`; macOS installs from a dmg
⚠️ The macOS version has not yet been verified on a real Mac with real accounts (Keychain, browser login, system notifications, market data); this build is not notarized by Apple, so allow its first launch under System Settings → Privacy & Security → Open Anyway

🛠️ **Connection fixes**
✅ A 5xx error from the broker's server while connecting no longer asks for a new login; the app retries by itself, on quote and chart connections too
✅ A slow account snapshot is waited for up to 60 seconds instead of being abandoned and requested again
⚠️ These fixes have passed simulation checks; they have not yet been verified on a real Demo or live account

🆕 **Log**
🧾 After a daily-limit automatic close, the log records the close's fill prices against the quote that triggered it; quote stream outages and recoveries (with their length) and contracts the broker refuses to quote are logged too (no WeChat push)
🧾 The log records where and why each kind of account stream connection failure happened, and each account snapshot's wait and size, to tell network problems from broker problems

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Open download
2️⃣ Windows: close the app, extract the zip into the old EXE's folder (with a zip version already, where you extracted it last time) and run `PropFirmVIP-Tradovate.exe` in the `PropFirmVIP-Tradovate` folder it creates. **Keep the data folder** (back it up first); connections, groups and settings are kept
3️⃣ macOS: open the dmg and move the app to Applications
4️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v1.8.2 (2026-11-02)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v1.8.2**！

🛠️ **问题修复**
✅ 修复主账户入场尚未成交时，分批回报的 ATM 止盈子单被当作独立订单发送到跟随账户的问题
✅ 修复组内全平时，撤销入场单连带取消保护单后报“确认失效”、并中断其他账户撤单的问题；已结束订单不再重复撤销，单个步骤失败保留记录并继续处理其他步骤

⚠️ 以上修复已通过模拟环境验证，尚未在真实 Demo 或实盘账户验证

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「前往下载」
2️⃣ 关闭软件，用新 EXE 替换原目录里的旧 EXE，**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v1.8.2**!

🛠️ **Fixes**
✅ Fixed an ATM target reported in stages being copied as an independent order before the leader entry filled
✅ Fixed group flatten reporting an invalid confirmation and interrupting other accounts when cancelling an entry also cancelled its protection; ended orders need no extra cancel, and an individual step failure is recorded while the other steps continue

⚠️ These fixes have passed simulation checks; they have not yet been verified on a real Demo or live account

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Open download
2️⃣ Close the app and replace the old EXE with the new one in the same folder, **keeping the data folder** (back it up first); connections, groups and settings are kept
3️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v1.8.1 (2026-11-01)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v1.8.1**！

🛠️ **问题修复**
✅ 部分账户提供方把 Demo 迁到自己的服务器后，网页登录成功却连不上 Tradovate 的问题已修复：程序按 Tradovate 登录回复指定的服务器交易和读取行情，与 Tradovate 网页端一致
✅ 同步平仓更可靠：券商回报先后不一、分几次平仓、撤单时恰好成交、主账户还挂着下一笔入场单时，跟随账户都能正确平仓，不再漏平、误报拦截或停下；任意成员可发起的跟单组同样修复
✅ 平仓时不再留下没有保护的持仓：主账户先撤止盈止损再平仓时，跟随账户的止盈止损保留到自己平仓完成；市价平仓途中其他止盈止损等它，不会变成反向持仓
✅ NinjaTrader 这类分开下单的止损和止盈，在跟随账户上作为一组 OCO 复制，只会成交其中一条
✅ 止盈止损不再漏跟或卡住：与入场单同批到达、多笔入场部分平仓后、旧止盈止损暂时保留、止损止盈配不成对时均已修复
✅ 跟单更快：主账户撤单、改单同时发给所有跟随账户；组全平同时处理所有账户和合约；平仓后紧接着的新开仓不再被卡约 5 秒
✅ 实盘上撤单、平仓最多核对 30 秒才判为“结果未知”；仍挂着的入场限价单不再被当作旧信号漏跟；改单被拒的复制单在来源订单结束时照常撤掉

🆕 **新功能**
✅ 跟单被对冲拦截或日盈亏上限锁定时，发出允许的最大数量（例：持仓 1 时要卖 2，只卖 1 平到 0），其余部分记日志、不补发；手动下单、Webhook、Pine 仍整单拒绝
🧾 导出的日志更详细：券商回报顺序、每次核对和请求的耗时、同步平仓被拦截的原因，以及登录后连接失败的具体网络原因（不含令牌），连接页的错误提示也会显示原因

⚠️ 以上跟单修复只在模拟环境验证（含随机行情的跟单模拟），尚未在真实 Demo 上复现

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「前往下载」
2️⃣ 关闭软件，用新 EXE 替换原目录里的旧 EXE，**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v1.8.1**!

🛠️ **Fixes**
✅ Fixed browser logins that succeeded but never connected to Tradovate after an account provider moved its Demo to servers of its own: the app trades and reads market data on the servers Tradovate's login reply names, as Tradovate's web trader does
✅ More reliable flat sync: when broker reports arrive out of order, a position is closed in parts, an order fills just as it is cancelled, or the leader still has its next entry resting, followers now close correctly instead of missing the close, being held by mistake or stopping; groups where any member can originate get the same fixes
✅ Closing no longer leaves a position unprotected: when the leader cancels its target and stop before closing, followers keep theirs until their own close is done, and while a market close is on its way other targets and stops wait for it, so a follower is never reversed
✅ NinjaTrader-style stop and target orders placed separately are copied to followers as one OCO, so only one of them can fill
✅ Targets and stops are no longer missed or stuck when they arrive in the same batch as their entry, after part of a multi-entry position closes, while an old target or stop is briefly kept, or when a stop and target do not pair
✅ Faster copying: leader cancels and changes reach all followers at once; group flatten works on all accounts and contracts at once; a new entry right after a close is no longer held for about 5 seconds
✅ On live accounts a cancel or close is checked for up to 30 seconds before it counts as "unknown"; a leader limit entry that still rests is no longer skipped as an old signal; a copy whose change was refused is still cancelled when its source order ends

🆕 **New**
✅ A copy refused by the hedge guard or a daily-limit lock sends the largest allowed quantity (holding 1 and asked to sell 2, it sells 1 to flat); the rest is logged and never sent later. Manual orders, Webhook and Pine are still refused whole
🧾 More detailed exported logs: the order of broker reports, how long each check and request took, why a flat sync was held, and the exact network reason when a connection fails after login (never tokens); the Connections page error shows the reason too

⚠️ The copy fixes above are verified in simulation only (including randomized market-driven copy runs), not yet reproduced on a real Demo account

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Open download
2️⃣ Close the app and replace the old EXE with the new one in the same folder, **keeping the data folder** (back it up first); connections, groups and settings are kept
3️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v1.8.0 (2026-10-29)

## 简体中文

🎉 冒险岛复制软件 VIP Copy 更新至 **v1.8.0**！

🛠️ **问题修复**
✅ 跟单 OSO 的止盈止损不再被误撤：同一合约上有两组 OSO、其中一组入场先成交时，跟随账户已成交那组的止盈止损曾被当作“超出持仓的退出单”撤掉（日志 `exit-capacity`）。现在每组 OSO 的止盈止损分开计算，未激活的保护单不占用另一组的额度；依据不足时保留保护单，不发撤单。⚠️ 尚未在真实 Demo 上复现验证
✅ 主账户不开 ATM、手动挂出的反向止盈（或止损）不同步到跟随账户的问题已修复：跟随账户的成交台账错开后按券商持仓自动校准（`risk-ledger-realigned`），之前卡住的止盈止损和平仓同步随之恢复
✅ 隔夜持仓的止盈止损不同步的问题已修复：跨交易日后按账户实际持仓核实，新的止盈止损以隔夜数量为上限复制；核实不了时等待并在日志中说明原因
✅ 连接短暂未同步、查询超时或限流时，主单不再直接记为漏单：重连后仍在挂的主单会重新跟单，查询失败会重试
✅ 跟单引擎内部处理出错时，不再断开连接或删除已保存的登录
✅ 结果未知的下单：连续两份完整快照都确认券商没有收到时，才用新请求重新跟单，绝不原样重发

🆕 **新功能**
🏷️ **账户名称备注**：在账户页给账户起本地备注名，可搜索，不影响券商名称、下单身份和跟单绑定
👥 跟单组表的成员行标出「主账户」「跟随账户」身份
🎨 **新增 WinUI 3（Fluent）主题**：在 `data/config.json` 写入 `{"skin": "fluent"}` 开启；Material Design 3 主题已移除，旧设置自动回到海岛皮肤
💻 **笔记本高缩放适配**：窗口按所在屏幕的工作区调整大小，放不下时整页滚动，对话框按钮始终可见

🧪 **默认关闭的功能**（在 `data/config.json` 中开启）
🔌 `mt5.enabled`：本机 MT5 EA 与 Tradovate 双向跟单，必须逐条配置合约、手数和价格映射（见 `docs/mt5.md`）
🌐 `vest.enabled`：实验性 Vest 网页连接，仅完成模拟验证（见 `docs/vest.md`）
🔁 `reverseCopy.enabled`：双账户反向跟单（一主一从，买卖方向反向，止盈止损互换）
📝 MT5、Vest 合约映射改为逐条表单填写

🚧 **开发中**
「手动下单」页仍在开发，默认隐藏；在 `data/config.json` 写入 `"showManualOrders": true` 可提前试用（图表、合约选择、自选行情、连续合约、带止盈止损的下单和拖动改单）。隐藏时，当前组的「请求记录」「全平任务」在跟单组页的页签里。

⬆️ **如何更新**
1️⃣ 软件内打开「设置 → 关于与更新」，点「检查更新」→「前往下载」
2️⃣ 关闭软件，用新 EXE 替换原目录里的旧 EXE，**保留 data 文件夹**（建议先备份），连接、跟单组和设置都会保留
3️⃣ 重新打开后，跟单组处于停止状态，需要手动启动

🔒 **隐私**：除连接的交易平台、版本更新检查和你自己开启的微信推送外，软件不向外发送数据。开启推送后，推送内容（账户名、合约、价格等）会经过并保存在 Server酱 的服务器上。

📋 使用中遇到 bug，请到「冒险岛 DC - 复制软件频道」反馈。感谢 Mind2Money 完成开发 🙏
📥 下载地址：https://propfirmvip.com/vipcopy

⚠️ **免责声明**：本软件在运行过程中可能因网络不稳定或硬件问题而出错，复制到多个账户会同时放大盈利和亏损。网络中断、订单延迟、拒绝或部分成交、平台变化和程序缺陷都可能使跟随账户与主账户不一致，监控全部账户仍是使用者的责任。

## English

🎉 冒险岛 VIP Copy (PropFirmVIP Tradovate) is now **v1.8.0**!

🛠️ **Fixes**
✅ An OSO copy's target and stop are no longer cancelled by mistake: with two OSOs on one contract and one entry filled first, the follower's target and stop of the filled one could be cancelled as exits beyond the position (logged `exit-capacity`). Each OSO's target and stop now count separately, inactive legs take nothing from another OSO, and without enough evidence the protection stays. ⚠️ Not yet reproduced on a real Demo account
✅ Fixed targets (or stops) the leader placed by hand without an ATM not being copied: a follower's drifted execution ledger now realigns to the broker position (`risk-ledger-realigned`), releasing the targets, stops and flat-sync closes that waited behind it
✅ Fixed targets and stops of positions carried overnight not being copied: carried positions are verified from the account, and new targets and stops are capped by the carried quantity; when that cannot be verified they wait and the log says why
✅ A connection briefly out of sync, a lookup timeout or a rate limit no longer marks a leader order as missed: still-working leader orders are copied after the reconnect, and failed lookups are retried
✅ An internal error in the copy engine no longer ends the connection or removes the saved login
✅ A placement with an unknown outcome is copied again with a fresh request only after two complete snapshots show the broker never received it; it is never resent as it was

🆕 **New**
🏷️ **Account name notes**: give an account a local display name on the Accounts page; searchable, without changing broker names, order routing or copy bindings
👥 Member rows of the copy-group table show "Leader" / "Follower"
🎨 **New WinUI 3 (Fluent) theme**: turn it on with `{"skin": "fluent"}` in `data/config.json`; the Material Design 3 theme is removed and its saved setting falls back to the island skin
💻 **Laptop scaling**: windows fit the work area of their screen, pages scroll instead of being cut off, and dialog buttons stay visible

🧪 **Off by default** (enable in `data/config.json`)
🔌 `mt5.enabled`: a local MT5 EA copying to and from Tradovate, with mandatory contract, lot and price mappings (see `docs/mt5.md`)
🌐 `vest.enabled`: an experimental Vest web connection, verified in simulation only (see `docs/vest.md`)
🔁 `reverseCopy.enabled`: two-account reverse copying (one leader, one follower; directions inverted, targets and stops swapped)
📝 MT5 and Vest contract mappings are now filled in field by field

🚧 **In development**
The Manual orders page is still being developed and is hidden by default; `"showManualOrders": true` in `data/config.json` shows it for early testing (chart, contract picker, watchlist, continuous contracts, orders with TP/SL and drag-to-modify). While it is hidden, the current group's Request history and Flatten tasks are tabs of the group page.

⬆️ **How to update**
1️⃣ In the app, open Settings → About & updates, then Check for updates → Open download
2️⃣ Close the app and replace the old EXE with the new one in the same folder, **keeping the data folder** (back it up first); connections, groups and settings are kept
3️⃣ After the restart, copy groups stay stopped until you start them

🔒 **Privacy**: apart from the trading platforms you connect, the update check and the WeChat pushes you turn on yourself, the app sends no data anywhere. With pushes on, their content (account names, contracts, prices) passes through and is stored on Server酱's servers.

📋 Report bugs in the 冒险岛 Discord copy-software channel. Thanks to Mind2Money for building it 🙏
📥 Download: https://propfirmvip.com/vipcopy

⚠️ **Disclaimer**: network or hardware problems can make the software fail, and copying to several accounts magnifies gains and losses alike. Network interruptions, delayed, rejected or partly filled orders, platform changes and program defects can leave followers out of step with the leader; monitoring every account remains the user's responsibility.

## v1.7.0 (2026-10-24)

## 简体中文

网页登录可以记住账号密码：每个连接使用自己固定的独立浏览器配置（保存在数据目录），不再在登录后删除。Edge/Chrome 自带的「保存密码」和 Tradovate 的网站数据保留在其中，之后的网页登录会自动填写账号密码；程序不读取、不保存密码。
首次登录成功后窗口保持打开，等待浏览器的保存提示：关闭窗口、浏览器写入密码库或 60 秒后自动关闭；浏览器写入过一次后，之后的登录很快自动关闭。等待期间连接状态显示「等待保存密码」。
连接页新增「清除记住的登录」按钮和「记住登录」列；删除连接时一并删除该连接的浏览器配置。该连接的登录窗口仍开着时，不会再次启动或删除它。

修复：在图表上移动独立的止盈/止损单（撤旧单再挂新单）后，部分跟随账户可能收不到新的止盈或止损。原因是程序撤单后核对最终成交量时，会断开并重连账户数据连接；在重连的约一两秒内，补挂的保护单被当作「未同步」而放弃，同期主账户新挂的单也被记为「断线期间遗漏」。现在核对改为另开一条临时连接读取快照，原连接保持在线、照常推送和下单，快照与期间收到的事件合并后临时连接即关闭。真实断线时的处理不变。
跟随单在发送前被拒（连接未同步、对冲或日盈亏上限等拦截）时，日志新增「跟随单未发送」记录及原因代码，订单面板「本轮未发送，原因见日志」现在有对应记录。
挂单的止盈止损现在会提前出现在跟随账户里：主账户给尚未成交的挂单补上止盈或止损时，程序撤销跟随账户尚未成交的入场单，把入场和止盈止损作为一个 OSO 重新挂出；止盈止损处于未激活（Suspended）状态，入场成交后才生效。重挂会让限价入场失去原来的排队位置；从撤单到重挂，需要等撤单生效并核对最终成交量（通常一到几秒），这期间跟随账户没有入场单。如果这期间入场单有成交，已成交部分照旧在成交后挂出止盈止损，被撤掉的剩余数量不再补挂，日志会记录。重挂会被拒绝时（单笔上限、对冲、日盈亏上限等），保留原入场单，止盈止损照旧等成交后再挂。主账户一次性下出的带止盈止损挂单本来就按 OSO 复制，行为不变。
新增微信推送（Server酱）：在设置中保存 SendKey（Windows 加密保存，之后只显示前后几位）并打开推送后，成交（开仓、加仓、减仓、平仓、止盈、止损）、下单/撤单/改单、异常与安全提醒、跟单组启停会推送到微信；每类事件和账户范围（主账户和跟随账户、只推主账户、所有已连接账户）都可在设置中选择。推送内容包含账户名、合约、方向、数量和价格，指令类提醒写明是哪个请求（改单、撤单或平仓，订单号、类型、价格、数量）和券商给出的原因；消息保存在 Server酱 的服务器上。同一笔交易在各账户的事件合并成一条，异常提醒立即发送；同一原因的提醒 30 分钟内只推一次，每个结果未知的请求都会推送；Server酱 拒绝推送（如 SendKey 无效或当日额度用完）时当天停止推送并在设置中显示原因。默认关闭，模拟模式不推送。
修复：主账户撤销未成交的带止盈止损挂单时，跟随账户中对未激活止盈止损的改单（券商先挂起，等入场成交再执行）会被券商停止（ExecutionStopped），日志原先记为「指令被拒」警告。现在止盈止损随入场单一起撤销、且没有成交时，这类改单记为「已被取代」（普通信息，不推送）；撤单还在进行时先等待，超过确认时限仍记为被拒；止盈止损仍在而改单被停止时，照旧记为被拒。
跟单组页改版：每组先列一行组名（主题色、较大字号、加粗）和组的运行状态，主账户（粗体）和跟随账户（常规字体）以树形连线列在其下。原「操作」按钮改为组行上的「停止」/「实盘启动」按钮（实盘启动仍需输入完整组名）和「⋯」（组的运行状态与其余操作：全平当前组、编辑、账户身份核对、重新核对状态、删除跟单组）。折叠箭头现在收起整组成员。

## English

Browser login can remember the username and password: each connection signs in through its own fixed, isolated browser profile in the data folder instead of a temporary one. Edge/Chrome's own "save password" and Tradovate's site data stay there, so later logins fill in the username and password; the application neither reads nor stores the password.
After the first sign-in the window stays open for the browser's save prompt and closes when you close it, once the browser writes its password store, or after 60 seconds; once the browser has written it, later logins close shortly after sign-in. The connection shows "Saving password" meanwhile.
The Connections page adds "Forget saved login" and a "Saved login" column; removing a connection deletes its profile. A profile whose login window is still open is neither launched into nor deleted.

Fixed: after a standalone target or stop was moved on the chart (the old order cancelled, a new one placed), a follower could miss the new target or stop. Checking a cancelled order's final quantity disconnected and reconnected the account data connection; during those one or two seconds a released protective order was dropped as "not synchronized", and an order the leader placed meanwhile was logged as missed while disconnected. The check now reads its snapshot on a separate temporary connection: the existing connection stays up, keeps delivering events and accepts orders, and the temporary connection closes once its snapshot is merged with the events received meanwhile. Real disconnects are handled as before.
A follower order refused before sending (connection not synchronized, hedge or daily-limit guard) now writes "Follower order not sent" with its reason code, so the order board's "Not sent this run; see the log" has a matching entry.
A pending order's target and stop now show on the follower right away: when the leader adds a target or stop to an unfilled pending entry, the follower's unfilled entry is cancelled and placed again together with them as one OSO; the target and stop stay inactive (Suspended) until the entry fills. The new placement loses a limit entry's queue position, and between the cancel and the new placement (the cancel taking effect plus a final-quantity check, typically one to a few seconds) there is no follower entry. If the entry executes meanwhile, the filled quantity gets its target and stop after the fill as before, the cancelled remainder is not placed again, and the log records it. When the new placement would be refused (size limit, hedge or daily-limit guard), the resting entry is kept and its target and stop still wait for the fill. Pending orders the leader places with their target and stop in one request were already copied as an OSO and are unchanged.
New WeChat pushes (Server酱): after saving a SendKey in Settings (encrypted with Windows; only its first and last characters are shown again) and turning pushes on, fills (opens, adds, reductions, closes, targets and stops), orders (placed, cancelled, changed), alerts and group starts and stops are pushed to WeChat; each event kind and the accounts (leaders and followers, leaders only, or all connected accounts) can be chosen in Settings. Pushes include account names, contracts, sides, quantities and prices, a request alert names the request (change, cancel or close; order, type, prices, quantity) and the broker's reason, and pushes are stored on Server酱's servers. One trade's events across accounts make one message and alerts go out at once; an alert repeating for the same cause goes out at most once per 30 minutes, while every unknown request outcome is pushed; when Server酱 refuses a push (for example an invalid SendKey or a used-up daily quota), pushes stop for the day and Settings shows the reason. Off by default; simulation never pushes.
Fixed: when the leader cancelled an unfilled pending entry with a target and stop, the broker stopped (ExecutionStopped) the follower's changes to the inactive target and stop that it was holding until the entry filled, and the log reported them as refused requests. Now, once the target and stop have been cancelled with their entry without executions, such a change is logged as superseded (information, no push); while the cancel is still arriving it waits, and at the confirmation deadline it is still a refusal. A change stopped while the target or stop remains is a refusal as before.
Copy groups page redesign: each group starts with its own row (the name in the accent color, larger and bold, with the group's run state); the leader (bold) and the followers (regular) hang below on tree lines. The Actions button became a Stop / Start live button on the group row (Start live still asks for the exact group name) and a ⋯ button for the group's state and its other actions (flatten this group, edit, account identity review, reconcile, delete group). The fold arrow now folds all of a group's members.

## Commits

- test: let placement events land before a broker reports copies unacknowledged (d606b76)
- chore: release v1.7.0 (e7867a7)
- feat: give each copy group its own row with a start/stop button (2751f24)
- fix: key push alerts on every reason field and each unknown request (d0eb881)
- fix: settle stopped held bracket changes and sharpen push alerts (a1745f3)
- fix: push a repeating alert once per window (e6c2883)
- feat: push account activity to WeChat through Server酱 (1153714)
- feat: place a pending entry's late target and stop as an inactive OSO (0d877c7)
- fix: read evidence snapshots beside the live stream (21cd157)
- feat: remember the browser login per connection (2fe5584)
- chore: point updatesInfo at v1.6.2 (7b2a4c9)

## v1.6.2 (2026-10-23)

## 简体中文

跟单组页改为一张表列出全部跟单组：每组主账户行显示组名、主账户、运行状态及自己的净值与盈亏，跟随账户以树形连线缩进列在其下，可点箭头折叠；主账户行的「操作」按钮弹出该组的状态与全部操作（实盘启动/停止、全平、编辑、账户身份核对、重新核对、删除）。页面横幅与组卡片移除，工具栏只保留当前组选择（作用于规则与计划页签）、刷新和新建。
所有表格的数值列表头改为与数值一起右对齐。
「操作」弹出层支持键盘：打开时焦点落在第一个可用操作上，Esc 关闭并回到「操作」按钮；折叠箭头可用 Tab 聚焦。点表格任一行也会把该行所属组设为当前组。
窗口可以缩到最小尺寸以下：小于 880×600 时整个工作区（含字体）等比缩小而不是裁切。跟单方式与合约映射拆成两列。

## English

The group page lists every group in one table: each leader row shows the group name, the leader account, the run state and its own equity and P&L, its followers hang below on drawn tree lines and fold with the chevron, and the row's Actions button opens the group's state and every action (start live/stop, flatten, edit, identity review, reconcile, delete). The page banner and group card are gone; the toolbar keeps the current-group selector (for the rule and schedule tabs), refresh and new group.
Numeric column headers in every table are right-aligned over their values.
The Actions popup works from the keyboard: the first available action takes focus, Escape closes it and returns to the Actions button, and the fold chevron is reachable with Tab. Selecting any row also makes its group current.
The window can shrink below its minimum: under 880×600 the whole workspace, fonts included, scales down instead of clipping. Copy mode and contract mapping are separate columns.

## Commits

- chore: release v1.6.2 (2646e0d)
- feat: keyboard access for the Actions popup and row-driven current group (68db65f)
- feat: list every copy group in one member tree with an Actions popup (a62bab2)
- feat: compact group page, member tree with the leader, and workspace scaling (2d54508)
- chore: point updatesInfo at v1.6.1 (654081e)
- test: allow the DPAPI round trip two minutes on slow CI runners (f2cb092)

## v1.6.1 (2026-10-22)

## 简体中文

高缩放比例的笔记本：窗口启动时不再超出屏幕（默认尺寸放不下就最大化，最小尺寸降为 880×600）；显示密度新增默认的「跟随窗口」，较小或较矮的窗口自动使用紧凑模式；侧栏品牌名过长时换行显示。
跟单组编辑器的主账户与跟随账户下拉框显示账户净值、同步状态以及该账户已在哪些跟单组中担任主账户或跟随（未加入则标明）。
修复 Pine 策略市价入场模式下“一笔交易结束后下一笔不下单”的问题：同一入场 ID 的新交易在前一笔仍在与券商核对（止损/止盈是否真的成交）时，其模拟成交被当成旧记录的成交而丢弃，账户空仓而模拟持仓。现在每条镜像记录记住所属交易序号，新交易的市价入场等旧交易核对完成（未成交的真实出场先按市价平掉）后再发送；预挂单模式下在挂单送达券商前就成交的模拟入场同样按市价入场，并记为 `ENTRY_FILLED_BEFORE_RESTING`。
修复下单后紧接着的多余改价：`math.round_to_mintick` 与按跳数计算的止盈止损价带有二进制浮点残差（如 4089.1000000000004），券商回报 4089.1 时被当作价格变化而重复改价，导致 CONFIRMATION_TIMEOUT、`MODIFY_UNCONFIRMED` 与 ExecutionStopped 拒绝。现在这些价格按合约最小跳动取整，镜像发送和比较的价格也按跳动对齐。
修复市价入场的 OSO（入场＋止盈＋止损）复制到跟随账户后保护单被软件自己撤掉的问题：跟随账户的 OSO 刚提交、券商仍报告为 PendingNew 时，若恰好赶上核对（启动后每 30 秒一次）或主账户改单，退出容量按“入场未成交、保护单未挂起”算成 0，两条保护单以 `exit-capacity` 撤销，持仓失去保护。现在券商确认前的 OSO 保护单、以及入场成交已到而持仓回报未到时的保护单，不再按容量改小或撤销；容量撤单在发送前会重新核对。

## English

Laptops at high scaling: the window no longer starts larger than the screen (it opens maximized when the default size does not fit; the minimum is now 880×600), the new default density "Follow window" switches small or short windows to compact automatically, and a long brand name wraps in the sidebar.
The copy-group editor's leader and follower drop-downs show each account's equity, sync state and the groups it already leads or follows (or that it is in none).
Fixed Pine strategies in market entry mode not placing the next trade after one ended: when the script re-entered under the same entry id while the earlier trade was still being verified against the broker (did its stop or target really fill?), the new simulated fill was taken for the old record's and dropped, leaving the account flat while the emulator held a position. Every mirror record now remembers the trade serial it mirrors; the new trade's market entry waits until the ended trade is settled (an unfilled real exit is closed at market first) and is then sent. In resting mode a simulated entry that fills before its order reached the broker now enters at market the same way, noted as `ENTRY_FILLED_BEFORE_RESTING`.
Fixed the spurious price changes sent right after an entry: `math.round_to_mintick` and tick-based profit/loss levels carried binary floating-point residue (4089.1000000000004) that looked like a changed price once the broker reported 4089.1, causing CONFIRMATION_TIMEOUT, `MODIFY_UNCONFIRMED` and ExecutionStopped rejections. These prices now snap to the contract tick, and the mirror sends and compares tick-aligned prices.
Fixed the app cancelling the follower's protection of a copied market-entry OSO (entry with target and stop): when a reconciliation (every 30 seconds after a start) or a leader change ran while Tradovate still reported the just-placed OSO as PendingNew, the exit capacity was read as zero (entry unfilled, brackets not yet suspended) and both brackets were cancelled as `exit-capacity`, leaving the position unprotected. OSO brackets the broker has not acknowledged yet, and protection whose entry fill arrived before the position report, are no longer shrunk or cancelled for capacity; a capacity cancel is checked again just before it is sent.

## Commits

- chore: release v1.6.1 (447fe11)
- test: defer a source change made while the follower OSO is unacknowledged (5a26698)
- fix: keep native OSO brackets the broker has not acknowledged yet (3a459b0)
- feat: fit small logical screens (laptops at high scaling) (3c50125)
- feat: show equity, sync state and group membership in the group editor account lists (5e38b95)
- fix: place the next Pine market entry after a trade ends and stop residue modifies (e96d317)
- chore: point updatesInfo at v1.6.0 (a15b7e2)

## v1.6.0 (2026-10-22)

## 简体中文

浮盈浮亏改按平仓方向的买卖价计算：多头按买一价、空头按卖一价标记，不再使用最新成交价（最新成交可能落在价差另一侧，市价平仓的实际成交会低于按最新成交价估算的数值）。
缺少该侧报价时持仓视为未标记（等待行情），日盈亏上限改用券商资金快照判断，不会用最新成交价顶替；只含最新成交的报价沿用上一次的买卖价。
日盈亏上限的触发记录新增触发时各持仓的标记方向、标记价、最新成交价与持仓均价，便于与平仓结果比对。

软件加固：改为专有许可（不再是 AGPL）。私有引擎在构建期先混淆改名再 AES-256-GCM 加密，运行时在可执行文件内解密，公开发布不含可读源码；每次构建产出的反混淆
sourcemap 作为私有“map 表”，只随私有仓库发布保留，绝不进入公开更新源。首次启动新增许可协议确认（拒绝即退出），接受记录带版本与时间戳。构建默认用 PowerShell 对可执行文件自签名（自签名不受信任，SmartScreen 仍会提示未知发布者；可用 `BT_SIGN_PFX`/`BT_SIGN_THUMBPRINT` 换真证书，或 `BT_SIGN=off` 关闭）。可执行文件经单文件压缩与 gzip 引擎覆盖层压缩，体积约 108MB。

产品名统一为 PropFirmVIP Tradovate：可执行文件为 `PropFirmVIP-Tradovate.exe`，引擎为 `PropFirmVIP-Tradovate.Engine.exe`，窗口标题、通知、浏览器登录临时目录、诊断日志文件名与
`%LOCALAPPDATA%\\PropFirmVIP-Tradovate` 偏好/引擎缓存目录随之更名（旧目录的 desktop.json 首次启动时自动沿用）。

修复网页登录成功后因“登录浏览器清理未完成”而登录失败的问题：浏览器关闭后先以调试端口确认已退出，只有端口仍响应或文件持续占用时才调用 PowerShell
进程清理，因此 PowerShell 被拦截、缓慢或损坏的电脑也能完成登录；临时目录删除会在占用期间限时重试。浏览器已关闭而目录暂时删不掉时，登录照常完成，
连接页列出该目录，可以管理员身份删除（UAC 确认）或打开所在文件夹手动删除；每次启动和网页登录前自动重试。浏览器仍可能在运行时仍判登录失败。
登录失败与目录残留会写入操作日志（只含原因代码和目录随机名，不含本机路径）。

## English

Open P&L is now marked at the side a market close would take: a long at the bid, a short at the offer, no longer the last trade (which can print
on the far side of the spread and overstate what the close realizes). A quote missing that side leaves the position unmarked (awaiting quotes) and
the daily limit falls back to the broker's funds snapshot; the last trade never stands in, and a trade-only quote keeps the last known sides.
The daily-limit breach entry now records each position's side, mark, last trade and average price at the trigger for comparison with the close.

Hardening: relicensed to proprietary (no longer AGPL). The private engine is obfuscated then AES-256-GCM encrypted at build time and decrypted inside the
executable at run time, so public releases carry no readable source; each build's de-obfuscation sourcemaps are the private map, kept for the private repository
release only and never shipped to the public update feed. First run now requires accepting the license agreement (declining exits), recorded with version and
timestamp. The build self-signs the executable by default via PowerShell (self-signed certificates are untrusted, so SmartScreen still warns; set
`BT_SIGN_PFX`/`BT_SIGN_THUMBPRINT` for a real certificate or `BT_SIGN=off` to skip). The executable is compressed — a compressed single-file bundle and a
gzip engine overlay — to about 108MB.

The product is now PropFirmVIP Tradovate everywhere: the executable is `PropFirmVIP-Tradovate.exe`, the engine `PropFirmVIP-Tradovate.Engine.exe`, and the window title,
notifications, browser-login profile folder, diagnostic log file name and the `%LOCALAPPDATA%\\PropFirmVIP-Tradovate` preferences/engine cache follow
(a desktop.json left by the BatchTradovate-named builds is adopted on first start).

A completed browser login no longer fails with "login browser cleanup did not finish": after the browser closes, its debug port confirms
the exit, and the PowerShell process cleanup runs only when that port still answers or files stay busy, so hosts where PowerShell is blocked,
slow or broken can sign in. Removing the temporary folder retries busy files for a bounded time. When the browser has closed but the folder
cannot be removed yet, the login completes and the Connections page lists the folder with administrator removal (UAC confirmation) and
an Open folder action; every start and browser login retries it. A browser that may still be running still fails the login. Failed logins
and leftover folders are journaled with cause codes and the folder's random name, without local paths.

## Commits

- fix: make the release build pass on CI (af317da)
- chore: release v1.6.0 (908ea02)
- docs: update hardening notes for self-signing and compression (60f4455)
- perf: gzip the engine overlay to shrink the executable (902b4aa)
- feat: mark open P&L at the closing side (bid for longs, offer for shorts) (58929c9)
- feat: self-sign the executable by default via PowerShell (f059ba2)
- perf: compress the single-file bundle to shrink the executable (90e5d98)
- docs: add the first-run license screenshot and README note (53ad29c)
- docs: document the hardening (license, engine encryption, map, EULA, signing) (6376064)
- feat: wire optional Authenticode code signing into the build (5648af1)
- feat: gate first run on accepting the proprietary license (6122197)
- feat: emit the private de-obfuscation map beside the executable (39c3050)
- feat: obfuscate engine sources and emit a private sourcemap (9123638)
- feat: encrypt embedded engine assets with AES-256-GCM at build (9ec6cb3)
- fix: tolerate slow loopback refusals when confirming the login browser closed (5be8e80)
- chore: relicense from AGPL-3.0 to proprietary (15e3605)
- fix: keep browser logins when only the profile folder is left (5e012c0)
- chore: stamp log exports with the propfirmvip-tradovate format id (1e281bc)
- chore: point updatesInfo at v1.5.1 (e5c15a3)
- feat: rename the product to PropFirmVIP Tradovate (0870738)

## v1.5.1 (2026-10-22)

## 简体中文

桌面只保留实盘：跟单组、手动面板、Webhook、Pine 策略与定时计划不再提供演练选项，启动均需输入完整组名，建议先用小手数核对；
启动提醒不再要求开启 2FA。应用图标改为企鹅；发布文件改名为 `PropFirmVIP-Tradovate-vX.Y.Z-windows-x64.exe`。

## English

The desktop is live only: copy groups, the manual panel, Webhook, Pine strategies and schedules no longer offer a dry run;
every start needs the exact group name, so verify with a small size first. The startup reminder no longer asks for 2FA.
The application icon is the penguin; release assets are named `PropFirmVIP-Tradovate-vX.Y.Z-windows-x64.exe`.

## Commits

- chore: release v1.5.1 (d907990)
- feat: live-only desktop and the penguin application icon (6f57fae)
- feat: drop the 2FA advice and name release assets PropFirmVIP-Tradovate (77638d5)
- docs: add the PropFirmVIP-styled copy of the user guide (6a4612c)
- docs: propfirmvip customized (f9adaf0)
- docs: add the illustrated Chinese user guide (f92e25e)
- chore: point updatesInfo at v1.5.0 (3f9d766)

## v1.5.0 (2026-10-22)

## 简体中文

品牌声明：每个页面底部新增 `© PropFirmVIP 冒险岛 https://propfirmvip.com/` 版权行（点击打开品牌网址），关于页新增
提供方、技术支持与永久免费声明；两者来自皮肤清单的 `brand.copyright` / `brand.notice`，`data/config.json` 的 `brand` 可覆盖。

海岛皮肤素材调整：侧栏角色改用不拿地图的冒险熊，左上角头像改用用户提供的小熊贴纸；页眉横幅重新绘制，去掉右侧小屋，
右下角改为一只头朝左的手绘小蓝龙，页眉卡片在高窗口下加高到 180 DIP 以显示完整画面。
皮肤清单新增 `header.band`（页眉图的竖向显示区间）、`header.height`（页眉卡片最小高度）、`header.crop`、
`header.mirror`、`header.figureHeight`、`images.headerFigure`（可叠放的小立绘）和 `crops`（按比例裁切某张图片）。

## English

Brand statements: every page ends with the `© PropFirmVIP 冒险岛 https://propfirmvip.com/` copyright line (it opens
the brand address) and the About page shows the provider, support and free-of-charge notice; both come from the
skin manifest's `brand.copyright` / `brand.notice` and `data/config.json` `brand` can override them.

Island skin assets: the sidebar mascot now uses the bear without the map, the top-left avatar is the
user-supplied bear sticker, and the header banner is repainted without the house, with a small hand-drawn blue dragon facing left at the bottom
right; the header card grows to 180 DIP in tall windows so the whole scene shows. The skin manifest gains
`header.band` (vertical band of the header picture), `header.height` (minimum header card height),
`header.crop`, `header.mirror`, `header.figureHeight`, `images.headerFigure` (a small overlaid figure) and
`crops` (relative crops of a picture).

## Commits

- chore: release v1.5.0 (c3ee6ed)
- feat: brand copyright footer on every page and a provider notice on the About page (1f465d4)
- feat: use the supplied bear sticker as the island brand avatar (7e9b18e)
- feat: repaint the island header banner with a hand-drawn dragon (456ab69)
- feat: map-free bear, bear-head avatar and a pixel dragon in the island skin (8480bf8)
- chore: point updatesInfo at v1.0.1 (bbc2e75)

## v1.0.1 (2026-10-22)

## 简体中文

账户页默认折叠「未同步」账户，工具栏的「展开未同步账户 N」按钮可展开或收起；搜索时始终显示全部匹配账户，
点击针对未同步账户的提醒时会自动展开。

## English

The Accounts page folds unsynced accounts by default; the toolbar's "Show N unsynced" button expands or
hides them, a search always shows every match, and opening an alert for an unsynced account expands them.

## Commits

- chore: release v1.0.1 (583fa46)
- feat: fold unsynced accounts on the Accounts page until expanded (24bdce3)
- chore: point updatesInfo at v1.0.0 (4c4ab86)

## v1.0.0 (2026-10-22)

## 简体中文

重新组织桌面界面：侧边栏按配置顺序分为准备（连接、账户）、配置（跟单组）、运行（总览、订单对照、手动下单）和
扩展（Webhook、Pine 策略、活动日志、设置）四组，可手动或在窄窗口自动收起为图标栏。新增「总览」页，汇总五项指标、
正在运行的全部入口（含模式与开始时间）、需要处理的提醒和最近活动；顶部状态条在每个页面显示运行中的跟单组与入口及计划倒计时，
底部状态行分别显示最近操作结果和数据更新时间。跟单组页改为一组一卡（状态、开始时间、跟随统计、操作）加跟随账户、跟单规则、
定时计划、新闻日历、计划记录页签；手动下单、Webhook 与 Pine 策略各自成页，长说明改为「说明」按钮。
新增皮肤：默认使用内置的海岛冒险皮肤（应用名「冒险岛VIP Copy」，左上角带 PropFirmVIP 链接按钮），Material 3 隐藏且不显示明暗切换；
设置页默认不显示皮肤选项；`data/config.json` 写入 `{"showSkinSetting": true}` 后即可在设置内自选 Material 3、海岛冒险或
`data/skins/<名称>/skin.json` 的自定义皮肤，该文件还可选填 `skin`、`theme` 和覆盖品牌文字与链接的 `brand`。
皮肤只改变颜色、圆角、品牌文字、品牌链接和装饰图片。

「关于与更新」页移除了发布页和项目源码按钮，新增 Author / Contributor（github.com/Mind2Money）链接；检查更新改为读取
公开更新仓库 Mind2Money/PropfirmVIPCopyUpdates（子仓库 `updatesInfo/`）的 `updates.json`，发现新版本时显示该版本的下载页，
并可打开更新日志。发布 `vX.Y.Z` 时 CI 会把同一可执行文件同步发布到该公开仓库并更新 `updates.json` 与 `CHANGELOG.md`
（需要 `UPDATES_TOKEN` 密钥），本地可用 `npm run release:updates -- vX.Y.Z <exe>`。

浮盈浮亏改为按行情长连接逐秒计算：账户同步后以同一令牌连接 md-demo/md 行情 WebSocket，只订阅有持仓的合约，
按「净持仓 ×（最新成交价 − 持仓均价）× 核实的每点价值」计算并显示行情时间；桌面最多每秒刷新一次。
新增「今日盈亏」列（当日已实现 + 浮盈浮亏）。券商拒绝行情、行情中断或每点价值未核实时退回 30 秒券商快照并说明原因；
净值和保证金仍只来自券商快照，不用行情推算。

新增按账户设置的日盈利目标 / 日亏损上限：每个报价、余额变化和资金快照都会核对；每个券商交易日首次触及即撤销该账户活动订单、
市价平仓并锁定当日新开仓（减仓、撤单仍允许，锁定的跟随账户复制被拒绝并记录），交易日切换、删除或重新保存规则后解锁。
平仓请求发送前持久化、只凭券商回报确认、未知结果不重发；可选「仅提醒」模式。规则持久保存并绑定账户身份，
实盘自动平仓规则保存时须输入完整账户名。

新增「Pine 策略」交易入口：在程序内运行 Pine Script v4–v6 的 strategy() 脚本，K 线来自 Tradovate 行情流，
历史 K 线预热后按收盘（或脚本声明的逐笔）执行；内置撮合模拟器按 TradingView 规则成交，
每个已选账户把入场单与止盈止损作为券商端括号单镜像下单，之后的出场价变化改括号腿，撤单同步撤销。
模拟与真实成交持续比对：模拟已出场而券商括号单未成交时按市价平仓一次；券商拒绝、结果未知、行情断开、脚本错误、
跟单组变化都停止运行且不重发；手动停止撤销本次挂着的入场单。重启后策略保持停止。
新增 `node scripts/pine-replay.mjs`，用 CSV K 线回放脚本并与 TradingView 交易列表对照。
策略可选「触发后市价进场 + OCO」入场方式：券商端不挂入场单，模拟成交入场时按市价进场并附带止盈止损括号单。

编辑和删除跟单组不再要求重新连接、同步全部账户或核对账户身份：离线账户跳过检查，已同步账户仍有持仓或活动订单时照旧拒绝。
无法核实为空仓的旧映射以“未核实”归档，继续观察券商回报直到平台显示订单结束，不发送任何请求。
删除连接只要求相关跟单组已停止且没有发送中的请求，不再检查账户持仓和订单。

新增券商订单与指令标签诊断日志：保存关联账户收到的 `orderVersion.text` 和 `command.clOrdId`，
即使跟单组已停止也会记录，并在操作日志摘要中直接显示对应标签。

修复 TradingView 组合单仅在入场腿携带 `GTD` 到期时间、止盈和止损腿缺少 `expireTime` 时整张 OSO/OCO
被“订单字段无效（expiry）”拒绝的问题。组合腿现在继承同一策略中已验证的到期时间，不使用 `Day` 替代。

删除连接及其账户、保存账户关系不再弹出额外确认；跟单组停止、账户同步、身份指纹和关系冲突校验保持不变。

删除账户页的“账户关系”页签及其关系声明入口；已保存关系、冲突校验和跨环境组启动规则继续保留。

修复日盈亏上限自动平仓已成交、却显示「平仓未完成 · 请核对」的问题。原因：该合约有挂单（如 OCO 括号单）时，
Tradovate 平仓接口先撤单，回执为不带订单号的空 `{}`，之后才下市价平仓单；此前只认带订单号的回执，20 秒后误判为未确认。
现在这类回执的确认条件是：持仓归零，且该合约全部订单已结束、成交量最终；500 毫秒内证据不全时读一次快照。
已结束但仍有未确认步骤的平仓，会在之后的券商回报（或重启后的同步快照）补齐证据时转为完成，期间不发送任何请求；
结果未知的请求仍不会因空仓而被确认。跟单组「全平」与定时平仓改用同一确认规则，不再停在第一个带挂单的账户。

## English

The desktop workspace was reorganized: the sidebar follows the setup order with Setup (connections,
accounts), Configure (copy groups), Run (overview, order board, manual orders) and Extras (Webhook,
Pine strategies, activity, settings), and collapses to an icon rail by hand or in narrow windows. A new
Overview page gathers the five counters, everything that is running (with mode and start time), open
alerts and the latest activity; live-state chips in the top bar show running groups, entries and
schedule countdowns on every page, and the status line reports the last operation's outcome separately
from the data-update time. The group page shows one group's state, start time, follower counts and
actions with tabs for followers, copy rules, schedules, the news calendar and schedule history; manual
orders, Webhook and Pine strategies are separate pages, and long explanations moved behind a Details
button. Skins: the built-in island skin is the default (app name 冒险岛VIP Copy with a PropFirmVIP link
button at the top left); Material 3 is hidden and the light/dark choice disappears with it. Custom skins
load from `data/skins/<name>/skin.json`. Settings shows no skin option until `data/config.json`
contains `{"showSkinSetting": true}`, after which Material 3, the island skin and custom skins can be
chosen there; the file may also set `skin`, `theme` and `brand` overrides for the text and link. A skin
changes colors, radii, brand text, the brand link and decorative pictures only.

The About page drops the release-page and source-repository buttons and adds an Author / Contributor
link (github.com/Mind2Money). The update check now reads `updates.json` from the public feed repository
Mind2Money/PropfirmVIPCopyUpdates (submodule `updatesInfo/`), shows the download page of a newer
release and links the changelog. Publishing a `vX.Y.Z` tag also publishes the same executable to that
public repository and updates its `updates.json` and `CHANGELOG.md` (CI needs the `UPDATES_TOKEN`
secret; locally `npm run release:updates -- vX.Y.Z <exe>`).

Open P&L now follows the market-data stream every second: after synchronization the app connects the
md-demo/md quote WebSocket with the same token, subscribes only held contracts and computes
`net position × (last trade − position average) × verified value per point`, showing the quote time;
the desktop refreshes at most once a second. A **Day P&L** column (realized today + open P&L) was
added. Refused quotes, a quote outage or an unverified point value fall back to the 30-second broker
snapshot with the reason; equity and margins remain broker snapshots only.

Per-account daily profit target / loss limit: evaluated on every quote, balance change and funds
snapshot. The first breach per broker trading day cancels the account's working orders, closes its
positions at market and locks new exposure for the day (reductions and cancels stay allowed; copies
to a locked follower are refused and logged). The lock clears on the next broker day or when the rule
is removed or saved again. Close requests are persisted before sending, confirmed only by broker
evidence and never resent when unknown; an alert-only mode is available. Rules persist, bind the
account identity, and a Live flatten rule needs the exact account name typed.

Added the Pine strategies trading entry: a Pine Script v4–v6 strategy() runs inside the app on bars
from the Tradovate market-data stream, warms up on history and executes at bar close (or on every
tick when declared). The built-in emulator fills orders by TradingView's rules; each selected
account mirrors entries with their take-profit and stop-loss as broker-side brackets, modifies the
legs when exits change and cancels what the script cancels. Simulated and real fills are compared
continuously: an exit filled only in the emulator closes the position at market once; rejections,
unknown outcomes, feed loss, script errors and group changes stop the run without resending, and a
user stop cancels the run's resting entries. Restart leaves strategies stopped.
`node scripts/pine-replay.mjs` replays a script over CSV bars and compares it with a TradingView trade list.
A strategy can enter at market on trigger instead of resting orders: nothing rests at the broker, and the
emulator's entry fill sends a market OSO with the exit levels as brackets.

Editing and deleting a copy group no longer require reconnecting, synchronizing every account or
reviewing account identities: offline accounts are skipped, while a synchronized account that still
holds a position or working order still refuses the change. Mappings that cannot be verified flat
are archived as unverified and observed until broker evidence shows their orders ended; nothing is
sent for them. Removing a connection needs only its groups stopped and no request in flight;
account positions and orders are no longer checked.

Broker order and command tag diagnostics now record `orderVersion.text` and `command.clOrdId` from
associated accounts even while their copy group is stopped, and show the tag directly in the activity
log summary.

Fixed linked orders being refused as “Invalid order field (expiry)” when TradingView supplied a GTD
expiry on the entry leg but omitted it from the take-profit and stop-loss legs. Linked legs now inherit
the one verified strategy expiry instead of being changed to Day.

Removing a connection and its accounts or saving an account relationship no longer requires an extra
confirmation. Group-stop, synchronization, account-fingerprint and relationship-conflict checks remain.

Removed the Account relationships tab and declaration controls from the Accounts page. Persisted
relationships, conflict checks and cross-environment group rules remain active.

Fixed a filled daily-limit flatten being shown as “Flatten incomplete · review”. When the contract
has working orders (such as an OCO bracket), Tradovate's liquidation cancels them first, answers with
an empty `{}` without an order ID and places the market close afterwards; the close was only accepted
with an order ID and timed out as unconfirmed after 20 seconds. Such an acknowledgement is now
confirmed by a flat position with every order of the contract ended and its fills final, with one
snapshot read when that evidence is still missing after 500 ms. A finished flatten whose only gap is
an unconfirmed acknowledged step completes when later broker events, or the snapshot after a restart,
supply the evidence; nothing is sent, and an unknown outcome is still never confirmed by flatness.
Group flatten and scheduled closes use the same rule and no longer stop at the first account with
working orders.

## Commits

- fix: push the update feed with UPDATES_TOKEN instead of the checkout credentials (cb04757)
- fix: make release publishing idempotent and commit the feed on top of origin/main (3a2ae31)
- chore: release v1.0.0 (558b223)
- chore: point updatesInfo at v0.3.0 (e198d25)
- feat: read updates from the public feed repository and sync releases to it (137377a)
- feat: show the skin setting with a one-key data/config.json (85e649c)
- feat: hide the skin setting and let data/config.json choose the skin (308adf9)
- feat: default to the island skin with data/config.json deployment settings (ea8e6d9)
- perf: skip the exposure scan while a daily-limit step is unconfirmed (326448d)
- fix: confirm liquidations Tradovate acknowledges without an order ID (73107e2)
- feat: reorganize the desktop workspace and add picture skins (a5eed3e)
- feat: add a market entry mode to Pine strategies (bf85886)
- test: replace hanging browser cleanup integration (b5a3da0)
- refactor: remove account relationships page (b141b58)
- feat: remove account action confirmations (9698108)
- fix: inherit GTD expiry across linked orders (15e66e2)
- feat: log broker order and command tags (51356e9)
- test: isolate browser cleanup fixture from Node workers (f1984ad)
- fix: keep Pine mirrors following the script and accept live bars under any chart id (8375ee5)
- fix: keep desktop snapshots alive while a Pine run resolves its contract (bf1eb49)
- feat: edit or delete stopped groups without reconnecting or reviewing identities (c7a4282)
- feat: run Pine strategies in-app and mirror their orders to accounts (cf483bd)
- feat: mark open P&L from the quote stream and add per-account daily limits (2370b01)

## v0.3.0 (2026-10-22)

## 简体中文

重新组织桌面界面：侧边栏按配置顺序分为准备（连接、账户）、配置（跟单组）、运行（总览、订单对照、手动下单）和
扩展（Webhook、Pine 策略、活动日志、设置）四组，可手动或在窄窗口自动收起为图标栏。新增「总览」页，汇总五项指标、
正在运行的全部入口（含模式与开始时间）、需要处理的提醒和最近活动；顶部状态条在每个页面显示运行中的跟单组与入口及计划倒计时，
底部状态行分别显示最近操作结果和数据更新时间。跟单组页改为一组一卡（状态、开始时间、跟随统计、操作）加跟随账户、跟单规则、
定时计划、新闻日历、计划记录页签；手动下单、Webhook 与 Pine 策略各自成页，长说明改为「说明」按钮。
新增皮肤：默认使用内置的海岛冒险皮肤（应用名「冒险岛VIP Copy」，左上角带 PropFirmVIP 链接按钮），Material 3 隐藏且不显示明暗切换；
设置页默认不显示皮肤选项；`data/config.json` 写入 `{"showSkinSetting": true}` 后即可在设置内自选 Material 3、海岛冒险或
`data/skins/<名称>/skin.json` 的自定义皮肤，该文件还可选填 `skin`、`theme` 和覆盖品牌文字与链接的 `brand`。
皮肤只改变颜色、圆角、品牌文字、品牌链接和装饰图片。

「关于与更新」页移除了发布页和项目源码按钮，新增 Author / Contributor（github.com/Mind2Money）链接；检查更新改为读取
公开更新仓库 Mind2Money/PropfirmVIPCopyUpdates（子仓库 `updatesInfo/`）的 `updates.json`，发现新版本时显示该版本的下载页，
并可打开更新日志。发布 `vX.Y.Z` 时 CI 会把同一可执行文件同步发布到该公开仓库并更新 `updates.json` 与 `CHANGELOG.md`
（需要 `UPDATES_TOKEN` 密钥），本地可用 `npm run release:updates -- vX.Y.Z <exe>`。

浮盈浮亏改为按行情长连接逐秒计算：账户同步后以同一令牌连接 md-demo/md 行情 WebSocket，只订阅有持仓的合约，
按「净持仓 ×（最新成交价 − 持仓均价）× 核实的每点价值」计算并显示行情时间；桌面最多每秒刷新一次。
新增「今日盈亏」列（当日已实现 + 浮盈浮亏）。券商拒绝行情、行情中断或每点价值未核实时退回 30 秒券商快照并说明原因；
净值和保证金仍只来自券商快照，不用行情推算。

新增按账户设置的日盈利目标 / 日亏损上限：每个报价、余额变化和资金快照都会核对；每个券商交易日首次触及即撤销该账户活动订单、
市价平仓并锁定当日新开仓（减仓、撤单仍允许，锁定的跟随账户复制被拒绝并记录），交易日切换、删除或重新保存规则后解锁。
平仓请求发送前持久化、只凭券商回报确认、未知结果不重发；可选「仅提醒」模式。规则持久保存并绑定账户身份，
实盘自动平仓规则保存时须输入完整账户名。

新增「Pine 策略」交易入口：在程序内运行 Pine Script v4–v6 的 strategy() 脚本，K 线来自 Tradovate 行情流，
历史 K 线预热后按收盘（或脚本声明的逐笔）执行；内置撮合模拟器按 TradingView 规则成交，
每个已选账户把入场单与止盈止损作为券商端括号单镜像下单，之后的出场价变化改括号腿，撤单同步撤销。
模拟与真实成交持续比对：模拟已出场而券商括号单未成交时按市价平仓一次；券商拒绝、结果未知、行情断开、脚本错误、
跟单组变化都停止运行且不重发；手动停止撤销本次挂着的入场单。重启后策略保持停止。
新增 `node scripts/pine-replay.mjs`，用 CSV K 线回放脚本并与 TradingView 交易列表对照。
策略可选「触发后市价进场 + OCO」入场方式：券商端不挂入场单，模拟成交入场时按市价进场并附带止盈止损括号单。

编辑和删除跟单组不再要求重新连接、同步全部账户或核对账户身份：离线账户跳过检查，已同步账户仍有持仓或活动订单时照旧拒绝。
无法核实为空仓的旧映射以“未核实”归档，继续观察券商回报直到平台显示订单结束，不发送任何请求。
删除连接只要求相关跟单组已停止且没有发送中的请求，不再检查账户持仓和订单。

新增券商订单与指令标签诊断日志：保存关联账户收到的 `orderVersion.text` 和 `command.clOrdId`，
即使跟单组已停止也会记录，并在操作日志摘要中直接显示对应标签。

修复 TradingView 组合单仅在入场腿携带 `GTD` 到期时间、止盈和止损腿缺少 `expireTime` 时整张 OSO/OCO
被“订单字段无效（expiry）”拒绝的问题。组合腿现在继承同一策略中已验证的到期时间，不使用 `Day` 替代。

删除连接及其账户、保存账户关系不再弹出额外确认；跟单组停止、账户同步、身份指纹和关系冲突校验保持不变。

删除账户页的“账户关系”页签及其关系声明入口；已保存关系、冲突校验和跨环境组启动规则继续保留。

修复日盈亏上限自动平仓已成交、却显示「平仓未完成 · 请核对」的问题。原因：该合约有挂单（如 OCO 括号单）时，
Tradovate 平仓接口先撤单，回执为不带订单号的空 `{}`，之后才下市价平仓单；此前只认带订单号的回执，20 秒后误判为未确认。
现在这类回执的确认条件是：持仓归零，且该合约全部订单已结束、成交量最终；500 毫秒内证据不全时读一次快照。
已结束但仍有未确认步骤的平仓，会在之后的券商回报（或重启后的同步快照）补齐证据时转为完成，期间不发送任何请求；
结果未知的请求仍不会因空仓而被确认。跟单组「全平」与定时平仓改用同一确认规则，不再停在第一个带挂单的账户。

## English

The desktop workspace was reorganized: the sidebar follows the setup order with Setup (connections,
accounts), Configure (copy groups), Run (overview, order board, manual orders) and Extras (Webhook,
Pine strategies, activity, settings), and collapses to an icon rail by hand or in narrow windows. A new
Overview page gathers the five counters, everything that is running (with mode and start time), open
alerts and the latest activity; live-state chips in the top bar show running groups, entries and
schedule countdowns on every page, and the status line reports the last operation's outcome separately
from the data-update time. The group page shows one group's state, start time, follower counts and
actions with tabs for followers, copy rules, schedules, the news calendar and schedule history; manual
orders, Webhook and Pine strategies are separate pages, and long explanations moved behind a Details
button. Skins: the built-in island skin is the default (app name 冒险岛VIP Copy with a PropFirmVIP link
button at the top left); Material 3 is hidden and the light/dark choice disappears with it. Custom skins
load from `data/skins/<name>/skin.json`. Settings shows no skin option until `data/config.json`
contains `{"showSkinSetting": true}`, after which Material 3, the island skin and custom skins can be
chosen there; the file may also set `skin`, `theme` and `brand` overrides for the text and link. A skin
changes colors, radii, brand text, the brand link and decorative pictures only.

The About page drops the release-page and source-repository buttons and adds an Author / Contributor
link (github.com/Mind2Money). The update check now reads `updates.json` from the public feed repository
Mind2Money/PropfirmVIPCopyUpdates (submodule `updatesInfo/`), shows the download page of a newer
release and links the changelog. Publishing a `vX.Y.Z` tag also publishes the same executable to that
public repository and updates its `updates.json` and `CHANGELOG.md` (CI needs the `UPDATES_TOKEN`
secret; locally `npm run release:updates -- vX.Y.Z <exe>`).

Open P&L now follows the market-data stream every second: after synchronization the app connects the
md-demo/md quote WebSocket with the same token, subscribes only held contracts and computes
`net position × (last trade − position average) × verified value per point`, showing the quote time;
the desktop refreshes at most once a second. A **Day P&L** column (realized today + open P&L) was
added. Refused quotes, a quote outage or an unverified point value fall back to the 30-second broker
snapshot with the reason; equity and margins remain broker snapshots only.

Per-account daily profit target / loss limit: evaluated on every quote, balance change and funds
snapshot. The first breach per broker trading day cancels the account's working orders, closes its
positions at market and locks new exposure for the day (reductions and cancels stay allowed; copies
to a locked follower are refused and logged). The lock clears on the next broker day or when the rule
is removed or saved again. Close requests are persisted before sending, confirmed only by broker
evidence and never resent when unknown; an alert-only mode is available. Rules persist, bind the
account identity, and a Live flatten rule needs the exact account name typed.

Added the Pine strategies trading entry: a Pine Script v4–v6 strategy() runs inside the app on bars
from the Tradovate market-data stream, warms up on history and executes at bar close (or on every
tick when declared). The built-in emulator fills orders by TradingView's rules; each selected
account mirrors entries with their take-profit and stop-loss as broker-side brackets, modifies the
legs when exits change and cancels what the script cancels. Simulated and real fills are compared
continuously: an exit filled only in the emulator closes the position at market once; rejections,
unknown outcomes, feed loss, script errors and group changes stop the run without resending, and a
user stop cancels the run's resting entries. Restart leaves strategies stopped.
`node scripts/pine-replay.mjs` replays a script over CSV bars and compares it with a TradingView trade list.
A strategy can enter at market on trigger instead of resting orders: nothing rests at the broker, and the
emulator's entry fill sends a market OSO with the exit levels as brackets.

Editing and deleting a copy group no longer require reconnecting, synchronizing every account or
reviewing account identities: offline accounts are skipped, while a synchronized account that still
holds a position or working order still refuses the change. Mappings that cannot be verified flat
are archived as unverified and observed until broker evidence shows their orders ended; nothing is
sent for them. Removing a connection needs only its groups stopped and no request in flight;
account positions and orders are no longer checked.

Broker order and command tag diagnostics now record `orderVersion.text` and `command.clOrdId` from
associated accounts even while their copy group is stopped, and show the tag directly in the activity
log summary.

Fixed linked orders being refused as “Invalid order field (expiry)” when TradingView supplied a GTD
expiry on the entry leg but omitted it from the take-profit and stop-loss legs. Linked legs now inherit
the one verified strategy expiry instead of being changed to Day.

Removing a connection and its accounts or saving an account relationship no longer requires an extra
confirmation. Group-stop, synchronization, account-fingerprint and relationship-conflict checks remain.

Removed the Account relationships tab and declaration controls from the Accounts page. Persisted
relationships, conflict checks and cross-environment group rules remain active.

Fixed a filled daily-limit flatten being shown as “Flatten incomplete · review”. When the contract
has working orders (such as an OCO bracket), Tradovate's liquidation cancels them first, answers with
an empty `{}` without an order ID and places the market close afterwards; the close was only accepted
with an order ID and timed out as unconfirmed after 20 seconds. Such an acknowledgement is now
confirmed by a flat position with every order of the contract ended and its fills final, with one
snapshot read when that evidence is still missing after 500 ms. A finished flatten whose only gap is
an unconfirmed acknowledged step completes when later broker events, or the snapshot after a restart,
supply the evidence; nothing is sent, and an unknown outcome is still never confirmed by flatness.
Group flatten and scheduled closes use the same rule and no longer stop at the first account with
working orders.
