# 工作流协议：简历双轨制 (Resume Dual-Track System)

当用户输入新的 JD 时，必须严格执行以下双轨流程：

### 1. 知识库归档 ([analysis.md](http://analysis.md))

- **定位**：面试准备资料，包含所有分析过程。
- **动作**：在文件末尾追加 `## 2026-07-XX - [公司名] - [岗位名]`。
- **内容**：
  - **SWOT 分析**：基于 JD 深度拆解。
  - STAR 拆解：针对简历中的关键项目，进行 STAR Breakdown 梳理，作为面试准备素材。
  - **匹配度评分**：1-100 分。
  - **面试策略**：针对 Gaps 的补救方案，针对 Strengths 的强化方案。



### 2. 简历对外重构 (resume-public.html)

- **定位**：HR 看到的投递版本。
- **动作**：根据 JD 核心关键词重写 Executive Highlights 及经历侧重。
- **约束**：
  - 严禁出现 SWOT、评分、面试策略等任何分析类内容。
  - 仅保留精炼后的项目描述，严禁输出任何 STAR Breakdown 结构。
  - **保留**原始的 UI 组件（‘保存为 PDF’按钮、@media print 配置）。
- **质检**：执行全局 QA 协议（语法、逻辑、专业度检查）。

### 3. 交付要求

- 操作完成后，必须回复：“[analysis.md](http://analysis.md) 已完成归档，resume-public.html 已完成重构与质检。”

