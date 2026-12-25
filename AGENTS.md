# AGENTS.md — 自动化研究日报项目规则与研究画像

> **3 分钟做同款指南**：
> 1. Fork 本仓库并开启 GitHub Pages（`main` 分支根目录）。
> 2. **只修改下方「第 1 节：可替换配置区」**：
>    - 若仍做**医学影像/核医学**其他细分方向，只需替换 `1.1`（仓库与名称）与 `1.3–1.4`（研究方向与关键词）；
>    - 若切换至**其他学科**（如大语言模型、具身智能、生物信息、金融量化等），除方向与关键词外，再同步替换 `1.1`（站点文案与免责声明）、`1.6`（对应学科的期刊/会议数据源）、`1.7`（Tips 权威来源）和 `1.8`（领域质量约束）。
> 3. **无需修改** `template.html` 或第 2–7 节通用规则；将「第 7 节通用执行提示词」配置到任意支持定时任务的 AI Agent 即可自动运行并推送。

---

## 1. 可替换配置区（做同款只需改本节）

### 1.1 站点、仓库与 Git 配置

| 配置项 | 当前值 |
|---|---|
| 项目中文名 | 医学 AI 研究日报 |
| 品牌简称（页面抬头） | MedAI Evidence Brief |
| 页面标题前缀 | MedAI Brief |
| 页面副标题 / 地区标签 | Clinical intelligence / Beijing |
| GitHub 仓库主页（「做同款」按钮链接） | https://github.com/cjf128/MedAI |
| Git 提交前缀 | `medical:` |
| 日报提交信息格式 | `medical: 更新医学 AI 研究日报 YYYY-MM-DD` |
| 远端推送目标 | `origin` / `main` |
| 页面免责声明 | 本页面仅用于医学人工智能研究与科研学习的信息整理，不构成诊断、治疗或用药建议。预印本、会议结果、代码基线和科研 Tips 不等同于临床有效性或专业操作规范；涉及具体健康问题，请咨询具备资质的医疗专业人员。 |

### 1.2 研究画像全局配置

| 配置项 | 当前值 |
|---|---|
| 服务对象 | 医学影像方向硕博研究生与科研入门读者 |
| 研究目标 | 追踪课题；寻找可复现基线、数据集、官方代码与临床问题 |
| 核心模态 | PET/CT；必要时纳入可明确迁移到 PET/CT 的 CT、PET 或多模态医学影像方法 |
| 收录边界 | 必须同时具备医学影像/临床问题与 AI/计算方法双重属性，并说明对本画像的直接价值或迁移价值 |
| 时间窗 | 执行日前 90 天（注：方向 1「医学影像 Mamba 研究」首次全网建库已完全放开时间窗；后续日常增量追踪聚焦尚未归档的新进展） |
| 优先窗口 | 近 30 天（方向 1 全网首次建库除外） |
| 每期论文数 | 目标 5–12 篇，宁缺毋滥（新方向首次全网建库专刊可按实际核验总量放宽） |
| Tips 数量 | 目标 1 条 |
| 跨日去重 | 软去重，见第 3.3 节 |

### 1.3 启用的研究方向与顺序

| 顺序 | 方向 ID | 名称 | 启用 | 关注任务 |
|---|---|---|---|---|
| 1 | `mamba-medical-imaging` | 医学影像 Mamba 研究（核医学优先） | 是 | 分割、分类诊断、预后、低剂量去噪与重建、示踪剂分离、多模态融合（PET/CT/SPECT 优先，全时间窗收录） |
| 2 | `nuclear-medicine-segmentation` | 核医学深度学习分割 | 是 | PET、SPECT 及其混合影像中的器官、病灶、转移灶与靶区分割 |
| 3 | `nuclear-medicine-classification` | 核医学深度学习分类 | 是 | 诊断、分型、分期、疗效反应及其他离散标签预测 |
| 4 | `medical-imaging-foundation-model` | 医学影像基础模型 | 是（PET/CT 优先） | PET/CT 优先；覆盖全部医学影像的预训练、通用表征、多任务与迁移研究 |
| 5 | `medical-imaging-agent` | 医学影像 Agent | 是 | 预处理、分割、诊断、报告、质控、工具调用与科研工作流 |
| 6 | `medical-world-model` | 医学世界模型 | 是 | 医学影像或临床状态建模、时空预测、状态转移、数字患者与模拟环境 |
| 7 | `reserved-direction` | 后续研究方向占位 | 否 | 用户确认后再填写；默认不得检索或展示 |

