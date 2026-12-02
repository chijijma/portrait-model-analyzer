# Portrait Model Analyzer

> 人像面部建模特征分析与最佳拍摄角度策划 AI Agent Skill。  
> An AI Agent Skill for portrait facial modeling analysis, flattering camera angles, lighting plans, and client-ready HTML/PDF reports.

---

## 这是什么？

**Portrait Model Analyzer** 是一款融合人像摄影师实战视角与面部美学建模的 AI Agent Skill（兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的 AI 工具）。

它摒弃空泛的“颜值打分”和容貌焦虑话术，将人像摄影师的光学与构图逻辑结构化为 **5 步可执行闭环**：

1. **面部结构与三庭五眼建模**：先判下颌角与长宽比，再定位核心“视觉锚点”，并严格执行防瞎编质检（样本缺失或遮挡项如实标注）。
2. **五官逐项拆解与优缺点权重**：按镜头价值排序，用中性、建设性的视觉摄影语言给出光学扬长避短方案。
3. **Top 3 黄金拍摄角度 & 避坑角度表**：精确量化到**转头度数 + 机位俯仰角度 + 焦段 + 避雷条件**。
4. **光线、焦段、现场引导与妆造**：覆盖相机焦段（含 `24-105mm` 变焦与定焦）与手机 `1x/2x/3x` 换算、现场可直接照念的引导口令、风格适配排行与废片抢救 SOP。
5. **三大交付模式一键切换**：兼顾摄影师自用与客户报告交付。

---

## 三种内置输出模式

| 模式 | 适用场景 | 核心交付物 |
| :--- | :--- | :--- |
| **模式 A（默认 · 摄影师实战版）** | 约拍摸底、模特建档、相机实拍策划 | 完整 Markdown 建模报告 + 现场引导口令 + 可执行 Shot List |
| **模式 B（客户体验版 · 速查卡）** | 快速自拍诊断 / 轻量级咨询体验 | 3 大上镜王牌 + 3 个黄金角度 + 2 个必避雷区 + 手机出片参数 |
| **模式 C（客户深度定制版 · HTML/PDF）** | 完整定制分析报告交付 | 杂志编辑风离线单文件 HTML（适配手机与电脑，浏览器 `Ctrl+P` 一键导出高清 PDF） |

---

## 目录结构

```text
portrait-model-analyzer/
├── SKILL.md                             # 主工作流、触发条件、输入质检与表达红线
├── references/
│   ├── face-angle-matrix.md             # 七大脸型 × 三庭五眼 × 五官维度机位修正速查表
│   ├── lighting-lens-posing.md          # 焦段换算、光线矩阵、显瘦三板斧、话术库与废片抢救 SOP
│   └── delivery-templates.md            # 模式 A / B / C 三套标准化输出结构
├── resources/
│   └── report-template.html             # 客户交付级独立 HTML / 可打印 PDF 杂志风模板
├── LICENSE                              # MIT License
└── README.md
```

---

## 安装方式

### 方式 1：使用 Skills CLI 一键安装（推荐）

```bash
npx skills add chijijma/portrait-model-analyzer
```

### 方式 2：手动复制到 Skill 目录

将本仓库克隆或下载后，放到对应工具的 Skills 目录即可自动生效：

- **Antigravity（全局）**：`~/.gemini/config/skills/portrait-model-analyzer/`
- **Antigravity（项目级）**：`<project>/.agents/skills/portrait-model-analyzer/`
- **Claude Code**：`<project>/.claude/skills/portrait-model-analyzer/` 或 `~/.claude/skills/portrait-model-analyzer/`

---

## 使用示例

安装后，直接上传单张或多张人像照片（或指定照片文件夹路径），对 AI 说：

- **约拍自用（模式 A）**：
  > 用 `portrait-model-analyzer` 分析这个文件夹里的模特照片，我带 24-105 镜头去咖啡店拍窗光，出摄影师实战版和 Shot List。
- **快速自拍诊断（模式 B）**：
  > 用模式 B 分析这 3 张照片，告诉我最显脸小的拍照角度、手机焦段和避雷点。
- **深度定制报告（模式 C）**：
  > 用模式 C 对这组照片做完整上镜建模，并生成一份可以直接打印成 PDF 的 HTML 报告。

---

## 致谢与参考

本 Skill 的设计灵感与部分公开拍摄公式参考了以下优秀开源项目（遵循开源协议并结合真实人像摄影实践进行了深度重构）：

- [komi89396-prog/face-shape-photo-coach](https://github.com/komi89396-prog/face-shape-photo-coach)（MIT）
- [1sh1ro/ai4-photographer](https://github.com/1sh1ro/ai4-photographer)

## License

[MIT](./LICENSE)
