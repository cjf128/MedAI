<div align="center">

# MedAI Evidence Brief · 医学 AI 研究日报

**自动化、可溯源、零依赖的学术研究证据简报模板（支持轻量 `.txt` 往期归档与日期下拉切换）**  
*An automated, evidence-aware, zero-dependency research brief with lightweight `.txt` archives and instant issue switching.*

[![Live Demo](https://img.shields.io/badge/Live%20Brief-GitHub%20Pages-0d6b5e?style=flat-square)](https://cjf128.github.io/MedAI/)
[![Template](https://img.shields.io/badge/Template-clinical--dossier--v4-b53a28?style=flat-square)](./template.html)
[![Config](https://img.shields.io/badge/One--File%20Config-AGENTS.md-1d5599?style=flat-square)](./AGENTS.md)
[![Static](https://img.shields.io/badge/Zero%20CDN-Pure%20HTML%2FTXT-465450?style=flat-square)](./index.html)

[**在线阅读最新一期 / Live Demo**](https://cjf128.github.io/MedAI/) · [**中文说明**](#中文版) · [**English**](#english-version) · [**研究画像与规则 (`AGENTS.md`)**](./AGENTS.md)

</div>

---

<a id="中文版"></a>

## 快捷复刻（先在 Agent 打开一个存放此项目的文件夹）：

> 请帮我基于开源项目 `https://github.com/cjf128/MedAI` 在当前文件夹中复刻一套属于我自己的自动化研究简报项目。请严格按以下三个阶段推进，**在向我问清全部需求并得到我明确确认之前，不要提前修改配置文件或推送代码**：
>
> **第一阶段：引导式需求访谈（请分点、由浅入深向我确认以下全部信息）**
> 1. **项目定位与学科范围**：我计划追踪什么领域（是医学影像/临床医学，还是大语言模型、具身智能、生信、材料、金融等其他学科）？目标读者是谁（硕博研究生、临床医生或工程师）？希望使用的项目名称、页面抬头和免责声明是什么？
> 2. **细化研究画像（若为医学方向请逐层问清；若为跨学科请对应等价维度）**：
>    - **关注疾病 / 研究对象**：例如具体病种（鼻咽癌、胶质瘤、肺癌等）、泛癌种或特定生物/工程对象；
>    - **影像类型 / 数据模态**：例如 PET/CT、MRI、CT、SPECT、病理 WSI、超声或多模态；哪些是核心模态，哪些允许作为「可迁移基线/方法」纳入？
>    - **核心研究任务**：例如分割、检测、分类/分期、配准、预后评估、基础模型、Agent、世界模型等，以及各方向的展示优先级；
>    - **关键词与排除边界**：每个方向的检索关键词、同义词、特定示踪剂/技术词，以及明确要排除的内容（如纯综述、纯临床无 AI、纯传统浅层组学、无机构/无实验预印本等）。
> 3. **文献数据源与质量标准**：必查哪些数据库、重点期刊、顶会与预印本（如 PubMed、TMI/MIA/JBHI/Nature 子刊/Radiology、MICCAI/CVPR/ICCV、ArXiv，或对应学科的顶会顶刊）？是否强制核验作者机构与官方开源代码仓库？是否需要每期附带科研实践 Tips 及偏好的权威来源？
> 4. **时间窗口与更新节奏**：希望什么时候自动更新简报（如每周六上午、每周一三五、每日或手动触发）？文献检索时间窗（如近 90 天）、优先窗口（如近 30 天）、每期目标论文数（如 5–12 篇）与跨日软去重窗口（如近 14 天）有什么要求？
> 5. **GitHub 同步与线上发布**：是否需要自动 `git commit` 并同步推送到我自己的 GitHub 仓库并开启 GitHub Pages？如果需要，请向我索要我的 GitHub 仓库地址、目标分支（如 `main`）和提交前缀，以便同步替换页面顶栏的「做同款」按钮链接。
>
> **第二阶段：展示详细配置方案并等待确认**
> 在收集完我的回答后，请先整理一份**完整的复刻与配置方案**给我确认，明确列出：
> - 克隆 `https://github.com/cjf128/MedAI` 到当前目录的方式，以及如何清除模板仓库原有 `.git` 远程绑定与历史 `daily/*.txt` 示例归档（避免误推送到原仓库或混入旧方向数据）；
> - 将在 `AGENTS.md` 第 1 节写入的完整站点配置、研究方向表、关键词/同义词、排除项、数据源、Tips 规则与质量约束；
> - `template.html` / `index.html` 中需要同步替换的站点品牌、免责声明与「做同款」仓库链接；
> - 后续定时更新的触发方式与 GitHub Pages 启用步骤。
>
> **第三阶段：确认后一键搭建**
> 待我回复确认后，请直接在当前目录完成克隆、清理模板历史数据、重写 `AGENTS.md` 第 1 节、初始化 `daily/index.txt`、绑定我自己的 GitHub 远端（如我选择了同步），并询问是否立即试跑生成第一期简报。

---

### 项目简介

**MedAI Evidence Brief（医学 AI 研究日报）** 是一套面向医学影像方向硕博研究生与科研入门者的自动化研究证据简报。当前默认研究画像聚焦 **PET/CT 肿瘤分割与诊断、核医学深度学习分割与分类、医学影像基础模型、医学影像 Agent 与医学世界模型**，并每期附带 1 条源自国际标准/官方文档/原始研究的科研实践 **Tips**。

### 核心特性

- **学术期刊档案视觉（`clinical-dossier-v4`）**：采用温暖象牙纸质感的期刊浅色主调（深手术青 + 编目朱红 + 实践钴蓝），内置**浅色 / 暗黑模式一键切换**（记住用户偏好），支持单篇分段自动宽幅呈现与 Tips 三栏实践卡片。
- **轻量 `.txt` 往期归档 + 下拉切换**：最新一期完整内联于 `index.html`，全部往期去除 HTML/CSS/JS 后以结构化纯文本保存在 `daily/YYYY-MM-DD.txt`（体积压缩近半）；页面内置 **日期切换 Combobox**，支持按需实时加载任意往期数据及 `?date=YYYY-MM-DD` 链接直达。
- **单文件配置解耦（做同款零门槛）**：站点信息、GitHub 仓库链接、研究方向、关键词、排除项、数据源与质量约束全部集中在 [`AGENTS.md`](./AGENTS.md) 第 1 节，复刻时无需修改 `template.html` 或通用流程。
- **零外部依赖纯静态**：无 CDN、无外部字体、无前端构建链，直接托管于 GitHub Pages 即可访问。
- **严格证据与可溯源约束**：强制 90 天首次在线时间窗、至少一个可核验研究机构、区分同行评审与预印本证据层级，仅在核实作者官方仓库身份后展示代码链接。

### 目录结构

```text
MedAI/
├── AGENTS.md           # 项目规则 + 第 1 节可替换配置区（做同款只需改本文件）
├── README.md           # 中英双语项目说明与 AI 引导式复刻提示词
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

---

<a id="english-version"></a>

## English Version

### Quick Clone (Open an Empty Target Folder in Your AI Agent First):

> Please help me clone and customize my own automated research brief in the current folder based on the open-source template `https://github.com/cjf128/MedAI`. Follow these three phases strictly, and **do not modify files or push anything until you have interviewed me on all requirements and received my explicit confirmation**:
>
> **Phase 1: Guided Requirements Interview (Ask me clearly and step by step)**
> 1. **Project Scope & Domain**: What field am I tracking (medical imaging / clinical AI, or another discipline such as LLMs, embodied AI, bioinformatics, materials science, or quantitative finance)? Who is the target audience (graduate students, clinicians, or engineers)? What site name, masthead brand, and disclaimer should be used?
> 2. **Detailed Research Profile (for medical projects ask layer by layer; for other fields map to equivalent dimensions)**:
>    - **Target Diseases / Subjects**: e.g., nasopharyngeal carcinoma, glioma, lung cancer, pan-cancer, or domain-specific targets;
>    - **Imaging Modalities / Data Types**: e.g., PET/CT, MRI, CT, SPECT, pathology WSI, ultrasound, or multimodal inputs — specify primary modalities vs. transferable auxiliary modalities;
>    - **Core Tasks**: e.g., segmentation, detection, classification/staging, registration, prognosis, foundation models, agents, world models, and their display order;
>    - **Keywords & Exclusions**: search keywords, synonyms, radiotracers/technical terms, and explicit exclusions (e.g., review articles, non-AI clinical papers, pure shallow radiomics, preprints without verifiable institutions or experiments).
> 3. **Literature Sources & Evidence Standards**: Which databases, top journals, conferences, and preprint servers should be checked (e.g., PubMed, IEEE TMI, MIA, JBHI, Nature family, Radiology, MICCAI/CVPR/ICCV, ArXiv — or equivalent venues in my field)? Should verifiable institutional affiliation and official author code verification be mandatory? What topics and authoritative sources should be used for daily/weekly practice Tips?
> 4. **Time Window & Update Schedule**: When should the brief update (e.g., weekly on Saturday morning, 3x/week, daily, or on-demand)? What are my requirements for the retrieval window (e.g., past 90 days), priority window (e.g., past 30 days), target paper count per issue (e.g., 5–12), and cross-issue soft deduplication window (e.g., 14 days)?
> 5. **GitHub Sync & Publishing**: Do I want automatic `git commit` and `git push` to my own GitHub repository with GitHub Pages enabled? If yes, ask for my target GitHub repository URL, branch name (e.g., `main`), and commit prefix so you can also update the top-bar "Clone / 做同款" button link.
>
> **Phase 2: Present a Detailed Setup Plan for Confirmation**
> Once all details are clarified, present a clear, itemized setup plan for my approval, specifying:
> - How you will clone `https://github.com/cjf128/MedAI` into the current directory, detach/reset the `.git` remote so it never pushes to the upstream repo, and clean out the template's existing `daily/*.txt` archive files;
> - The exact settings you will write into Section 1 of `AGENTS.md` (site metadata, research directions, keyword groups, exclusions, sources, Tips rules, and quality constraints);
> - Any branding/link updates to be synced in `template.html` / `index.html`;
> - How to enable GitHub Pages and schedule recurring runs.
>
> **Phase 3: Build Immediately Upon Confirmation**
> Once I confirm the plan, execute the local clone, clean up template archives, update `AGENTS.md` Section 1, initialize a fresh `daily/index.txt`, configure my Git remote (if requested), and ask whether to run a first test generation immediately.

---

### Overview

**MedAI Evidence Brief** is an automated, evidence-aware research briefing project built for medical imaging graduate students and researchers. Its default research profile tracks **PET/CT oncology (including nasopharyngeal carcinoma), nuclear medicine deep learning segmentation & classification, medical imaging foundation models, medical imaging agents, and medical world models**, paired with a verifiable research practice **Tip** in every issue.

### Key Features

- **Editorial Medical Journal UI (`clinical-dossier-v4`)**: Warm archival-paper light mode paired with a 1-click **Light / Dark theme toggle**, adaptive wide-card layout for single-paper tracks, a 3-column Tips practice card, and a top-bar **GitHub Clone ("做同款")** button.
- **Lightweight `.txt` Archives & Date Combobox**: The latest issue renders inline in `index.html`; past issues are stripped of all HTML/CSS/JS and stored as clean structured plain text in `daily/YYYY-MM-DD.txt` (~48% smaller). Select any past date from the built-in **Archive Combobox** (or open `?date=YYYY-MM-DD`) to render historical issues on the fly.
- **One-File Customization (`AGENTS.md`)**: All domain-specific settings (branding, repo URL, research directions, keywords, sources, Tips rules, and quality gates) live in **Section 1 of [`AGENTS.md`](./AGENTS.md)**—no need to touch `template.html` or the core workflow.
- **Pure Static & Zero Dependencies**: No CDN, no external fonts, no build toolchain—deploys directly on GitHub Pages.
- **Strict Provenance & Evidence Tiers**: Enforces a 90-day first-online window, mandatory verifiable institutional affiliations, clear separation of peer-reviewed papers vs. preprints, and verified official author repositories only.

### Repository Structure

```text
MedAI/
├── AGENTS.md           # Rules + Section 1 customizable profile (edit this to customize)
├── README.md           # Bilingual guide & copy-paste AI onboarding prompt
├── template.html       # Read-only visual & DOM baseline (clinical-dossier-v4)
├── index.html          # Latest issue & GitHub Pages entry point (with archive switcher)
└── daily/              # Lightweight plain-text historical archives (no HTML/CSS/JS)
    ├── index.txt       # Descending list of archived dates (YYYY-MM-DD)
    └── YYYY-MM-DD.txt  # Structured plain-text archive for each past issue
```

### Local Preview

- Open `index.html` directly to view the latest issue, or visit the [Live GitHub Pages Site](https://cjf128.github.io/MedAI/).
- To test switching historical `daily/*.txt` issues locally (bypassing browser `file://` CORS restrictions), serve the folder over HTTP:

```powershell
npx serve .
# or: python -m http.server 8000
```

### Medical Disclaimer

> This project is solely for medical AI research tracking and academic learning. It does not constitute clinical diagnosis, treatment, or medical advice. Preprints, benchmark results, code baselines, and practice tips do not imply clinical validity.
