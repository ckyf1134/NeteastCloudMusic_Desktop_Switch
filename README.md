# 网易云音乐桌面端命令行助手

`ncm-cli` 走的是网易云音乐开放平台 API，版权与桌面端差异巨大。
本机实测 `ncm-cli` 0.1.7 在 Windows 上执行 `ncm-cli config set player orpheus` 会提示
**仅支持 macOS**，所以它只能继续用 mpv 播放。

这里的脚本绕开 `ncm-cli`，直接控制你已经登录的 Windows 桌面客户端：

- 起播/切歌/跳转/音量：调用客户端自己注册的 `orpheus://` 协议；
- 查询当前歌曲和播放状态、播放/暂停/上一首/下一首：读取和操作 Windows 系统媒体会话（SMTC）。

## 用法

在 PowerShell 或 CMD 中：

.\cloudmusic.cmd status
.\cloudmusic.cmd play 438462713       # 歌曲《My Jinji》的明文数字 ID
.\cloudmusic.cmd playlist 123456789   # 歌单 ID
.\cloudmusic.cmd addnext 185726       # 添加到“下一首播放”
.\cloudmusic.cmd resume
.\cloudmusic.cmd pause
.\cloudmusic.cmd next
.\cloudmusic.cmd prev
.\cloudmusic.cmd seek 30              # 也可 +10 / -10
.\cloudmusic.cmd volume 60            # 桌面端应用内音量 0-100
.\cloudmusic.cmd mode random          # cycle / single / random / order
.\cloudmusic.cmd help
```

歌曲 ID 就是 `https://music.163.com/#/song?id=...` 链接里的数字。
**`play` 会替换当前播放队列**，只想往队列里加歌请用 `addnext`。
执行 `orpheus://` 命令时桌面客户端窗口可能会被唤到前台，这是客户端自身的行为。

SMTC 的 WinRT 接口需要 5.1，直接用 PowerShell 7 运行 `cloudmusic.ps1` 会报错。

## 注意！
该版本客户端的 SMTC 会话不提供时间轴，所以 `status` 里 `timeline` 为 `false`、
`positionSec` / `durationSec` 为 `null` 属正常现象，不影响状态查询和控制。

## 搜索怎么办
`orpheus://` 的 `play` 只接受已知的 ID，不能做搜索。可以：
1. 在桌面客户端里搜索并复制歌曲/歌单链接，取其中的数字 ID，再用本脚本 `play`；
2. 或用社区项目 [cloudmusic-desktop-mcp](https://github.com/Seraph310/cloudmusic-desktop-mcp)：
   它以本地 CDP 调试端口读桌面客户端的搜索/队列接口，功能更全，但需要以
   `--remote-debugging-port` 方式启动客户端并部署 Python MCP 服务。
网易云官方介绍 `ncm-cli` 的文章提到过桌面客户端后端（通过 `orpheus://` URL Scheme），
但目前 npm 上的 Windows 版本并没有开放该后端。
3.使用ncm-cli搜索并提取歌曲ID。