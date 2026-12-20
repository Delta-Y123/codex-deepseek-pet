# Codex + Antigravity + DeepSeek Harness 桌面宠物

一个 Windows 悬浮小挂件：把 **OpenAI Codex**、**Google Antigravity**、**DeepSeek Harness**
和 **OpenRouter** 四个 AI 服务的用量、额度与花费并排放在屏幕指定角落，透明背景、几乎不占地方。

![预览](preview.png)

```
● Codex        gpt-6.2-sol           5h 100% · 7d 99%   332.1K tok · $0.63
● Antigravity  Gemini 4 Neon (High)  5h 84% · 7d 97%    重置 3h42m · 6d22h
● DeepSeek     v4-pro                余额 ¥12.80        41.8M tok · ¥23.35
● OpenRouter                          余额 $13.08        今日 $3.46
```

四项可**任意组合显示**（托盘里勾选）。取消勾选的会真正消失，窗口高度和宽度都会跟着收，
不留空行、不留空白。

**状态灯**：🟢 工作中　⚪ 休息中　🔴 未运行

判定方式和刷新节奏同步，不再是固定 15 分钟：

- 判据有两条，取"最近"的一条 —— ① **指标还在变**（Token / 费用 / 余额 / 配额任一与上一轮不同）；
  ② 工具自报的最近活动时间（Codex 线程 `updatedAt` / DSH 会话缓存 mtime）还很近。
- 窗口 = **3 个刷新周期，下限 60s、上限 300s**：刷新间隔调快，灯也更灵敏。
- Antigravity / OpenRouter 没有本地进程，灯只看它们的额度是否在变。

## 下载 / 快速开始

