<div align="center">

# MedAI Evidence Brief · 医学 AI 研究日报

**自动化、可溯源、零依赖的学术研究证据简报模板（支持轻量 `.txt` 往期归档与日期下拉切换）**

[![Live Demo](https://img.shields.io/badge/Live%20Brief-GitHub%20Pages-0d6b5e?style=flat-square)](https://cjf128.github.io/MedAI/)
[![Template](https://img.shields.io/badge/Template-clinical--dossier--v4-b53a28?style=flat-square)](./template.html)
[![Config](https://img.shields.io/badge/One--File%20Config-AGENTS.md-1d5599?style=flat-square)](./AGENTS.md)
[![Static](https://img.shields.io/badge/Zero%20CDN-Pure%20HTML%2FTXT-465450?style=flat-square)](./index.html)

[**在线阅读最新一期**](https://cjf128.github.io/MedAI/) · [**研究画像与规则 (`AGENTS.md`)**](./AGENTS.md)

</div>

---

## 快捷复刻（先在 Agent 打开一个存放此项目的文件夹）：

```text
请帮我基于开源项目 `https://github.com/cjf128/MedAI` 在当前文件夹中复刻一套属于我自己的自动化研究简报项目。请严格按以下三个阶段推进，**在向我问清全部需求并得到我明确确认之前，不要提前修改配置文件或推送代码**：

**第一阶段：引导式需求访谈（请分点、由浅入深向我确认以下全部信息）**
1. **项目定位与学科范围**：我计划追踪什么领域（是医学影像/临床医学，还是大语言模型、具身智能、生信、材料、金融等其他学科）？目标读者是谁（硕博研究生、临床医生或工程师）？希望使用的项目名称、页面抬头和免责声明是什么？
2. **细化研究画像（若为医学方向请逐层问清；若为跨学科请对应等价维度）**：
   - **关注疾病 / 研究对象**：例如具体病种（鼻咽癌、胶质瘤、肺癌等）、泛癌种或特定生物/工程对象；
   - **影像类型 / 数据模态**：例如 PET/CT、MRI、CT、SPECT、病理 WSI、超声或多模态；哪些是核心模态，哪些允许作为「可迁移基线/方法」纳入？
   - **核心研究任务**：例如分割、检测、分类/分期、配准、预后评估、基础模型、Agent、世界模型等，以及各方向的展示优先级；
   - **关键词与排除边界**：每个方向的检索关键词、同义词、特定示踪剂/技术词，以及明确要排除的内容（如纯综述、纯临床无 AI、纯传统浅层组学、无机构/无实验预印本等）。
3. **文献数据源与质量标准**：必查哪些数据库、重点期刊、顶会与预印本（如 PubMed、TMI/MIA/JBHI/Nature 子刊/Radiology、MICCAI/CVPR/ICCV、ArXiv，或对应学科的顶会顶刊）？是否强制核验作者机构与官方开源代码仓库？是否需要每期附带科研实践 Tips 及偏好的权威来源？
4. **时间窗口与更新节奏**：希望什么时候自动更新简报（如每周六上午、每周一三五、每日或手动触发）？文献检索时间窗（如近 90 天）、优先窗口（如近 30 天）、每期目标论文数（如 5–12 篇）与跨日软去重窗口（如近 14 天）有什么要求？
5. **GitHub 同步与线上发布**：是否需要自动 `git commit` 并同步推送到我自己的 GitHub 仓库并开启 GitHub Pages？如果需要，请向我索要我的 GitHub 仓库地址、目标分支（如 `main`）和提交前缀，以便同步替换页面顶栏的「做同款」按钮链接。

**第二阶段：展示详细配置方案并等待确认**
在收集完我的回答后，请先整理一份**完整的复刻与配置方案**给我确认，明确列出：
- 克隆 `https://github.com/cjf128/MedAI` 到当前目录的方式，以及如何清除模板仓库原有 `.git` 远程绑定与历史 `daily/*.txt` 示例归档（避免误推送到原仓库或混入旧方向数据）；
- 将在 `AGENTS.md` 第 1 节写入的完整站点配置、研究方向表、关键词/同义词、排除项、数据源、Tips 规则与质量约束；
- `template.html` / `index.html` 中需要同步替换的站点品牌、免责声明与「做同款」仓库链接；
- 后续定时更新的触发方式与 GitHub Pages 启用步骤。

**第三阶段：确认后一键搭建**
待我回复确认后，请直接在当前目录完成克隆、清理模板历史数据、重写 `AGENTS.md` 第 1 节、初始化 `daily/index.txt`、绑定我自己的 GitHub 远端（如我选择了同步），并询问是否立即试跑生成第一期简报。
```

---

### 项目简介

**MedAI Evidence Brief（医学 AI 研究日报）** 是一套面向医学影像方向硕博研究生与科研入门者的自动化研究证据简报。当前默认研究画像聚焦 **PET/CT 肿瘤分割与诊断、核医学深度学习分割与分类、医学影像基础模型、医学影像 Agent 与医学世界模型**，并每期附带 1 条源自国际标准/官方文档/原始研究的科研实践 **Tips**。

### 目录结构

```text
MedAI/
├── AGENTS.md           # 项目规则 + 第 1 节可替换配置区（做同款只需改本文件）
├── README.md           # 项目说明与 AI 引导式复刻提示词
├── template.html       # 只读视觉与 DOM 基准（clinical-dossier-v4）
├── index.html          # 最新一期公开首页（GitHub Pages 入口，内置日期下拉切换）
└── daily/              # 轻量纯文本历史归档（零 HTML/CSS/JS）
    ├── index.txt       # 归档日期索引（每行一个 YYYY-MM-DD，最新在前）
    └── YYYY-MM-DD.txt  # 对应日期的结构化纯文本归档
```

### 本地查看

- 直接打开最新一期：双击 `index.html` 或在浏览器访问 [GitHub Pages 在线版本](https://cjf128.github.io/MedAI/)。
- 本地完整体验「日期下拉切换往期 `.txt`」功能（避免浏览器 `file://` 跨域拦截），可在项目目录启动任意静态服务：

```powershell
npx serve .
# 或 python -m http.server 8000
```

### 医学免责声明

> 本页面仅用于医学人工智能研究与科研学习的信息整理，不构成诊断、治疗或用药建议。预印本、会议结果、代码基线和科研 Tips 不等同于临床有效性或专业操作规范；涉及具体健康问题，请咨询具备资质的医疗专业人员。
