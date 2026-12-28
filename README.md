<div align="center">

# Pix Studio

**Rust 引擎驱动的轻量化本地摄影管理与 RAW 调色工作站**

[![Latest Release](https://img.shields.io/github/v/release/liguoxin747-arch/PixStudio-Releases?style=flat-square&color=85E0C5&label=Release)](https://github.com/liguoxin747-arch/PixStudio-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-2B4946?style=flat-square)](https://github.com/liguoxin747-arch/PixStudio-Releases/releases/latest)
[![Core Engine](https://img.shields.io/badge/Core%20Engine-Rust-CE422B?style=flat-square)](https://github.com/storytold/photocraft)
[![Offline](https://img.shields.io/badge/100%25-Local%20%26%20Offline-1F3435?style=flat-square)](#)

[下载最新版本](https://github.com/liguoxin747-arch/PixStudio-Releases/releases/latest) · [功能概览](#功能概览) · [快捷键](#常用快捷键) · [开源致谢](#核心技术与开源致谢)

</div>

---

## 简介

Pix Studio 是一款面向 Windows 平台的本地摄影管理与 RAW 后期工作站，采用 Lightroom Classic 风格的深色双模块布局，专注**选片筛选**与**实时调色**两项核心工作流，去除打印、Web、地图与云端服务等冗余模块。

- **Rust 高性能图像引擎**：底层非破坏性图像处理、16 位色彩管线、Camera Raw 调色与多格式导出由 **Rust** 编写的 PhotoCraft 引擎驱动，兼顾计算精度与原生级执行速度。
- **原生轻量，非 Electron 套壳**：采用 Windows 原生桌面架构，启动迅速、资源占用克制，拖动调色滑块可实时预览画面与 RGB 直方图。
- **纯本地离线，原图零风险**：无账号登录、无订阅、不上传照片；所有调色参数、评级与局部蒙版均非破坏性保存在本地目录中，导出与目录清理永不修改或覆盖原始文件。

---

## 功能概览

### 1. 照片选片、筛选与评级
- **旗标、星级与颜色标签**：支持留用 / 排除 / 清除旗标、0–5 星评级与 5 色标签（红 / 黄 / 绿 / 蓝 / 紫）；排除照片在网格与胶片条中自动压暗标红，卡片底部可直接点击评级并显示颜色识别条。
- **多条件筛选**：支持按文件名、相机、镜头、标题搜索，以及旗标多选、星级比较（`≥` / `=` / `≤`）、多色标与调色状态组合筛选；胶片条右上角内置快捷筛选，在调色界面无需切回图库即可筛片。
- **高效选片辅助**：支持「自动前进」模式（或按住 `Shift` + 快捷键）标记后自动切换下一张，支持 `Ctrl+Backspace` 一键从目录移出已排除照片（保留磁盘原文件）。

### 2. 实时调色与编辑工具
- **5 大编辑工具**：基础编辑、裁剪与拉直（三分法网格与比例锁定）、内容感知污点移除、红眼校正，以及独立的**局部蒙版面板**（径向 / 线性 / 画笔、羽化、反选、红底叠加与 12 项局部参数实时调整）。
- **10 大调色面板**（均支持独立开关）：基本、可拖拽单调三次样条色调曲线（RGB / 红 / 绿 / 蓝）、8 色带 HSL 混色器、4 轮颜色分级、细节、**Lensfun 镜头配置文件校正**（自动匹配机身与镜头，校正畸变 / 暗角 / 横向色差）、变换、镜头模糊、效果（晕影与颗粒）、校准。
- **检视与对比**：支持 `100%` / `200%` 物理像素原片查看与后台邻图预读、`I` 键循环切换左上角参数白字、`\` 修改前后对比、`Y` 并排对比、历史记录与调色预设。

### 3. 本地 RAW AI 降噪（Okeinla 1.2）
- 内置 **Bayer 感光阵列联合降噪去马赛克** 与 **线性 Rec.2020 RGB** 双模型（兼容 X-Trans 等非 Bayer 传感器）。
- 通过 **DirectML** 调用本地 GPU 分块加速推理（不支持时自动回退 CPU），提供 100% 局部左右分屏实时对比、「降噪强度 / 保留细节」微调及批量同步导出。

### 4. 统一导出工作台
- 整合单张与批量导出为统一深色弹窗，内置 4 套常用预设（原尺寸高画质 JPG、社交平台 2048px、16 位 LZW 存档 TIFF、无损 PNG）并支持保存自定义预设。
- 导出前实时预览输出文件名、路径、裁剪/缩放后尺寸与生效管线标签；支持 JPEG 画质（60–100）、PNG、TIFF 16/8 位与 LZW 无损压缩、Lanczos 长边缩放（不放大原图）及重名自动编号/跳过。

### 5. 免安装分发与自动增量更新
- 完整压缩包已内置 .NET 8 运行时、Rust 图像引擎、RAW AI 双模型与 Lensfun 镜头库，解压即用。
- 支持启动静默检查更新与「帮助 → 检查更新…」，后续升级仅需下载数百 KB 增量更新包（SHA-256 校验），自动替换重启并完整保留照片目录与所有预设。

---

## 下载与使用

1. 前往 [Releases](https://github.com/liguoxin747-arch/PixStudio-Releases/releases/latest) 下载最新的 `PixStudio-*-Windows-x64.zip`。
2. 右键压缩包选择「全部解压」，保留 `PixStudio.exe` 与同级 `App` 文件夹。
3. 双击 `PixStudio.exe` 启动，将照片或文件夹拖入窗口即可导入（支持 ARW / CR2 / CR3 / NEF / DNG / RAF / RW2 / ORF / PEF 及 JPG / PNG / TIFF 等格式）。

---

## 常用快捷键

| 分类 | 快捷键 | 说明 |
| --- | --- | --- |
| 模块与视图 | `G` / `E` / `D` | 图库网格 / 放大视图 / 修改照片 |
| 星级评级 | `0`–`5`（含小键盘）· `[` / `]` | 设置 0–5 星 · 降低/提高 1 星 |
| 旗标与色标 | `P` / `X` / `U` · `6`–`9` | 留用 / 排除 / 清除 · 红 / 黄 / 绿 / 蓝标签 |
| 自动前进 | `Shift` + `P/X/U/0-9` | 标记后自动切换到下一张 |
| 筛选与清理 | `Ctrl+F` / `Ctrl+L` / `Ctrl+Shift+L` / `Ctrl+Backspace` | 搜索 / 启停过滤器 / 清空筛选 / 移出排除片 |
| 对比与检视 | `\` / `Y` / `I` / `Z` | 原图对比 / 并排对比 / 参数白字 / 适应与 100% |
| 编辑与导出 | `R` / `Q` / `O` · `Ctrl+Shift+C/V` · `Ctrl+Shift+E` | 裁剪 / 移除 / 蒙版叠加 · 复制粘贴调色 · 导出 |

---

## 核心技术与开源致谢

Pix Studio 基于以下开源项目与开放数据集构建，感谢各位原作者与贡献者（完整第三方许可文件位于安装包 `App\Engine` 目录内）：

| 技术 / 项目 | 核心用途 | 作者 / 组织 | GitHub / 开源地址 | 协议 |
| --- | --- | --- | --- | --- |
| **PhotoCraft**（Rust） | 核心非破坏性图像处理与调色渲染引擎（Camera Raw、曲线、混色器、移除修复、红眼、镜头模糊、色彩管理、多格式导出） | ArtCraft Team (`storytold`) & Contributors | https://github.com/storytold/photocraft · https://github.com/storytold/craft-libs | MIT / Apache-2.0 |
| **Okeinla 1.2** | 本地 RAW AI 传感器降噪模型（Bayer & 线性 Rec.2020 RGB） | Ayéda Okambawa (`AyedaOk`) | https://github.com/AyedaOk/okeinla · https://huggingface.co/AyedaOk/okeinla | GPL-3.0-only |
| **NAFNet** | Okeinla 所基于的图像恢复骨干网络架构 | Megvii Research (`megvii-research`) | https://github.com/megvii-research/NAFNet | MIT |
| **RawNIND** | RAW 自然图像降噪与去马赛克研究及数据集 | Benoit Brummer (`trougnouf`) & Christophe De Vleeschouwer | https://github.com/trougnouf/rawnind_jddc | CC BY-SA 4.0 |
| **Restorer / RawForge** | Okeinla 训练流程参考框架 | `rymuelle` | https://github.com/rymuelle/Restorer | — |
| **LibRaw 0.22.3** | 相机 RAW 原始感光阵列解码与色彩矩阵提取 | LibRaw LLC (`LibRaw`) | https://github.com/LibRaw/LibRaw | CDDL-1.0 / LGPL-2.1 |
| **Lensfun Database** | 机身与镜头光学标定数据库 | Lensfun Contributors (`lensfun`) | https://github.com/lensfun/lensfun | CC BY-SA 3.0 |
| **ONNX Runtime & DirectML** | Windows 本地 GPU / CPU 深度学习推理运行时 | Microsoft (`microsoft`) | https://github.com/microsoft/onnxruntime · https://github.com/microsoft/DirectML | MIT |
| **.NET 8 & WPF** | Windows 原生轻量桌面框架与独立运行时 | Microsoft & .NET Foundation (`dotnet`) | https://github.com/dotnet/wpf · https://github.com/dotnet/runtime | MIT |