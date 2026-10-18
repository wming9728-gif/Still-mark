<div align="center">

# Still mark 墨

**免费、离线的 Windows Markdown 阅读器和编辑器，绝不弄坏你的文件。**

不用注册，不用联网，不用订阅。打开 `.md` 就能读。

[![下载](https://img.shields.io/github/v/release/wming9728-gif/Still-mark?label=%E4%B8%8B%E8%BD%BD&style=for-the-badge)](https://github.com/wming9728-gif/Still-mark/releases/latest)

![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Offline](https://img.shields.io/badge/100%25-offline-success)

[English](README.md) · **简体中文**

![分栏模式：左边输入，右边的预览随之更新](docs/screenshots/live-preview-en.gif)

</div>

## 为什么选 Still mark？

- 🔒 **完全离线，保护隐私** —— 没有账号，不用登录，不上传任何数据。
- 🛡️ **文件绝对安全** —— 保留原来的编码和换行符；安全保存，不会写坏一半；别的程序改了文件会提醒你；崩溃后可以找回没保存的内容。
- 📖 **为阅读而设计** —— 清爽的排版，浅色 / 深色主题，左侧目录一键跳转标题。
- ✍️ **需要时也能编辑** —— 阅读 / 分栏 / 编辑三种模式，实时预览同步滚动，带格式工具栏。
- 📦 **上手简单** —— 安装版或便携版任选，不需要管理员权限，不用装 .NET。

支持 GitHub 风格的表格、任务列表、脚注、代码高亮，可以导出 HTML 和打印。界面支持简体中文和英文。

## 下载

在 **[Releases](https://github.com/wming9728-gif/Still-mark/releases/latest)** 下载安装版或便携版。

> 程序暂时没有数字签名，第一次运行时 Windows 可能提示“Windows 已保护你的电脑”，点 **更多信息 → 仍要运行** 即可。可以用 `SHA256SUMS.txt` 校验文件。

---

## 运行

运行 `StillMark-<版本>-setup.exe` 安装后，从开始菜单启动；或者解压 `StillMark-<版本>-portable.zip`，运行其中的 `StillMark\StillMark.exe`。可以打开 [docs/example.zh-CN.md](docs/example.zh-CN.md) 快速体验。

也可以从源码自己构建（见[关于构建](#关于构建)）：便携版位于 `dist\StillMark\StillMark.exe`，安装包位于 `dist\installer\StillMark-<版本>-setup.exe`。

- 支持 Windows 10 和 Windows 11（64 位）。
- 便携版，无需安装，也不需要预先安装 .NET（运行时已打包在 exe 内）。
- 安装版：默认只为当前用户安装，不需要管理员权限（安装时也可以选择为所有用户安装）；同样不需要预先安装 .NET；需要 Windows 10 1809 或更高版本。可在 Windows“设置 → 应用”中卸载。
- 预览依赖 Microsoft Edge WebView2 运行时：Windows 11 自带；Windows 10 通常会随 Microsoft Edge 一起安装，也可以从微软官网免费下载。万一缺失，编辑和保存不受影响，预览区会给出说明。
- 打开文件：把 `.md` 文件拖到窗口上（编辑区或预览区都可以），或用菜单 → 打开，或命令行 `StillMark.exe 文件路径`。
- 程序不会写注册表，也不会自动关联文件类型，所以右键“打开方式”列表里一开始**没有** Still mark，需要手动添加一次：
  1. 在资源管理器中右键任意 `.md` 文件 → “打开方式” → “选择其他应用”；
  2. 拉到列表最下方，点“在电脑上选择应用”，找到 `StillMark.exe`；
  3. 选“始终”会把 Still mark 设为 `.md` 的默认程序（双击即用 Still mark 打开），选“仅一次”则只是这次使用。

  添加过一次后，Still mark 就会一直出现在右键“打开方式”列表里。如果之后移动了 Still mark 所在的文件夹，需要按上面的步骤重新选择一次。

  以上是便携版的做法。安装版在安装时有“把 Still mark 加入 .md / .markdown 文件的‘打开方式’”选项（默认勾选），勾选后右键“打开方式”里直接就有 Still mark。要设为默认程序，仍然在“打开方式”里选“始终”，或在 Windows“设置 → 应用 → 默认应用”中设置（Windows 不允许程序自己更改默认程序）。卸载时这些登记会一并移除。

  两种方式任选：便携版自己始终不写注册表，加不加入“打开方式”由你手动决定；希望安装时一步到位，就用安装版。

## 界面语言

- 默认跟随 Windows 显示语言：简体中文系统显示中文，其他语言显示英文（繁体中文系统目前也显示英文）。
- 菜单 → `语言 / Language` 可以切换为“跟随系统语言”、English 或简体中文，**立即生效**，无需重启，并会记住选择。
- 命令行参数 `--lang en` / `--lang zh-Hans` 可只为本次启动指定语言（不改变保存的设置）。
- 系统自带的“打开 / 保存”文件对话框由 Windows 绘制，始终使用系统语言；打印对话框使用程序启动时的语言。

## 使用方法

| 区域 | 说明 |
| --- | --- |
| 顶部中间 `阅读 / 分栏 / 编辑` | 三种模式。分栏 = 左侧编辑源文件、右侧实时预览，两侧滚动同步 |
| 左侧“目录” | 点击标题跳转。每次启动和打开文件时都会自动显示；可用右上角按钮或 Ctrl+Shift+O 临时收起；分栏模式下目录会自动缩窄，为两栏留出空间；窗口很窄时（分栏模式不到约 900 像素宽，其他模式不到约 700 像素）会自动让出空间 |
| 编辑区上方工具条 | 粗体、斜体、删除线、行内代码、标题级别、列表、任务清单、引用、代码块、链接、图片、表格、分隔线 |
| 编辑区 / 预览区右键菜单 | 编辑区：撤销、重做、剪切、复制、粘贴、全选、常用格式、查找、替换；预览区：复制、全选、复制图片 / 链接 |
| 右上角 | 目录开关、查找、主题（点一下在浅色 / 深色之间切换；“跟随系统”在 ≡ 菜单 → 视图里） |
| 底部状态栏 | 光标位置、字数、缩放、换行符（LF / CRLF / 混合）、编码（UTF-8 / UTF-8 BOM / UTF-16 / GB18030） |
| 左上角 ≡ 菜单 | 文件操作、最近打开、编辑、视图、语言、文件格式转换、导出 HTML、打印、关于。“视图”里的“预览中的代码连字”默认关闭：代码按原样显示（`<=` 不会画成 `≤`），喜欢连字的可以打开 |

常用快捷键：

| 快捷键 | 功能 | 快捷键 | 功能 |
| --- | --- | --- | --- |
| Ctrl+N / Ctrl+Shift+N | 新建 / 新窗口 | Ctrl+F / Ctrl+H | 查找 / 替换 |
| Ctrl+O | 打开 | F3 / Shift+F3 | 下一个 / 上一个 |
| Ctrl+S / Ctrl+Shift+S | 保存 / 另存为 | Ctrl+1 / 2 / 3 | 阅读 / 分栏 / 编辑 |
| Ctrl+Z / Ctrl+Y | 撤销 / 重做 | Ctrl+B / Ctrl+I | 粗体 / 斜体 |
| Ctrl+K / Ctrl+Shift+K | 链接 / 代码块 | Ctrl+Alt+1…6 | 标题级别 |
| Ctrl+` | 行内代码 | Ctrl+= / Ctrl+- / Ctrl+0（或 Ctrl+滚轮） | 放大 / 缩小 / 还原 |
| Ctrl+Shift+X | 删除线 | Ctrl+Shift+O | 显示 / 隐藏目录 |
| Ctrl+P | 打印 | Esc | 关闭查找栏 |
| Enter | 自动续写列表、任务、引用；空项回车结束列表 | Shift+Enter | 普通换行 |

查找框中按 Enter / Shift+Enter 也可以跳到下一个 / 上一个匹配。如果电脑上有其他软件全局占用了 F3，请用这两个键。

### 关于文件安全

- 不修改即不写入：未编辑的文档执行保存时不会触碰文件（字节和修改时间都不变）。
- 保持原格式：原编码、BOM、每一行原有的换行符（LF / CRLF / 混合）都会原样保留；新输入和粘贴的换行沿用所在行的换行符。
- 渲染只用于显示：预览结果不会把任何转换结果写回源文件。
- 安全写入：先写入同目录临时文件 → 刷盘 → 逐字节校验 → 原子替换原文件 → 再次校验；任何一步失败，原文件保持不变。
- 冲突保护：文件被其他程序修改或删除时会提示；有未保存修改时绝不静默覆盖，保存前要求明确确认。
- 无法安全识别编码的文件（损坏的 UTF-8、二进制、UTF-32 等）以只读方式打开，只能“另存为”新文件。
- 未保存内容每 8 秒写入一次恢复草稿；程序异常退出或保存失败后，下次启动会提示是否需要恢复。

### 数据目录

设置、最近文件、恢复草稿和预览组件缓存保存在 `StillMark.exe` 同目录的 `data\` 中（便携版本）。若该目录不可写（例如放在 Program Files），自动改用 `%LOCALAPPDATA%\StillMark`。

便携版靠 `StillMark.exe` 旁边的 `portable.txt` 识别，请不要删除它（删除后，如果旁边也没有 `data\` 文件夹，程序会按安装版处理）。安装版没有这个文件，数据保存在 `%LOCALAPPDATA%\StillMark`，更新或卸载程序都不会改动；如需彻底清除，卸载后手动删除该文件夹即可。菜单 →“关于 Still mark”会显示当前使用的数据目录。

## 项目结构

```
StillMark/
├─ src/
│  ├─ StillMark.Core/       与界面无关的核心：编码识别、安全写入、会话/冲突检测、恢复草稿、Markdown 渲染
│  │  └─ Resources/         核心库提示文字（CoreStrings.resx 英文 / CoreStrings.zh-Hans.resx 中文）
│  └─ StillMark/            WPF 桌面程序：主窗口、编辑器扩展、主题、对话框、预览页面（web/）
│     └─ Localization/      界面文字（Strings.resx 英文 / Strings.zh-Hans.resx 中文）与语言切换
├─ tools/                   打包、签名检查、图标生成、离线前端资源下载脚本
├─ installer/               安装包脚本（Inno Setup）与安装界面的简体中文翻译
├─ .github/workflows/       build.yml：在 GitHub Actions 上构建发布包
├─ .signpath/               SignPath 签名配置的副本（目前未使用）
├─ docs/                    示例文档与截图
├─ LICENSE / THIRD-PARTY-NOTICES.txt
├─ README.md / README.zh-CN.md
└─ StillMark.sln
```

### 主界面翻译

目前暂时只支持中文、英文。

界面文字全部放在资源文件里，未在代码中写死任何一种语言：

- `src/StillMark/Localization/Strings.resx`（英文，同时是缺省语言）与 `Strings.zh-Hans.resx`（简体中文）；
- `src/StillMark.Core/Resources/CoreStrings.resx` 与 `CoreStrings.zh-Hans.resx`（文件读写相关的提示）。

两种语言的条目必须一一对应、占位符（如 `{0}`）一致。新增一种语言需要添加对应的 `Strings.<语言代码>.resx` 和 `CoreStrings.<语言代码>.resx`，并在 `Localization/Loc.cs` 与菜单中登记。

## 关于构建

1. 需要 .NET 10 SDK。

```bash
dotnet build StillMark.sln
```

2. 打包便携版（自包含单文件，输出到 `dist\StillMark`；已有的 `dist\StillMark\data` 会保留）：

```bash
powershell -ExecutionPolicy Bypass -File tools/publish.ps1
```

**注意：**正式发布包（`tools/publish.ps1` 默认打出的包）不包含测试通道。界面测试使用的自动化通道只编译进 Debug 版本和测试专用包（`tools/publish.ps1 -WithAutomation`，输出到 `dist\StillMark-test`），而且只有用 `--automation <管道名>` 参数启动时才会开启（仅限当前用户访问的命名管道）。

3. 打包安装版（输出到 `dist\installer\StillMark-<版本>-setup.exe`）。需要 Inno Setup 6（可以用 `winget install JRSoftware.InnoSetup` 安装）。安装包同样不包含测试通道，也不带 `portable.txt`：

```bash
powershell -ExecutionPolicy Bypass -File tools/build-installer.ps1
```

4. 整理发布文件（安装包、`StillMark-<版本>-portable.zip` 和 `SHA256SUMS.txt`，输出到 `dist\release`），需先完成第 2、3 步：

```bash
powershell -ExecutionPolicy Bypass -File tools/package-release.ps1
```

Releases 页面上的发布包由 GitHub Actions 上的 Build 工作流（[.github/workflows/build.yml](.github/workflows/build.yml)）构建，它运行的是同样的脚本，需要手动启动。`tools/check-signatures.ps1` 会列出发布包中每个程序文件的签名情况。

## 技术栈与第三方组件

| 组件 | 用途 | 许可 |
| --- | --- | --- |
| .NET 10 / WPF | 桌面程序框架 | MIT |
| AvalonEdit 6.3 | 源码编辑器（输入法、撤销重做、查找、保留混合换行） | MIT |
| Markdig 1.4 | Markdown 解析（CommonMark + GFM 表格 / 任务清单 / 删除线 / 脚注 / 提示块） | BSD-2-Clause |
| Microsoft Edge WebView2 | 阅读与预览渲染 | Microsoft |
| highlight.js 11.12 | 代码高亮（离线打包） | BSD-3-Clause |
| JetBrains Mono | 预览代码字体（离线打包） | OFL-1.1 |
| 霞鹜文楷 | 程序图标中的“墨”字（字体本身不随程序分发） | OFL-1.1 |
| Inno Setup 6 | 制作安装包（安装界面的简体中文为 Zhenghan Yang（Kira）维护的非官方翻译，MIT 许可） | Inno Setup License |

排版：简洁的无衬线布局，GitHub 风格的表格与代码块，正文 16px、行高 1.75，浅色 / 深色两套配色。阅读纸张宽度随窗口变化：普通窗口下为 1040px，窗口越大越宽，最宽 1360px（正文最宽 1180px），全屏时两边会留出少量空白。

## 代码签名

Still mark 没有代码签名：`StillMark.exe`、安装程序和卸载程序都不带数字签名。Windows 因此给出提示时的处理方法见[下载](#下载)。

## 隐私

除非用户要求，Still mark 不会向其他联网系统发送任何信息。文档用网址引用了图片或其他媒体时，预览会像浏览器一样从该网址加载。预览里的链接只有在你点击时才会用浏览器打开。预览使用 Windows 自带的 Microsoft Edge WebView2 运行时，它适用微软的隐私声明。

## 许可证

Still mark 以 [MIT 许可证](LICENSE)发布。所含第三方组件的许可证见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)，这份文件也随程序放在 `StillMark.exe` 旁边。`src/StillMark/web/vendor/` 和 `installer/Languages/` 中的文件来自对应项目，仍沿用各自的许可证。