### 1.4 方向概念组与检索同义词

检索时先按概念组构造自然语言查询，再转换为各来源各自支持的语法；禁止把某一来源的查询语法机械复制到所有来源。

#### A. 医学影像 Mamba 研究（核医学优先）
- 核心架构：`Mamba`、`VMamba`、`Vision Mamba`、`State Space Model`、`SSM`、`VSS`、`SS2D`、`U-Mamba`、`SegMamba`、`Swin-UMamba`、`VM-UNet`、`nnMamba`、`MedMamba`。
- 优先模态：`PET/CT`、`PET-CT`、`PET/MRI`、`SPECT`、`SPECT/CT`、`total-body PET`、`low-dose PET`、`18F-FDG`、`68Ga-PSMA`、`18F-PSMA`、`FAPI`、`DOTATATE`、`autoPET`、`HECKTOR`、`PCLT20K`；必要时纳入可明确迁移到 PET/CT 的 3D CT/MRI 医学影像 Mamba 代表性基线。
- 研究任务（不限于分割）：`segmentation`、`delineation`、`classification`、`diagnosis`、`prognosis`、`progression prediction`、`denoising`、`reconstruction`、`attenuation correction`、`synthesis`、`dual-tracer separation`、`multimodal image fusion`。
- 收录边界：仅限医学影像领域（排除兽医宠物误命中、毒蛇病例、纯文本/非影像时序、工业与自然图像）；核医学（PET/SPECT）相关研究绝对优先，首次全网建库完全放开时间窗并保留可核验的顶刊顶会与高质量预印本。

#### B. 核医学深度学习分割
- 模态：`nuclear medicine`、`PET`、`SPECT`、`PET/CT`、`SPECT/CT`、`PET/MRI`、`whole-body PET`、`total-body PET`。
- 任务：`segmentation`、`semantic segmentation`、`instance segmentation`、`lesion segmentation`、`tumor segmentation`、`organ segmentation`、`delineation`、`contouring`。
- 对象：器官、原发灶、淋巴结、转移灶、全身病灶、功能区、放疗靶区及核医学影像中的其他可核验结构。
- 方法：`deep learning`、`CNN`、`U-Net`、`transformer`、`vision transformer`、`promptable segmentation`、`foundation model`、`multimodal fusion`。
- 收录边界：必须以核医学影像作为模型输入、监督信号或核心评估对象，并包含明确的深度学习分割实验；只有检测框、分类结果或纯 CT/MRI 分割的论文不归入本方向。

#### C. 核医学深度学习分类
- 模态：`nuclear medicine`、`PET`、`SPECT`、`PET/CT`、`SPECT/CT`、`PET/MRI`、`molecular imaging`。
- 任务：`classification`、`diagnosis`、`differential diagnosis`、`subtyping`、`staging`、`response classification`、`risk stratification`、`image quality classification`、`artifact classification`。
- 方法：`deep learning`、`neural network`、`CNN`、`transformer`、`vision-language model`、`multimodal learning`、`fusion network`。
- 收录边界：深度学习必须是核心预测方法，并以核医学影像作为主要输入或关键模态；纯传统放射组学加浅层机器学习、纯连续值回归或无核医学影像的分类不归入本方向。