不想自己打包的话，直接下 [Releases](https://github.com/Delta-Y123/codex-deepseek-pet/releases/latest)
里的 **`CodexDeepSeekPet.exe`** —— Windows x64 单文件，**不需要装 Python**。

```
powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1
```

上面这条会把 exe 装到 `%LOCALAPPDATA%\Programs\CodexDeepSeekPet\`，
并创建开始菜单 / 桌面 / 开机启动三个快捷方式。装完直接开始工作，无需配置。
（源码运行：`python desktop_pet.py`，依赖 Pillow + pystray。）

## 渲染方式（重要）

整幅画面由 **Pillow 绘制**（`ImageFont` + `ImageDraw`，灰度抗锯齿），不再用 Tk 画文字。

原因：Tk 在 Windows 上用 GDI **ClearType 次像素渲染**，字符边缘会带 R/G/B 分色毛边；
叠上 `-transparentcolor` 的色键后，这些毛边不会透明，于是变成一圈显眼的紫/洋红描边
（实测用户截图里有 2060 个 `#db00fe`/`#ff00db` 这类像素）。改用 Pillow 后
**彩边像素为 0**（`#000000` 描边 + 灰度抗锯齿），下面是当时的检测结果：

```
画布 (540, 90)  透明(关键色)像素=38872  非背景=9728
白字=494  Codex绿=217  DeepSeek蓝=441
★ 洋红/紫彩边=0   纯红锈边=0   纯蓝锈边=0
```

| 项 | 做法 |
| --- | --- |
| 字体 | `Segoe UI Variable`（拉丁，变体加粗）+ `Microsoft YaHei UI`（中文，ttc face 1） |
| 字体选择 | **按内容自动切换**：含中文的列一律用中文字体，纯拉丁用 Segoe——拉丁字体没有汉字字形，硬用会渲染成方块 |
| 主文字色 | `#FFFFFF` |
| 描边 | 纯黑 `#000000`，宽度随 DPI 缩放（150% → 2px） |
| 警告色 | `#FB923C`（配额 ≥90% 或余额读取失败） |
| 列宽 | 按真实字体度量动态排版，**所有行列完全全局对齐**（指标列共用同一个 x） |
| 窗口高度 | 每行 26pt 基准、上下留白 17pt，**行数决定高度**，隐藏一行就矮一行 |
| 窗口宽度 | 按实际内容自适应（量化 40px 台阶）；勾选变化时精确重算（可增可缩），数据变化时只增不减 → 不抖动 |
| DPI | 进程 Per-Monitor DPI 感知；字体、留白、描边全部等比缩放 |

## 显示内容与数据来源

| 位置 | 指标 | 来源 |
| --- | --- | --- |
| 第 1 行 | Codex 模型 / 5h·7d 剩余 / 今日 Token / 今日 API 等价费用 | 本地 `codex app-server` JSON-RPC |
| 第 2 行 | Antigravity 模型 / 5h·7d 剩余 / **重置倒计时** | 本地 `language_server` 的用量 RPC |
| 第 3 行 | DeepSeek 模型 / 余额 / 今日 Token / 今日费用 | 平台官方接口 + 本地会话数据 |
| 第 4 行 | **余额 / 今日消耗（USD）** | OpenRouter REST API |

- **Codex**：`account/rateLimits/read`（5h = `primary` 300 分钟窗口，7d = `secondary`
  10080 分钟窗口）、`account/usage/read`（每日用量桶、逐线程 `estimatedUsageUsdMicros`），
  与 Codex 官方界面 / VS Code 扩展同源。
  这两个账户级接口走网络、各要 5~8 秒，所以改成**后台线程按 30s 轮询**，
  界面刷新只读最新结果（实测采集耗时从 52s 降到 1.6s）；
  逐线程账单按 `(threadId, updatedAt)` 缓存，并设 8s 时间预算。
- **Antigravity**：POST 到 `http://127.0.0.1:<httpPort>/exa.language_server_pb.LanguageServerService/RetrieveUserQuotaSummary`，
  header 带 `x-codeium-csrf-token`。返回 `groups[]`，取 `displayName` 含 "Gemini" 的那组，
  其中 `gemini-5h` / `gemini-weekly` 两个桶的 `remainingFraction` 就是 5h / 周剩余比例，
  `resetTime` 换算成倒计时。端口与 csrf 取自 `~/.gemini/antigravity/daemon/hub_*.json`
  （目录里会残留多个旧文件，**按 pid 存活挑**；用 Win32 `OpenProcess` 校验，
  不能用 `os.kill(pid, 0)`——那在 Windows 上会真的终止进程）。
  每次刷新一次 RPC，约 10~30ms。模型名来自 `antigravity_state.pbtxt` 的
  `last_selected_agent_model`，再经 `GetUserStatus` 的模型表映射成显示名（该响应含头像
  base64 较大，缓存 5 分钟）。
- **DeepSeek**：余额读 `platform.deepseek.com/api/v0/users/get_user_summary`，
  **显示的余额 = 普通余额 + 赠金余额**（`normal_wallets` + `bonus_wallets`，赠金一次查询就有，
  不算额外开销）；Token 取自 `~/.dsh/storages/session_projcache` 中**今天创建的会话**。
- **OpenRouter**：`GET /api/v1/credits` 给 `total_credits` 与 `total_usage`，
  **余额 = total_credits − total_usage**；`GET /api/v1/key` 给 `usage_daily`
  （还有 `usage_weekly` / `usage_monthly`）。两个接口各 0.3s 左右，缓存 15s。
  Key 优先取环境变量 `OPENROUTER_API_KEY`，否则读 `~/.dsh/.credentials.yaml` 的
  `refs.OPENROUTER_API_KEY`——DSH 本身也是这么用的，所以通常无需额外配置。
  若该 key 设了 `limit_remaining`，余额会取两者中较小的那个。
- 模型名会自动去掉与显示名重复的部分（`deepseek-v4-pro` → `v4-pro`）。
- **只显示实时数据**：不读任何历史快照文件；某轮失败时沿用上一轮的实时结果。
- 标注 `(估)` 的费用按 `config.json` 单价估算。

> **Antigravity 没有 token 数**：它的额度按成本计量（官方说明 "Quota is consumed
> proportionally to the cost of the tokens"），对话库里也没有 token 字段，
> 所以这一行的右列放的是**两个窗口的重置倒计时**——告诉你额度什么时候回来。
> 另外它必须**正在运行**才能读到（本地服务由它自己拉起，不像 Codex 可以外部起 app-server），
> 关掉时该行显示 `5h — · 7d —` / `未运行`。
>
> OpenRouter 的 API 同样不提供 token 数（`/api/v1/activity` 需要 management key，普通 key 返回 403），
> 所以那一行只有金额维度。`usage_daily` 的日切边界以 OpenRouter 服务端为准。

## 托盘图标（所有设置都在这里）

| 菜单项 | 说明 |
| --- | --- |
| 显示宠物 | 隐藏 / 显示悬浮条 |
| 显示背景板 | 透明 ⇄ 深色圆角底板 |
| 始终置顶 | 切换置顶 |
| 显示模型名 | 精简模式（去掉模型列，宽度自动收窄） |
| **显示数据源 ▸** | **Codex / Antigravity / DeepSeek Harness / OpenRouter 四个勾选项，默认全开；另有「全部显示」** |
| 位置 | 右下角 / 左下角 / 右上角 / 左上角 |
| 刷新间隔 | 5 / 10 / 30 / 60 秒 |
| 立即刷新 / 打开配置文件 / 退出 | — |

悬浮条本身：**拖动**移动、**双击**刷新、**右键**菜单。
（透明区域点击穿透，拖动请按住文字或状态灯。）

## 项目位置与安装位置

**源码仓库**：`D:\Harness Projects\桌面余额显示宠物\`

**运行时安装位置**（与源码分开，搬家源码不影响已安装的程序）：

| 内容 | 路径 |
| --- | --- |
| 程序 | `%LOCALAPPDATA%\Programs\CodexDeepSeekPet\CodexDeepSeekPet.exe` |
| 配置 | 同目录 `config.json` |
| 运行日志 | 同目录 `pet.log`（每次启动重写） |
| 快捷方式 | 开始菜单 / 启动（开机自启） |

- **关闭开机自启**：删除
  `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\CodexDeepSeekPet.lnk`
- **卸载**：删除安装目录与快捷方式即可（不写注册表）
- **重新安装**：在源码目录执行
  `powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1`
  （会把 `dist\` 里的 exe 复制到上面那个安装位置并重建快捷方式）

## 配置 `config.json`

```json
{
  "refresh_seconds": 10,
  "position": "bottom-right",
  "visible": true,
  "show_panel": false,
  "show_model": true,
  "show_codex": true,
  "show_antigravity": true,
  "show_deepseek": true,
  "show_openrouter": true,
  "always_on_top": true,
  "pricing": {
    "codex": { "currency": "USD", "input_per_1m": 1.25,
               "cached_input_per_1m": 0.125, "output_per_1m": 10.0 },
    "dsh":   { "currency": "CNY", "input_per_1m": 2.0,
               "cached_input_per_1m": 0.5, "output_per_1m": 8.0 }
  }
}
```

## 开发与打包

- 直接运行源码：`python desktop_pet.py`
- 重新打包：双击 `构建exe.bat`（需要 Python 3 + Pillow + pystray + PyInstaller）

## 实现说明

- 每次刷新只重绘一张 Pillow 图并替换 `PhotoImage`，**不会闪烁**。
- **置顶守护**：开启「始终置顶」时每 1.5 秒检查一次。若其他程序、资源管理器重启、锁屏解锁或显卡叠加层让宠物掉出置顶层、或被普通窗口盖住，会自动重新置顶（不抢焦点、不移动位置、不改大小），并在 `pet.log` 记录 `topmost guard: restored (...)`。
- 三个数据源的行描述先全部构造，再按勾选过滤——所以隐藏某一行时，剩余行会重新排版、
  高度收紧，不会留下空挡；三行全不勾会直接把窗口收起（托盘图标仍在，随时可恢复）。
- Codex 侧常驻一个 `codex app-server` 子进程做本地 JSON-RPC（官方客户端同做法），
  由独立线程轮询，退出时自动关闭，不残留进程。
- 界面刷新耗时约 1.5~2s（本地读 + 余额/额度 HTTP），与 Codex 的网络开销完全解耦。
