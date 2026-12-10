**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

# RuiC-PoseAtlas Desktop 图标更新

此仓库保存 Windows 桌面版的蓝紫色人台标志，以及嵌入新图标的启动程序。

![RuiC-PoseAtlas Desktop 标志](assets/poseatlas-icon.png)

## 应用到已有的桌面版

1. 退出 RuiC-PoseAtlas。
2. 备份现有的 `RuiC-PoseAtlas.exe`，然后将本仓库 `windows/` 内的 EXE 与 ICO 复制到原安装目录。
3. 如需更新桌面快捷方式，打开它的「属性 → 更改图标」，选择安装目录中的 `RuiC-PoseAtlas.ico`。

启动程序由已有的 Windows 包替换图标资源得到。运行仍需该包自带的 `_internal/` 和 `site/` 目录。图鉴网站、参考图片和独立安装包未包含在本仓库中。

图鉴上游为 [HRuiCcc/RuiC-PoseAtlas](https://github.com/HRuiCcc/RuiC-PoseAtlas)。有关上游软件的许可，请见 [MIT 许可原文](licenses/RuiC-PoseAtlas-MIT.txt)。