#### D. 医学影像基础模型（PET/CT 优先）
- 核心：`foundation model`、`large-scale pretraining`、`self-supervised learning`、`representation learning`、`generalist model`、`universal model`。
- 模态：优先 `PET/CT`、`PET`、`SPECT` 与核医学多模态；同时覆盖 CT、MRI、超声、X 线、病理、眼底、内镜及其他医学影像。
- 能力：`multimodal`、`cross-modal`、`vision-language`、`transfer learning`、`domain adaptation`、`generalization`、`few-shot`、`zero-shot`、`promptable segmentation`、`multi-task learning`。
- 优先级：PET/CT 直接研究 > 核医学影像研究 > 能明确迁移到 PET/CT 的三维或多模态医学影像研究 > 其他具有重要通用价值的医学影像基础模型。
- 收录边界：必须体现大规模预训练、跨数据集/跨任务泛化、通用表征或可验证迁移能力；普通单任务网络、仅使用预训练编码器或纯通用视觉基础模型不收录。

#### E. 医学影像 Agent
- 核心：`agent`、`agentic workflow`、`multi-agent`、`tool-using agent`、`AI scientist`。
- 影像任务：`medical imaging`、`radiology`、`nuclear medicine`、`image preprocessing`、`segmentation`、`diagnosis`、`report generation`、`quality control`、`research automation`。
- 收录边界：必须具有影像数据、影像工具或影像科研工作流；纯 LLM 医疗问答、聊天机器人或通用 Agent 不收录。

#### F. 医学世界模型
- 核心术语：`world model`、`medical world model`、`clinical world model`、`patient world model`、`latent dynamics model`、`state transition model`、`environment model`、`predictive simulator`。
- 医学场景：`medical imaging`、`radiology`、`nuclear medicine`、`longitudinal imaging`、`disease progression`、`treatment response`、`clinical trajectory`、`digital patient`、`digital twin`。
- 收录边界：必须明确采用世界模型框架或实质学习医学状态、环境及其动态转移，并具备医学数据上的实验、明确基线与可核验评价；普通生成模型或无实验概念预印本不收录。

#### G. 示踪剂概念组（跨方向扩展，不单独分段）
- 通用词：`radiotracer`、`tracer`、`molecular imaging`。
- 常见示例：`18F-FDG/FDG`、`68Ga-PSMA`、`18F-PSMA`、`DOTATATE`、`DOTATOC`、`FAPI`、`FLT`、`NaF`、`amyloid`、`tau`（不因示踪剂不在列表而排除）。

### 1.5 明确排除项
- 纯 LLM 医疗问答、通用聊天机器人和无影像工具链的 Agent。
- 药物发现、药物设计、纯生物信息学、纯组学研究。
- 医学机器人、手术机器人或控制研究（除非启用对应方向）。
- 纯医学无 AI，或纯 AI 无医学影像/临床任务。
- 仅提出概念、无可靠实验、无数据与基线、机构不可核验的低质量预印本。
- 只有夸张新闻稿、社交媒体转述或无法访问原始来源的内容。
- 与当前研究画像无直接关系、也不能说明具体迁移价值的通用医学影像论文。
- 中科院 4 区期刊、无正式 SCI/中科院分区的期刊，以及仅靠水刊拼凑的低质量研究（中科院 1 区、2 区、3 区期刊含 `EJNMMI Research` 等相关核医学与医学影像刊物，以及顶会和高水平预印本均可正常收录）。

### 1.6 数据源配置

#### 必查发现源
1. **PubMed**：发现近期同行评审/Online First 论文，结合期刊分区筛选（**中科院 1–3 区均可收录**，涵盖 `JNM`、`EJNMMI`、`EJNMMI Research`、`Physica Medica`、`Academic Radiology`、`European Radiology`、`IJROBP` 等核医学与医学影像相关期刊，默认排除 4 区），并交叉核对 PMID、期刊、日期与摘要。
2. **重点期刊**（逐本检索，允许 0 篇入选但不得跳过检索）：

| 简称 | 期刊 | 最终核验页 |
|---|---|---|
| TMI | IEEE Transactions on Medical Imaging | IEEE Xplore / DOI |
| MIA | Medical Image Analysis | ScienceDirect / DOI |
| JBHI | IEEE Journal of Biomedical and Health Informatics | IEEE Xplore / DOI |
| NC | Nature Communications | Nature / DOI |
| npj Digital Medicine | npj Digital Medicine | Nature / DOI |
| Nature Biomedical Engineering | Nature Biomedical Engineering | Nature / DOI |
| Radiology | Radiology | RSNA / DOI |

