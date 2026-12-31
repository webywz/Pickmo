<p align="center"><img src="assets/icon.png" width="108" alt="拾刻 Pickmo"></p>
<h1 align="center">拾刻 Pickmo</h1>
<p align="center">找回复制过的文字、图片、链接和文件。</p>
<p align="center">macOS 按 <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>V</kbd>　·　Windows 按 <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>V</kbd></p>

## 下载

**ClipNest 已更名为拾刻 Pickmo。** 更名前发布的安装包、应用和快捷方式仍显示 ClipNest。升级前请退出旧版并备份历史。

| 系统 | 下载 |
| --- | --- |
| Windows 10 / 11 x64 | [MSI 安装包](https://github.com/webywz/Pickmo/releases/download/windows-v3.4.4/Pickmo-3.4.4-Windows-x64.msi) · [便携 ZIP](https://github.com/webywz/Pickmo/releases/download/windows-v3.4.4/Pickmo-3.4.4-Windows-x64.zip) |
| macOS 13 及以上 · Apple Silicon 和 Intel | [DMG 安装包](https://github.com/webywz/Pickmo/releases/download/v3.4.3/Pickmo-3.4.3-macOS-universal.dmg) · [通用 ZIP](https://github.com/webywz/Pickmo/releases/download/v3.4.3/Pickmo-3.4.3-macOS-universal.zip) |

[查看全部版本和校验信息](https://github.com/webywz/Pickmo/releases) · [反馈问题](https://github.com/webywz/Pickmo/issues)

## Windows

运行 MSI 安装，或完整解压便携 ZIP 后启动程序。请保留与主程序同目录的 `Translation` 文件夹。Windows 3.4.4 未签名，请手动安装。下载后请按[该版本的发布说明](https://github.com/webywz/Pickmo/releases/tag/windows-v3.4.4)核对 SHA-256。

在「偏好设置 → 常规 → 外观与材质」中可调节背景透明度。文字、图标和缩略图保持清晰。

在目标输入框按 **Ctrl + Alt + V** 打开历史，输入关键词查找记录，选中后按回车粘贴。需要截图时，在「设置 → 截图」中开启，按 **Ctrl + 1** 框选区域。

## macOS

**拾刻 Pickmo 3.4.3** 同时支持 Apple Silicon 和 Intel。打开 DMG，把 Pickmo 拖入「应用程序」，或解压 ZIP 后移入该目录。启动后，在菜单栏点击彩色眠狐图标即可打开历史。

本版使用本地签名，未经 Apple 公证，系统可能阻止首次打开。手动安装前请按[版本说明](https://github.com/webywz/Pickmo/releases/tag/v3.4.3)核对 SHA-256。应用内更新会自动验证 [ZIP 的 Ed25519 签名](https://github.com/webywz/Pickmo/releases/download/v3.4.3/Pickmo-3.4.3-macOS-universal.zip.sig)。

在「系统设置 → 隐私与安全性 → 辅助功能」中允许该应用，即可在目标输入框按 **⌘⇧V** 打开历史，单击记录或按回车直接粘贴。也可以按 **⌘C** 复制选中项，再自行粘贴。

<p align="center"><img src="assets/history.png" width="47%" alt="按类型筛选剪贴板历史">　<img src="assets/detail.png" width="47%" alt="空格查看完整文本和标签"></p>

- **截图与录屏**　在「设置 → 截图与贴图」启用，按 **Control + 1** 框选，按提示允许屏幕录制。回车复制，⌘T 贴图，L 长截图，G 录屏。截图和长图成品默认保存在本机历史。
- **找截图里的字**　开启图片文字识别后，可以用截图中的文字搜索，识别在 Mac 上完成。
- **重复填写表单**　按住 ⌘ 依次选择多条记录，选择「连续粘贴」，在各个输入框按 ⌘⌥⇧V 逐条粘贴。
- **翻译选中文字**　在 macOS 15 或更高版本按 ⌘T 进行中英翻译。首次使用可能需要下载系统语言包。
- **管理历史**　默认保留最近 2,000 条记录。可调整保留数量、暂停记录，或在设置中排除指定应用。

**从旧版升级**　先退出旧版，备份整个 `~/Library/Application Support/ClipboardHistory` 目录。从 ClipNest 或 Pickmo 3.4.0 升级请手动安装 Pickmo，避免同时运行两个版本。数据库升级到第 4 版后，旧客户端无法直接读取。回退时需要恢复升级前的备份。

## 反馈问题

请在 [Issues](https://github.com/webywz/Pickmo/issues) 中注明操作系统和应用版本，上传截图前请遮挡剪贴板中的私人内容。GitHub 自动生成的 Source code 压缩包只包含使用说明和图片，请从上方下载对应系统的安装包。
