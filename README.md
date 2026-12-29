# 水墨 · Ink Wash

适用于 Orca 的浅色与深色主题，配有同名终端色板。
Light and dark themes for Orca with matching terminal palettes.

![宣纸与松烟的界面、Kotlin 高亮和终端配色示意 / Paper and Soot color preview](images/cover.png)

## 选一张纸，磨一方墨

**水墨 · 宣纸** 用暖白底和浓墨字，侧栏比编辑区略深。**水墨 · 松烟** 用偏青的烟灰底和米白字，让侧栏、编辑区与当前选中行形成三个明度层次。

两套配色都用朱砂标记焦点和删除行，松绿标记新增行，青黛标记链接与函数。封面山景仅用于展示，编辑区保留纯色背景。

## 安装

需要 Orca 1.4.246 或更高版本。下载并解压 ZIP，在含有 `orca-plugin.json` 的目录中运行以下命令。

```sh
orca plugin install "$PWD" --json
```

在 Linux 上将命令中的 `orca` 换成 `orca-ide`。

1. 在 Orca 设置中搜索「主题」，将浅色和深色应用主题分别设为「水墨 · 宣纸」和「水墨 · 松烟」。
2. 编辑器可跟随应用主题。若已单独指定编辑器配色，可以在此切换。
3. 终端主题独立设置。选择同名色板，或保留原来的终端配色。

本插件只提供配色，不运行代码，也不改变应用图标、字体或快捷键。

## English

**Paper (水墨 · 宣纸)** pairs dark ink with warm paper. **Soot (水墨 · 松烟)** pairs ivory text with a cool charcoal surface. Both use vermilion for focus and deletions, pine green for additions, and indigo for links and functions. The mountains appear only in the cover illustration.

### Install and select a theme

Use Orca 1.4.246 or later. Extract the ZIP, open a terminal in the folder containing `orca-plugin.json`, and run the command above. On Linux, use `orca-ide` in place of `orca`.

1. Search for “theme” in Orca settings. Choose **水墨 · 宣纸** for light mode and **水墨 · 松烟** for dark mode.
2. Set the editor to follow the app theme if you previously chose a separate editor theme.
3. Select the matching terminal palettes separately, or keep your existing terminal colors.

This theme contains no executable code. Your app icon, fonts, and shortcuts stay unchanged.