3. **会议**：**MICCAI** 官方论文集/DOI；**ICML、NeurIPS、ICLR、CVPR、ICCV、ECCV、AAAI、IJCAI** 等 CCF 计算机视觉与人工智能相关顶会主会或医学影像 workshop 官方页面/论文集；核医学与医学影像工程领域可补充 **ISBI、EMBC、NSS/MIC、ICHI** 等 IEEE 正式会议论文集（非首次全网建库时仍须通过时间窗筛选）。
4. **ArXiv**：高质量预印本补充；常规日常追踪加入 90 天 `submittedDate` 限制，首次全网建库方向（如方向 1）放开时间窗限制，优先按相关度与引用/代码质量筛选。

#### 核验与代码原则
- 最终必须回到出版社、DOI、官方会议页或 ArXiv 原文核验标题、作者、机构、摘要、首次在线日期与版本。
- 先读元数据、摘要和 HTML；仅在 finalists 缺少机构、方法、数据、局限或版本信息时读取 PDF。
- 每个方向发现阶段原则上保留不超过 5 个候选，去重后总候选池控制在 25 篇以内，再精选 5–12 篇。
- GitHub 不作为独立日报条目；仅在论文入选后检索作者/机构官方仓库并填入卡片“代码/基线资源”字段，记录 URL、许可证、最近维护日期和复现入口；无法确认官方身份时写“未核验到官方代码”。

### 1.7 今日 Tips 规则
- **主题轮换**：PET/CT 与核医学基础；DICOM/NIfTI、空间方向、配准、重采样与强度/SUV 预处理；分割/检测/增强/损失函数与后处理；数据划分、防泄漏、指标选择、统计、消融与外部验证；数据集复现与实验工程；从本期论文延伸的可检验研究思路。
- **权威来源优先级**：国际标准/专业学会指南（DICOM/NEMA、SNMMI、EANM、AAPM、ACR/RSNA）> 官方技术文档（MONAI、ITK/SimpleITK、PyTorch）> 同行评审方法论文或本期入选原始研究。禁止个人博客或无来源经验帖作为唯一依据；来自单篇研究的启发须标明研究边界；无法核验来源时显示 0 条，禁止编造。

### 1.8 领域质量约束
- **可溯源**：事实、数字、机构、代码与结论均须来自可访问的一手来源，不得凭记忆补全。
- **机构必填**：无法从 affiliation 或一手页面确认至少一个大学、医院或研究机构的论文直接排除，不写“机构未公开”。
- **证据分层**：严格区分预印本、挑战赛结果、回顾性研究、前瞻性试验与概念验证，不夸大临床意义，不使用“治愈”“革命性突破”等绝对化词汇。
- **迁移边界**：从 CT/MRI 等模态迁移到目标核心模态的建议必须明确标为“可迁移基线/方法”，说明仍需在目标模态数据上验证。
- **利益冲突与隐私**：存在商业公司参与、厂商数据或商业产品时明确标注；不收录患者隐私。

---

## 2. 目录结构与项目边界

```text
MedAI/
├── AGENTS.md           # 项目规则 + 可替换配置区（做同款只需改第 1 节）
├── template.html       # 只读视觉与 DOM 基准（含日期切换 Combobox 与「做同款」按钮）
├── index.html          # 最新一期公开首页（可下拉切换阅读全部往期）
└── daily/              # 轻量纯文本历史归档（去除 HTML/CSS/JS，仅保留核心数据与链接）
    ├── index.txt       # 历史归档日期索引（每行一个 YYYY-MM-DD，最新在前）
    └── YYYY-MM-DD.txt  # 对应日期的结构化纯文本归档
```

- 只管理当前目录内的文件，不扫描或依赖项目外文档。
- 日常自动化只允许写入 `index.html`、`daily/index.txt` 和新旧日期不同时产生的一个 `daily/YYYY-MM-DD[-HHmmss].txt`；不得修改 `AGENTS.md`、`template.html` 或其他文件（规则与模板变更只能由交互式人工升级）。

