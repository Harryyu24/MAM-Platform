# MAM Platform · 数学应用与建模平台

**Mathematical Application & Modeling**

**Understand → Model → Improve｜理解 → 建模 → 改进**

[English](README.md) · [下载 V1.9.7](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7) · [使用指南](docs/USER_GUIDE.zh-CN.md) · [版本说明](CHANGELOG.zh-CN.md) · [问题反馈](https://github.com/Harryyu24/MAM-Platform/issues)

MAM Platform 依托 SketchUp，为中小学生提供数学探究与三维建模环境，帮助学生把公式、参数关系和几何变换与空间模型联系起来。

学生负责数学思考、模型设计、结果评价与修正；确定性工具支持计算与建模，生成式 AI 拓展设计探索。

## 当前状态

**V1.9.7 已发布。** 下载 [MAM_Platform_V1.9.7.rbz](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/MAM_Platform_V1.9.7.rbz) 和 [SHA-256 校验文件](https://github.com/Harryyu24/MAM-Platform/releases/download/v1.9.7/SHA256SUMS.txt)。

**限时版有效期至 2027 年 6 月 30 日（含）。** 按电脑本地日期判断，6 月 24 日开始提醒，7 月 1 日起 01–09 模块停止使用。到期不删除已有模型。

本版保留签名前的 DEV 字样和附带说明。请在扩展程序管理器中检查签名，完全退出并重启 SketchUp，确认版本为 V1.9.7。上课前请先用模型副本试运行。

**V1.9.7** 把建模与学习过程联系起来。学生可在 08 和 09 导出探究报告。教师在分析中心批量导入报告，比较不同题目的表现，查看学生改动参数的顺序，再决定下一步追问什么。

群体统计在本机完成。个体诊断与学生在线助教需单独配置，调用 OpenAI API 可能产生费用。请先核对学校授权和数据保护要求。探究报告为明文 JSON，可能含学生信息，请存放在受限文件夹中。

---

## Recent Seminar Activities

### Paper Worlds — MAM Winter Geometry Art Project 2026–27

Explore the intersection of mathematics, geometry, architecture and paper engineering. Design a three-dimensional pop-up structure that folds flat into a single sheet of paper.

- **Participants:** Grades 5–8
- **Online Submission Deadline:** February 16, 2027 (Shanghai Time)
- **Shortlisted Physical Models Due:** February 22, 2027

**[Visit the Project Website · Student Guide · Online Submission](https://hallowed-geranium-a44.notion.site/Paper-Worlds-44506719ea68812cb85be2ac99c3f36c)**

---

## 九个功能模块

| 编号 | 正式名称 | 数学探究内容 |
| --- | --- | --- |
| 01 | Motion Generation | 推拉、旋转、扫掠、放样 |
| 02 | Geometric Transformation | 平移、旋转、镜像、缩放、剪切、阵列 |
| 03 | Boolean Operations | 实体的并集、交集和差集 |
| 04 | Parametric Modeling | 六类模型、水平截面、高度热力图和径向剖面 |
| 05 | Projection & Views | 主视、俯视、左视和立体平行投影 |
| 06 | AI Generate Object | 结构化提示词与 Meshy 三维设计探索 |
| 07 | AI Render | 结构化提示词与 Veras 视觉探索 |
| 08 | Inquiry I — Spatial Modeling | 限时读图重构，记录调参过程 |
| 09 | Inquiry II — Programmable Geometry | 设计结构、观察模拟、对照实测 |

公共图形工作区提供 **A—F 暂存位**，保存几何对象的独立副本。参数模型库包含波形曲面、正多边形棱柱、圆台、旋转曲面、扭转棱柱和径向波纹曲面。

## 从问题走向模型改进

1. **理解**：识别问题中的量、关系和约束。
2. **建模**：选择几何结构、调整参数，观察模型特征。
3. **改进**：对照设计约束评价结果，解释差异，再作修正。

例如：固定正多边形棱柱的边长和高度，只改变底面边数。先预测底面范围与体积如何变化，再利用模型检查推理。更多任务见[使用指南](docs/USER_GUIDE.zh-CN.md)。

## 确定性数学工具与生成式 AI

**01—05** 使用确定性数学和几何运算。曲面以网格离散近似，分段数量会影响近似程度；轻量预览用于观察数学结构，不提供工程级渲染或精确隐藏线判断。运动生成和布尔示例有明确标识，实际结果需要通过 SketchUp 原生操作生成。

**06—07** 在本地组合可编辑的英文提示词，并提供外部 AI 服务链接。这两个模块不调用第三方 AI API，不自动上传模型、图片或提示词。访问外部服务由使用者主动操作，可能需要账号或付费。

AI 输出具有随机性，可能偏离比例、对称性或拓扑约束。应逐项评价约束是否满足，不能简单地把两次生成的所有差异归因于某个提示词参数。提示词对照仅保存在当前对话框会话中。

## 安装与开始使用

请从 [V1.9.7 Release](https://github.com/Harryyu24/MAM-Platform/releases/tag/v1.9.7) 下载 `.rbz`，按照[安装与使用指南](docs/USER_GUIDE.zh-CN.md)操作；更新前备份已有模型。MAM 作为 SketchUp 桌面扩展运行。

## 轻量课堂 HTML 工具

[**MAM Projection Lab V1.0**](classroom-tools/projection-lab/README.md) 用于教师课堂演示**三视图投影**，**关键任务和视图标签中英双语对照**，操作和详细提示以中文为主。单个受保护 HTML 文件约 **207 KiB**，便于保存并在教学电脑使用，可独立于 SketchUp 扩展打开。

[下载 HTML](https://github.com/Harryyu24/MAM-Platform/raw/refs/heads/main/classroom-tools/projection-lab/MAM_Projection_Lab_V1.0_Protected.html)。课前请向资源提供者获取展示密码，使用方法见[英文快速指南](classroom-tools/projection-lab/README.md)。

## 反馈与建议

请使用[问题反馈或教学建议表单](https://github.com/Harryyu24/MAM-Platform/issues/new/choose)，提供 MAM 版本、SketchUp 版本、操作系统、复现步骤和预期结果，支持中英文。公开提交前删除学生个人信息、身份凭证及内部教学材料。

如有 MAM 使用或再分发方面的问题，请通过 [Issues](https://github.com/Harryyu24/MAM-Platform/issues) 联系维护者。SketchUp、Meshy、Veras 为第三方产品，其服务遵循各自条款。
