# MS Launchpad 下载与自更新仓

这里只放 **MS Launchpad 本体**的构建产物（由源码仓的 CI 在打版本 tag 时自动发布），不放源码。

MS Launchpad 是公司内部小程序（工具）的总入口：按需下载各工具、打开时自动同步到最新版、
可以收藏常用工具、常驻托盘。免管理员权限。

## 想安装 / 使用

到 [Releases](https://github.com/WangYiTao0/ms-launchpad-app/releases/latest) 下载最新版
（文件名带版本号，下面用 `vX.Y.Z` 代替）：

- **`MSLaunchpad-vX.Y.Z-win-Setup.exe`** —— **一键安装版（推荐）**。免管理员权限，双击安装，
  自动创建桌面和开始菜单快捷方式，不用手动找解压目录，后续原地自动更新。
- **`MSLaunchpad-vX.Y.Z-win-Portable.zip`** —— 免安装版（备选，适合不便运行安装包的场景）。
  解压到自己可写的固定文件夹（别放下载文件夹，也别放 `C:\Program Files`，**解压后请勿随意挪动目录**，
  否则开机自启会失效），双击根目录的 **`MS Launchpad.exe`**。

两种都会自动检查并原地更新，不用手动重下。

Portable 版根目录里还有 `Update.exe`（更新器，程序自己用，不用点）和 `current\` 文件夹（程序本体，
不用动）。更新后根目录偶尔会短暂多出一个没有空格的 `MSLaunchpad.exe`，那是更新器留下的，
程序下次打开会自己清掉——要双击的入口始终是 `MS Launchpad.exe`。

几件常被问到的事：

- **点窗口的 X 不会退出**，只是收进右下角托盘。右键托盘图标可快速打开主界面、直启收藏的工具、
  进入定时任务页，或点击 **「退出」** 真正关闭程序。
- **开机自启与手动检查更新**都在主界面左侧 **「设置」** 页里：在「常规」中开启「开机自启」（默认关闭；
  若使用 Portable 版，挪动目录后需重新开关一次），在「关于」中点击「检查 Launchpad 更新」或「打包日志」。
- 下载过的工具和收藏存在 `%LocalAppData%\MSLaunchpadData`，换位置或重新解压都不会丢。
- 杀毒软件或 Windows 提示「可能存在风险」：这是内部工具没有购买代码签名证书导致的，
  请联系维护者或 IT 加白名单，别自己硬跑。只用本页 Releases 或维护者直接发的 zip。

## 其他文件是干什么的

`*.nupkg`、`releases.win.json`、`assets.win.json`、`RELEASES` 是自更新机制（Velopack）用的，
程序自己会读，请勿删除或手动下载。

## 排障：全部下载失败、日志报 CERTIFICATE_VERIFY_FAILED

症状：小程序下载报「下载失败（网络中断）」，自更新检查失败，日志里反复出现
`certificate verify failed: unable to get local issuer certificate`，但浏览器上网正常。

常见根因：这台 Windows 的证书库里缺 **Sectigo Public Server Authentication Root E46**
（2021 年启用的公开根证书，GitHub 的证书链现在走它）。Windows 的根证书靠联网按需
自动更新，更新被管死或一直没被触发过的机器（典型：公司管着的业务机）就会缺它。
已实测一例：装上该证书后下载即恢复（2026-09）。

修法（推荐优先用程序内置一键修复，都不用管理员权限，只装到当前用户）：

1. **程序内一键修复（推荐）**：打开 MS Launchpad，点左侧 **「设置」→「关于」→「修复 HTTPS 证书」**，
   按 Windows 弹出的「安全性警告」点 **「是」** 即可自动完成修复并验证连接。
2. 命令行备选：下载 [Sectigo-Public-Server-Authentication-Root-E46.pem](certs/Sectigo-Public-Server-Authentication-Root-E46.pem)，
   打开 cmd 进入下载目录，执行 `certutil -addstore -user Root Sectigo-Public-Server-Authentication-Root-E46.pem`；
   中途 Windows 弹「安全性警告」点「是」。
3. 图形界面备选：把上面的文件后缀改成 `.cer` 后双击 → 「安装证书」→ 「当前用户」→
   「将所有的证书都放入下列存储」→ 「受信任的根证书颁发机构」→ 完成。

装完重启 MS Launchpad，在下载失败处点「重试」验证。

安全说明：这是一张**公开 CA** 的根证书（微软根证书计划成员），SHA1 指纹
`EC8A396C40F02EBC4275D49FAB1C1A5B67BED29A`，可与 Sectigo 官网 / Mozilla 公开记录
核对。装它的效果只是「让这台电脑承认 Sectigo 签发的网站证书」，不授予任何人
解密流量的额外能力。若装完仍报同样的错，说明另有 SSL 拦截设备在替换证书，
需导出该机实际看到的链顶证书另行处理，请联系维护者。

## 相关仓库

- 小程序发布仓（catalog 与各工具产物）：[ms-launchpad-dist](https://github.com/WangYiTao0/ms-launchpad-dist)
