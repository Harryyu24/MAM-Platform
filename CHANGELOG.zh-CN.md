# 版本说明

[English](CHANGELOG.md) · [平台介绍](README.zh-CN.md)

## 1.9.7 — 2026-12-29

[下载 V1.9.7](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7) · 有效期至 2027 年 6 月 30 日（含）

- 08 探究 I — 空间建模保留 S、S+、H 和九道默认题，支持自定义题库及报告导出。
- 09 探究 II — 可编程几何提供承载能力和变形控制探究，支持模拟、项目导入和报告导出。
- 分析中心支持批量导入、本地群体统计和个体操作轨迹。修复三维工作区初始化失败导致教师无法登录的问题。
- 教师个体报告与学生在线提示可分别设置模型和用量模式。

群体统计在本机完成。个体诊断与学生在线助教需单独配置，调用 OpenAI API 可能产生费用。请先核对学校授权和数据保护要求。探究报告为明文 JSON，可能含学生信息，请存放在受限文件夹中。

本次发布使用负责人已确认实机运行、签名有效及素材可公开的安装包。包内 17 个 Ruby 实现文件已加密，入口、前端和图片仍可读取。为保留原始签名，安装包内仍有 DEV 字样和签名前的说明。签名状态请以 SketchUp 扩展程序管理器为准。未提供实测操作系统和 SketchUp 版本。

[MAM_Platform_V1.9.7.rbz](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/MAM_Platform_V1.9.7.rbz) · [SHA256SUMS.txt](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/SHA256SUMS.txt) · 735,362 字节

SHA-256 `c44da61052ab2123fbbd1eba5b60dba9811829db6e0b03ce642e860e3da3c82d`

## 1.8.1 — 2026-12-25

[下载 V1.8.1](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.8.1)。**限时版有效期至 2027 年 6 月 30 日（含）。** 按电脑本地日期判断，6 月 24 日开始提醒，7 月 1 日起 01–08 模块停止使用。到期不删除已有模型。

- 01–03 采用透明面与分色棱线。04 可查看动态水平截面、波形高度热力图和径向剖面。两类波形共用周期数 f。
- 05 加入推拉与小立方体堆叠的多视图探究。08 空间训练 1 设 S、S+、H 三级，每题开始后限时 60 秒，H 逐题批改，按年级达标后还可以挑战剩余题目。
- 13 个内部 Ruby 文件已加密，前端仍可读取。负责人已确认 SketchUp 实机运行、签名有效和案例素材可公开。未提供具体操作系统及 SketchUp 版本，请在课堂使用前用模型副本试运行。原件保留了签名前的 DEV 和未签名说明。

[MAM_Platform_V1.8.1.rbz](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.8.1/MAM_Platform_V1.8.1.rbz) · 554330 bytes · [SHA256SUMS.txt](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.8.1/SHA256SUMS.txt)

```text
170befac6ce6b12b9aeff22406b2b708db60f1a84e5cdd26df3dff8be1ac889e
```

## 1.4.0 — 2026-12-12

[下载 V1.4.0](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.4.0)。负责人已授权发布，并确认在本地 MacBook 完成 SketchUp 实机验证，签名有效。

### 新增与改进

- 01—05 轻量几何预览，按模块提供代表性示例、实际输入只读快照及实际执行结果快照。
- 六种参数模型：波形曲面、正多边形棱柱、圆台、旋转曲面、扭转棱柱和径向波纹曲面。
- 面向 Meshy 与 Veras 的本地英文提示词组合、自由编辑、轮次对照及设计约束评价指导。
- 保留原有模块编号、公共图形工作区及 A—F 暂存机制。

### Bug 修复

- 修复平移预览中不同顶点移动距离不同的错误；所有顶点现在按同一指定向量移动，保持形状。

### 验证与限制

- 开发环境中的源码语法、数学网格、输入校验、提示词状态及打包检查已通过。
- 2026 年 12 月 12 日，负责人确认已在本地 MacBook 完成 SketchUp 实机验证且签名有效；未提供具体 SketchUp/macOS 版本及逐项用例记录，不据此推断其他系统或版本的兼容性。
- 任意输入的运动与布尔结果由 SketchUp 执行后计算；代表性示例不等同于实际输入的几何求解。
- Canvas 使用简化深度排序，不精确判定隐藏线；曲面采用离散近似。
- AI 提示词历史仅在当前会话保留；外部 AI 结果不保证满足几何约束。

### 安装包完整性

- 下载文件：`MAM_Platform_V1.4.0.rbz`，489610 字节，含 13 个内部 Ruby 加密文件及签名文件；前端资源仍可读取。
- SHA-256：`db828a4a0b60464f69cfc7bff990316e54221a88d4cdd33b73269910a2154101`。
- 负责人提供的签名包内容未改动，仅规范下载文件名。包内历史 README 仍保留签名前的 DEV/unsigned 字样；本版本说明记录当前发布状态及负责人确认的签名状态。

## 公开仓库整理 — 2026-12-12

- 建立中英文平台介绍、使用指南、版本说明和反馈表单。
- 最初的文档整理先于本次 V1.4.0 软件发布；正式安装包见上方版本链接。