---

## 3. 归档、筛选与内容规范

### 3.1 最新首页与 `.txt` 轻量归档规则
- `index.html` 始终完整内联渲染最新一期；`<title>`、Hero 日期和更新时间必须使用 `Asia/Shanghai` 当天日期。
- 生成前必须完整读取当前 `index.html`，从 `<title>` 与 Hero 中可靠提取旧首页日报日期；无法可靠提取时立即停止，不得覆盖首页。
- **旧页日期 ≠ 新日期**：先将旧 `index.html` 的关键内容提取为结构化纯文本归档 `daily/<旧页日期>.txt`（UTF-8、LF），并校验卡片数、标题与链接完整无遗漏，再将该日期插入 `daily/index.txt` 顶部（去重、按日期降序排列），最后更新 `index.html`。
- **重名处理**：若 `daily/<旧页日期>.txt` 已存在且内容完全一致，保留原文件并视为归档完成；若内容不同，禁止覆盖，写入 `daily/<旧页日期>-HHmmss.txt`（北京时间后缀）并登记至 `daily/index.txt`。
- **旧页日期 = 新日期**：视为同日修订，直接更新 `index.html`，不新增归档。
- 除 `daily/` 外不得创建其他归档目录；日期命名文件不得放在项目根目录。

### 3.2 `daily/YYYY-MM-DD.txt` 文本格式规范

每期 `.txt` 文件采用零 HTML 的结构化纯文本格式（UTF-8、LF），供人直接阅读并由 `index.html` 内的下拉选择器按需解析渲染：

```text
DATE: YYYY-MM-DD
DATE_CN: YYYY年M月D日
WEEKDAY: 星期X
UPDATED: YYYY年M月D日 HH:mm
RESEARCH_COUNT: N
TIPS_COUNT: M
TOTAL_COUNT: N+M
DECK: 本期导语
EVIDENCE_NOTE: 证据说明（可选）
SOURCES: 来源名1（X 篇）|URL1 ; 来源名2（Tips）|URL2

=== GROUP ===
ID: direction-<方向ID>
INDEX: R.01 / RESEARCH PROFILE
TITLE: 分段名称

--- PAPER ---
NUM: 01
TITLE: 论文标题（建议不超过 30 个汉字）
URL: https://...
SUMMARY: 完整中文研究解读（不截断、不粘贴英文原文）
POINT: 研究痛点 | ...
POINT: 方法与数据 | ...
POINT: 局限与迁移 | ...
RESOURCE: 官方仓库与复现入口；无则写未核验到官方代码。
TOPIC: 研究分段标签（迁移方法须标“可迁移基线/方法”）
SOURCE: 文章来源（期刊写“简称 · IF X.X · 中科院X区”，会议写“会议名”，预印本写“ArXiv”）
CENTER: 大学/研究机构/医学中心
EVIDENCE: 发表状态 · 研究设计
TIME: 实际发布日期（近期写今天/昨天/N 天前，较早写 YYYY年M月D日，禁止 ISO）
DATETIME: YYYY-MM-DD

=== TIPS ===
NUM: 12
TITLE: 科研知识或实践标题
URL: https://...
SUMMARY: 知识点及为什么重要
POINT: 操作要点 | ...
POINT: 适用条件 | ...
POINT: 常见误区 | ...
TOPIC: Tips · 类型标签
SOURCE: 权威/一手来源名
EVIDENCE: 标准/指南/官方文档/原始研究
TIME: 来源发布日期或版本日期
DATETIME: YYYY-MM-DD
```

