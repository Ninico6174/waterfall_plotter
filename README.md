# Schottky Data Waterfall Visualizer (肖特基数据瀑布图交互式可视化工具)

这是一个基于 Python 开发的交互式数据可视化工具，专门用于读取、解析 Schottky（肖特基）频谱，可以读取 `.npz` 数据、'.data'文件，并动态绘制高分辨率的**时频瀑布图（Waterfall Plot / Spectrogram）**。

## waterfallPLOt_npz 核心功能
读取频谱npz文件
- **图形化交互界面 (GUI)**：基于 `tkinter` 搭建，告别繁琐的代码修改，直接弹窗选取文件。
- **智能时间解析**：内置正则表达式，自动从符合规范的文件名（如 `*_\d{4}-\d{2}-\d{2}T\d{2}-\d{2}-\d{2}.npz`）中提取实验初始时间；若提取失败，支持手动输入补全。
- **动态频率缩放**：可在 GUI 界面中自由指定频率下限（Frequency Min）与上限（Frequency Max），精准观测目标频段。

## 🛠️ 环境依赖与安装

在运行本项目之前，请确保你的 Python 环境中已安装以下核心依赖库：

```bash
pip install numpy matplotlib
