# Trae 主题

一款适用于 Visual Studio Code 的深色颜色主题扩展。

## 介绍

**Trae** 是基于 VS Code 深色界面（`vs-dark`）的语法高亮主题，通过 `themes/trae-theme.json` 定义各语言与编辑器元素的颜色，适合长时间编码使用。

- 深色背景，减轻眼疲劳  
- 标准 TextMate 作用域，兼容常见语言  
- 轻量单主题扩展，无额外依赖  

## 使用指南

### 安装

**方式一：从 VSIX 安装（推荐）**

1. 在项目目录下找到 `trae-0.0.1.vsix`（或当前版本对应的 `.vsix` 文件）。
2. 在 VS Code 中打开命令面板：`Ctrl+Shift+P`（Mac：`Cmd+Shift+P`）。
3. 运行 **Extensions: Install from VSIX...**，选择该 `.vsix` 文件。
4. 安装完成后按提示重新加载窗口。

**方式二：手动安装**

1. 将整个扩展文件夹复制到：
   - **Windows**：`%USERPROFILE%\.vscode\extensions`
   - **macOS / Linux**：`~/.vscode/extensions`
2. 文件夹名需包含发布者与版本（如 `trae-0.0.1`）。
3. 重启 VS Code。

### 切换为主题

1. 菜单：**文件 > 首选项 > 主题 > 颜色主题**。
2. 快捷键：`Ctrl+K Ctrl+T`（Mac：`Cmd+K Cmd+T`）。
3. 在列表中选择 **trae-theme**。

### 开发与修改主题

若需自行修改颜色或参与开发：

1. 用 VS Code 打开本仓库根目录。
2. 按 **F5** 启动「扩展开发宿主」窗口，新窗口会加载本扩展。
3. 在宿主窗口中切换为 **trae-theme**，然后编辑 `themes/trae-theme.json`，修改会即时生效。
4. 查看某段代码的 TextMate 作用域：命令面板中运行 **Developer: Inspect Editor Tokens and Scopes**，点击对应位置即可。

更多主题开发说明见 [vsc-extension-quickstart.md](./vsc-extension-quickstart.md)。

## 项目结构

```
trae/
├── package.json              # 扩展清单（主题注册等）
├── themes/
│   └── trae-theme.json       # 颜色主题定义
├── README.md                 # 本说明
├── vsc-extension-quickstart.md  # 开发快速入门
└── CHANGELOG.md              # 更新记录
```

## 相关链接

- [VS Code 颜色主题文档](https://code.visualstudio.com/api/extension-guides/color-theme)
- [发布扩展到市场](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