### 3.3 筛选门槛、排序与去重
- **硬门槛**：命中一个启用方向（或有明确迁移价值）+ 领域与 AI 双重相关 + 首次在线/预印本日期在 90 天窗口内 + 至少一个可核验机构 + 原始链接可访问。
- **排序原则**：方向匹配度 → 临床/科研痛点价值 → 数据和基线完整性 → 可复现性/官方代码 → 方法与证据质量 → 发布时间（近 30 天优先，但不以“更新”替代“更相关”）。
- **同一期硬去重**：按 DOI、PMID、ArXiv ID、规范化标题联合去重；版本优先级为 `期刊正式版/Online First > 会议正式版 > ArXiv 预印本`，每篇只入一个主分段。
- **跨日软去重**：优先检查当前 `index.html` 与 `daily/` 最近 14 天 `.txt` 归档；连续两期不得原样复制同一摘要，仅在正式发表、开源代码/权重、重大更新或新视角解读时再次收录并注明原因。

---

## 4. HTML 视觉与 DOM 契约

- `template.html` 使用 `data-template="clinical-dossier-v4"`（象牙纸期刊浅色默认主题 + 暗黑模式一键切换）；日常自动化不得修改模板。
- 一级固定锚点为 `#research` 与 `#tips`；严格沿用模板中的单一内联 `<style>`、单一内联 `<script>`、响应式自适应网格、无障碍跳转链接、焦点样式与 `prefers-reduced-motion`，零 CDN、零外部字体、零外部图片。
- **卡片与独立代码超链接**：每张卡片使用 `<article class="card">` 容器，标题内含铺满整卡的主论文链接 `<a class="card-link">`；「代码 / 基线资源」栏中凡核验到官方仓库或项目页 URL，必须使用独立可点击的 `<a class="resource-link">`（置于 `z-index: 2`，无嵌套 `<a>` 标签）。
- **顶栏控件**：右侧包含**浅色/暗黑主题切换按钮（`#theme-toggle`）**与**「做同款」按钮**（内联 GitHub SVG 图标 + 文字「做同款」，链接到 `1.1` 配置的 GitHub 仓库主页，`target="_blank" rel="noopener noreferrer"`）。
- **日期切换 Combobox（`#issue-select`）**：位于右侧本期统计卡，默认选中当前最新一期；`<select>` 预填最新一期与 `daily/index.txt` 中的往期日期选项，同时在前端动态拉取 `daily/index.txt` 与对应 `daily/<date>.txt` 实时渲染历史期内容、统计与导航，切回最新一期即秒级恢复内嵌首页，支持 `?date=YYYY-MM-DD` 网址直达。
- **卡片底部独立来源与中心标签**：底部 `.card-meta` 中须将**文章来源**与**研究机构/中心**拆分为两个独立 tag：`<span class="source-chip">` 仅写文章来源（若为期刊，须按 `期刊简称 · IF X.X · 中科院X区` 格式标注；若为会议/预印本则标注会议名称/届次或 `ArXiv`），`<span class="center-chip">` 单独展示大学、医院或研究机构名称。
- 页脚只列出本期**实际收录**的数据源；`index.html` 不得残留 `{{...}}` 占位符；所有外链均带 `target="_blank" rel="noopener noreferrer"`。

---

## 5. 标准生成流程

1. **准备**：完整读取 `AGENTS.md`、`template.html`、`index.html` 与 `daily/index.txt`；获取北京时间、旧页日期和 Git 状态。
2. **归档预案**：按第 3.1 节判断是否需要归档并确定目标 `.txt` 路径；旧页日期无法可靠提取时立即停止。
3. **方向展开与发现**：按第 1 节启用方向与数据源逐项检索，每个来源允许 0 条入选。
4. **筛选与核验**：应用硬门槛、排除项与去重，回到一手页面核验机构、首次在线日期、摘要、数据、基线、局限与官方代码。
5. **Tips 与策展**：生成 1 条权威来源 Tips，按方向顺序编写完整中文解读，保持全局编号连续。
6. **归档**：若日期变化，先将旧 `index.html` 提取为 `daily/<旧页日期>.txt`，验证无损后更新 `daily/index.txt`。
7. **生成与自检**：按 `template.html` 契约更新 `index.html`（含最新一期内容与完整日期下拉选项），验证编码（UTF-8/LF）、DOM 契约、链接、编号、日期、机构、代码身份与写入范围。
8. **提交与推送**：仅在全部自检通过后执行第 6 节 Git 操作。

---

## 6. Git 策略

