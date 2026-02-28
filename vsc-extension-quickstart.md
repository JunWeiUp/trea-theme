# VS Code 颜色主题扩展入门

## 文件夹结构

- 本文件夹包含颜色主题扩展所需的全部文件。
- **package.json** — 清单文件，定义主题文件路径及基础主题。
- **themes/trae-theme.json** — 颜色主题定义文件。

## 快速开始

- 按 **F5** 打开新窗口并加载扩展。
- 打开主题选择器：`文件 > 首选项 > 主题 > 颜色主题`，或使用命令 **Preferences: Color Theme**（`Ctrl+K Ctrl+T` / Mac：`Cmd+K Cmd+T`）选择主题。
- 打开有语法高亮的文件。要查看作用域，在命令面板（`Ctrl+Shift+P` / Mac：`Cmd+Shift+P`）中运行 **Developer: Inspect Editor Tokens and Scopes**。

## 修改主题

- 对主题文件的修改会即时应用到「扩展开发宿主」窗口。

## 适配 Visual Studio Code

- 着色基于标准 TextMate 主题，颜色通过一个或多个 **scopes** 匹配。

更多关于 scopes 的说明见 [Color Theme 文档](https://code.visualstudio.com/api/extension-guides/color-theme)。

## 安装扩展

- **本地使用**：将扩展复制到 `<用户主目录>/.vscode/extensions`，重启 VS Code。
- **发布分享**：参见 [发布扩展](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)。
