<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# 操控 shorin-niri 桌面（shorin-niri-use）

> **这个软件包已经由 [computer-use](https://github.com/miyu-agent/miyu-computer-use) 接替**，不再收录在 Miyu 的软件源里。新的软件包在 shorin 的 niri 分支上同样使用 `niri msg agent`，并且支持 Windows、macOS 和其他 Linux 桌面。已经安装的旧包可以继续使用，但不会再更新。换成新的软件包：
>
> ```sh
> miyu pkg remove shorin-niri-use
> miyu pkg install computer-use
> ```

> <sub>本文档由 Anthropic 的 Claude Fable 5.2 生成。</sub>

这是 [Miyu](https://github.com/miyu-agent/miyu) 的一个社区技能包，包含一份技能 `niri-agent`。这份技能基于多席位原理操作 niri 桌面：AI 有自己的一套指针和键盘，在后台操作图形界面应用和游戏（截取窗口、点击、拖动、输入、按键、转动视角、打开应用），不会移动你的光标，也不会改变焦点。用 Wine 和 Proton 运行的游戏等 X11 应用也可以操作。它只支持 shorin 的 niri 分支。能用命令行或 D-Bus 完成的操作，优先使用命令行或 D-Bus。

运行以下命令安装：

```sh
miyu pkg install shorin-niri-use
```

安装以后，AI 平时只看到技能的名字和一句说明，需要操作桌面时才会自己读取技能正文；你也可以在输入框里写 `$niri-agent`，点名让 AI 使用这份技能。

## 让 AI 使用你的鼠标和键盘

有些窗口不能在后台操作，例如你已经打开的 Chromium、VS Code，或者你正在运行的游戏。如果你希望 AI 直接操作这样的窗口，可以对 AI 说「用我的鼠标和键盘操作」。此时 AI 会移动你的光标、切换你的焦点；你一动鼠标或键盘，AI 的操作就会立刻停止。

> 不要让 AI 操作带有反作弊的联机游戏，因为反作弊可能会把它当成外挂。

## 依赖

使用这份技能需要满足以下条件：

- **[SHORiN-KiWATA/niri](https://github.com/SHORiN-KiWATA/niri)**：`niri msg agent`（代理座位 agent seat，也就是第二套指针和键盘）是这个分支添加的功能。官方的 niri 没有这个功能，所以安装官方的 niri 也无法使用这份技能。这份技能需要带有 `niri msg agent guide` 命令的版本，如果 AI 提示版本太旧，更新 niri 即可。
- 读取窗口里的控件、打开带有你登录状态的 Firefox，都需要 Python 3.11 或更新的版本；打开 Firefox 还需要 `rsync`。
- 读取窗口里的控件还需要 PyGObject 和 AT-SPI：运行 `python3 -c "import gi; gi.require_version('Atspi', '2.0')"`，如果不报错，就说明已经满足条件。
- Miyu 核心需要从桌面会话里启动，这样核心才能拿到 niri 的套接字和会话的 D-Bus。

## 包里有什么

这个技能包里有以下两个文件：

| 文件 | 内容 |
|---|---|
| `skills/niri-agent/SKILL.md` | 技能正文：让 AI 先运行 `niri msg agent guide` 学会用法，再加上几条规矩，例如使用你的鼠标和键盘之前先问你 |
| `art/logo.png` | 软件包的图标，就是 niri 的图标 |

完整的操作说明和两个辅助命令（`niri msg agent ui`、`niri msg agent firefox`）都在 niri 里，所以 AI 读到的说明总是和你安装的 niri 版本一致。如果想看这份说明，运行：

```sh
niri msg agent guide
```

## 许可证

这个技能包使用 GPL-3.0-or-later 许可证，和 niri 相同。

软件包的图标 `art/logo.png` 是 niri 项目的图标，由 niri 仓库里的 [`docs/wiki/logo/niri-icon.svg`](https://github.com/YaLTeR/niri/blob/main/docs/wiki/logo/niri-icon.svg) 渲染成 512×512 的 PNG，使用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可证。
