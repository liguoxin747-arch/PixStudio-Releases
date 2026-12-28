# Pix Studio — 官方发布与自动更新

本仓库用于托管 **Pix Studio**（Windows x64）官方独立免安装分发包与软件内自动增量更新。

## 下载与使用

1. 前往右侧 **[Releases](https://github.com/liguoxin747-arch/PixStudio-Releases/releases/latest)** 下载最新的 `PixStudio-*-Windows-x64.zip`。
2. 右键压缩包选择 **「全部解压」**，双击 `PixStudio.exe` 即可直接使用（已自带 .NET 8 桌面运行时、PhotoCraft 图像引擎、Okeinla 1.2 本地 RAW AI 降噪模型与 Lensfun 镜头库）。
3. 后续发布新版本时，打开软件将自动检测更新，或点击菜单 **「帮助 → 检查更新…」** 一键增量升级，无需重复下载完整包。

## 核心特性

- **图库筛选与评级工作流**：完整支持旗标（留用 `P` / 排除 `X` / 清除 `U`）、星级（`0-5` / `[` `]`）、颜色标签（`6` 红 / `7` 黄 / `8` 绿 / `9` 蓝 / 紫）、自动前进选片（`Shift` + 快捷键）、多条件属性筛选（`Ctrl+F` 搜索 / `Ctrl+L` 切换过滤器 / `Ctrl+Shift+L` 清空 / `Ctrl+Backspace` 移出已排除照片）及胶片条快捷筛选。
- **实时调色工作站**：Lightroom Classic 风格深色界面，含 10 大调色面板（基本 / 色调曲线 / 混色器 / 颜色分级 / 细节 / 镜头校正 / 变换 / 镜头模糊 / 效果 / 校准）与 5 大编辑工具（含独立局部蒙版）。
- **RAW AI 降噪（Okeinla 1.2）**：DirectML GPU 加速本地降噪（自动 Bayer / 线性 RGB），支持 100% 像素级对比预览。
- **专业导出工作台**：单张/批量统一深色导出弹窗、内置与自定义预设、实时输出文件名与分辨率预估、JPEG 画质 / PNG / 16 & 8 位 LZW TIFF、长边缩放与永不覆盖原图保护。
- **在线自动增量更新**：基于 GitHub Releases + SHA-256 校验，秒级更新且完整保留照片目录与调色预设。

## 核心技术与开源致谢

Pix Studio 的实现基于以下优秀的开源项目与开放数据集，在此向各位原作者与贡献者致以诚挚感谢（完整第三方许可证随软件内置于 `App\Engine` 目录中）：

| 技术 / 项目 | 核心用途 | 作者 / 组织 | 开源地址 | 协议 |
| --- | --- | --- | --- | --- |
| **PhotoCraft**（photocraft-cli） | 核心非破坏性图像处理与调色渲染引擎（Camera Raw、曲线、混色器、移除修复、红眼、镜头模糊、色彩管理、多格式导出） | ArtCraft Team (storytold) & PhotoCraft Contributors | https://github.com/storytold/photocraft （核心库：https://github.com/storytold/craft-libs ） | MIT / Apache-2.0 |
| **Okeinla 1.2** | 本地 RAW AI 传感器降噪模型（Bayer 联合降噪去马赛克 & 线性 Rec.2020 RGB 降噪） | Ayéda Okambawa (AyedaOk) | https://github.com/AyedaOk/okeinla （模型权重：https://huggingface.co/AyedaOk/okeinla ） | GPL-3.0-only |
| **NAFNet** | Okeinla 所基于的图像恢复骨干网络架构 | Megvii Research (megvii-research) | https://github.com/megvii-research/NAFNet | MIT |
| **RawNIND** | Okeinla 所基于的 RAW 自然图像降噪与去马赛克研究及数据集 | Benoit Brummer (	rougnouf) & Christophe De Vleeschouwer | https://github.com/trougnouf/rawnind_jddc | CC BY-SA 4.0 |
| **Restorer / RawForge** | Okeinla 训练流程参考的损失函数与训练框架 | ymuelle | https://github.com/rymuelle/Restorer | — |
| **LibRaw 0.22.3** | 相机 RAW 原始感光阵列解码、黑白电平与色彩矩阵提取（PixSensor.dll） | LibRaw LLC (LibRaw) | https://github.com/LibRaw/LibRaw | CDDL-1.0 / LGPL-2.1 |
| **Lensfun Database** | 机身与镜头配置文件标定数据库（畸变 / 暗角 / 横向色差校正） | Lensfun Contributors (lensfun) | https://github.com/lensfun/lensfun | CC BY-SA 3.0 |
| **ONNX Runtime & DirectML** | Windows 本地 GPU（DirectML）与 CPU 深度学习推理运行时 | Microsoft (microsoft) | https://github.com/microsoft/onnxruntime · https://github.com/microsoft/DirectML | MIT |
| **.NET 8 & WPF** | Windows 原生桌面应用框架与独立运行时打包 | Microsoft & .NET Foundation (dotnet) | https://github.com/dotnet/wpf · https://github.com/dotnet/runtime | MIT |