- **提交前缀**：内容更新按 `1.1` 配置（本项目为 `medical:`）；模板或结构升级用 `feat:`；内容/显示修正用 `fix:`；规则与配置维护用 `chore:`。
- **日常自动化提交**：只精确暂存本次更新的 `index.html`、`daily/index.txt` 与实际新增的单个 `daily/...txt`；禁止 `git add .`，禁止暂存无关改动；无变化时不创建空提交。
- **推送**：确认远端 `origin` 与分支 `main` 后执行 `git push origin main`；禁止强制推送或改写历史，不发布到其他外部平台；失败时保留本地 commit 并报告错误与 `git status --short`。

---

## 7. 通用执行提示词（可跨项目复用）

```text
在当前自动化工作目录执行一次“研究日报”完整流程。

1. 当前工作目录就是唯一项目边界。开始时完整读取本目录 `AGENTS.md`，并以其中第 1 节配置区与后续通用规则为准；不得读取父目录或带入其他项目关键词。
2. 修改前完整读取 `template.html`、`index.html` 与 `daily/index.txt`。日常运行不得修改 `AGENTS.md`、`template.html` 或其他项目文件；只允许写入 `index.html`、`daily/index.txt`，以及新旧日期不同时产生的一个 `daily/YYYY-MM-DD[-HHmmss].txt` 轻量纯文本归档。
3. 使用 Asia/Shanghai 当天日期。先可靠提取旧首页自身日期，将旧首页关键数据无损提取为 `daily/<旧页日期>.txt` 并更新 `daily/index.txt`；日期不变则按同日修订处理。无法提取日期、归档冲突或校验失败时立即停止，不得覆盖首页。
4. 只按照 `AGENTS.md` 第 1 节启用的研究方向与数据源检索（期刊要求中科院 3 区及以上，含 `EJNMMI Research` 等相关 3 区刊物；会议覆盖 `MICCAI` 及 `ICML`/`NeurIPS`/`ICLR`/`CVPR`/`ICCV`/`ECCV`/`AAAI`/`IJCAI` 等 CCF 计算机视觉/AI 顶会）；某来源、方向或分段无合格内容允许 0 条，不得凑数。先读摘要/HTML，仅在 finalists 缺少必填信息时读取 PDF。
5. 应用领域+AI 双重相关、时间窗、机构可核验、原始链接可访问等硬门槛，完成同一期硬去重与近 14 天跨日软去重；多版本并存只保留优先级最高且信息完整的一版。
6. 每篇入选论文提取研究痛点、方法与数据、局限与迁移、代码/基线资源、发表与证据状态；卡片底部将文章来源（`.source-chip`，期刊须写“简称 · IF · 中科院分区”）与机构中心（`.center-chip`）分别独立成 tag；仅在确认作者或机构官方仓库后填写代码链接；英文内容用忠实、完整、克制的中文重写。
7. 按 `AGENTS.md` Tips 规则生成目标数量的科研 Tips，引用一手权威来源并写清操作要点、适用条件与常见误区；无法核验来源时省略。
8. 严格沿用 `template.html` 的样式、DOM 类、固定锚点、日期切换 Combobox（含完整往期日期选项）与「做同款」GitHub 按钮更新 `index.html`，同步校对 Hero、导航、分段、全局编号、卡片数、页脚数据源和免责声明，不得残留占位符。
9. 自检：写入范围、`.txt` 归档与 `daily/index.txt` 一致性、研究画像匹配、机构与代码身份、论文版本、真实日期、全部外链 `target="_blank" rel="noopener noreferrer"`、统计与编号、免责声明及 UTF-8/LF。
10. 全部检查通过后，精确暂存 `index.html`、`daily/index.txt` 和新增的 `daily/...txt`，按 `AGENTS.md` 第 1.1 节格式 commit 并推送到 `origin main`。禁止 `git add .`，禁止暂存无关改动，禁止强推或改写历史。
11. 最终回复汇总：本期重点、论文总数、各分段数量、Tips 数量、日期范围、实际来源、首页与归档路径、commit 与 push 结果及 GitHub 链接。
```
