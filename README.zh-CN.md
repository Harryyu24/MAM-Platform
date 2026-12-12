# MAM Platform · 数学应用与建模平台

**Mathematical Application & Modeling**

**Understand → Model → Improve｜理解 → 建模 → 改进**

[English](README.md) · [使用指南](docs/USER_GUIDE.zh-CN.md) · [版本说明](CHANGELOG.zh-CN.md) · [版本下载](https://github.com/Harryyu24/MAM-Platform/releases) · [问题反馈](https://github.com/Harryyu24/MAM-Platform/issues)

MAM Platform 依托 SketchUp，为中小学生提供数学探究与三维建模环境，帮助学生把公式、参数关系和几何变换与空间模型联系起来。

学生负责数学思考、模型设计、结果评价与修正；确定性工具支持计算与建模，生成式 AI 拓展设计探索。

## 当前状态

**V1.4.0 正在验证中，目前尚未公开发布安装包。**

本仓库用于公开介绍、使用文档、版本说明和用户反馈。经确认的正式安装包将通过 [GitHub Releases](https://github.com/Harryyu24/MAM-Platform/releases) 提供。SketchUp 安装、原生操作和兼容性实机验证尚未完成；支持的 SketchUp 与操作系统版本将在发布时说明，目前不承诺兼容范围。

## 七个功能模块

| 编号 | 正式名称 | 数学探究内容 |
| --- | --- | --- |
| 01 | Motion Generation | 推拉、旋转、扫掠、放样 |
| 02 | Geometric Transformation | 平移、旋转、镜像、缩放、剪切、阵列 |
| 03 | Boolean Operations | 实体的并集、交集和差集 |
| 04 | Parametric Modeling | 六类模型、数学公式、参数调节和动态预览 |
| 05 | Projection & Views | 主视、俯视、左视和立体平行投影 |
| 06 | AI Generate Object | 结构化提示词与 Meshy 三维设计探索 |
| 07 | AI Render | 结构化提示词与 Veras 视觉探索 |

公共图形工作区提供 **A—F 暂存位**，保存几何对象的独立副本。参数模型库包含波形曲面、正多边形棱柱、圆台、旋转曲面、扭转棱柱和径向波纹曲面。

## 从问题走向模型改进

1. **理解**：识别问题中的量、关系和约束。
2. **建模**：选择几何结构、调整参数，观察模型特征。
3. **改进**：对照设计约束评价结果，解释差异，再作修正。

例如：固定正多边形棱柱的边长和高度，只改变底面边数。先预测底面范围与体积如何变化，再利用模型检查推理。更多任务见[使用指南](docs/USER_GUIDE.zh-CN.md)。

## 确定性数学工具与生成式 AI

**01—05** 使用确定性数学和几何运算。曲面以网格离散近似，分段数量会影响近似程度；轻量预览用于观察数学结构，不提供工程级渲染或精确隐藏线判断。运动生成和布尔示例有明确标识，实际结果需要通过 SketchUp 原生操作生成。

**06—07** 在本地组合可编辑的英文提示词，并提供外部 AI 服务链接。MAM 不调用第三方 AI API，不自动上传模型、图片或提示词。访问外部服务由使用者主动操作，可能需要账号或付费。

AI 输出具有随机性，可能偏离比例、对称性或拓扑约束。应逐项评价约束是否满足，不能简单地把两次生成的所有差异归因于某个提示词参数。提示词对照仅保存在当前对话框会话中。

## 安装与开始使用

正式版本发布后，请下载经过确认的 `.rbz`，按照[安装与使用指南](docs/USER_GUIDE.zh-CN.md)操作；更新前备份已有模型。MAM 作为 SketchUp 桌面扩展运行。

## 反馈与建议

请使用[问题反馈或教学建议表单](https://github.com/Harryyu24/MAM-Platform/issues/new/choose)，提供 MAM 版本、SketchUp 版本、操作系统、复现步骤和预期结果，支持中英文。公开提交前删除学生个人信息、身份凭证及内部教学材料。

安装包使用条款和已确认的兼容信息将在正式发布时提供。SketchUp、Meshy、Veras 为第三方产品，其服务遵循各自条款。
