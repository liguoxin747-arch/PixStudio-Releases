# Pix Studio — 官方发布与自动更新

本仓库用于托管 **Pix Studio**（Windows x64）官方安装包与软件内自动增量更新。

## 下载与使用

1. 前往右侧 **[Releases](https://github.com/liguoxin747-arch/PixStudio-Releases/releases/latest)** 下载最新的 `PixStudio-*-Windows-x64.zip`。
2. 右键压缩包选择 **「全部解压」**，双击 `PixStudio.exe` 即可直接使用（已自带 .NET 8 桌面运行时、PhotoCraft 图像引擎、Okeinla 1.2 本地 RAW AI 降噪模型与 Lensfun 镜头库）。
3. 后续发布新版本时，打开软件将自动检测更新，或点击菜单 **「帮助 → 检查更新…」** 一键增量升级，无需重复下载完整包。

## 核心特性

- **图库与修改照片双模块**：Lightroom Classic 风格深色工作流，支持星级、旗标、快捷收藏夹、筛选与实时直方图。
- **实时 GPU/CPU 调色预览**：10 大调色面板（基本 / 色调曲线 / 混色器 / 颜色分级 / 细节 / 镜头校正 / 变换 / 镜头模糊 / 效果 / 校准）+ 5 大编辑工具（含独立局部蒙版）。
- **RAW AI 降噪（Okeinla 1.2）**：DirectML GPU 加速本地降噪（自动 Bayer / 线性 RGB），100% 像素级对比预览。
- **专业导出工作台**：单张/批量统一深色导出界面、预设管理、画质/位深/长边缩放与永不覆盖原图保护。
- **在线自动增量更新**：基于 GitHub Releases + SHA-256 校验，秒级更新且完整保留照片目录与调色预设。