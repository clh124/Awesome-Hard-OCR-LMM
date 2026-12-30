# Awesome-Hard-OCR-LLM

<p align="center">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="#"><img src="https://img.shields.io/badge/TOPIC-HARD--OCR-blue.svg" alt="TOPIC"></a>
  <a href="#"><img src="https://img.shields.io/badge/SCOPE-2023%2B%20MLLM%2FVLM-orange.svg" alt="SCOPE"></a>
  <a href="#"><img src="https://img.shields.io/badge/CONTRIBUTIONS-WELCOME-brightgreen.svg" alt="CONTRIBUTIONS"></a>
</p>

<p align="center">
  <img src="./poster_ch.png" alt="大模型困难文本识别总览" width="100%">
</p>

本仓库整理 **大多模态模型（MLLMs）** 与 **视觉语言模型（VLMs）** 时代下，关于 **困难 OCR 识别** 与 **OCR 中心视觉理解** 的近期研究。

不同于通用 OCR、文档智能或宽泛的 MLLM benchmark 列表，本合集关注真正难以读懂图中文字的场景：退化和真实世界图像、密集或小文本、复杂文档结构、多语种和历史文字、手写，以及刻意隐藏、变形或叠加的文字。本列表主要覆盖 **2023 年以来**的工作，因为这一时期 MLLM/VLM 驱动的 OCR 与富文本视觉理解开始成为一个相对独立的研究方向。

🚀🚀🚀 欢迎贡献。如果你发现遗漏的论文、benchmark 或 challenge，请提交 issue，并附上标题、链接、venue/year，以及简短说明为什么它符合 hard OCR 的范围。

---

<!-- UPDATE_LOG_START -->
## 📰 更新日志

- **[2026-12-30]** 新增 7 篇论文（方法 +2，基准与数据集 +6；🌍 退化与真实世界 +2，📄 复杂文档 +3，✍️ 脚本、历史与手写 +6，🧪 人为构造与对抗 +1），新增 1 项竞赛。
- **[2026-12-24]** 新增 16 篇论文（方法 +8，基准与数据集 +11；🌍 退化与真实世界 +1，📄 复杂文档 +10，✍️ 脚本、历史与手写 +11，🧪 人为构造与对抗 +2），新增 2 项竞赛。
- **[2026-12-22]** 新增 5 篇论文（方法 +1，基准与数据集 +5；🌍 退化与真实世界 +3，📄 复杂文档 +4，✍️ 脚本、历史与手写 +3），新增 1 项竞赛。
- **[2026-12-21]** 新增 45 篇论文（方法 +30，基准与数据集 +29；🌍 退化与真实世界 +15，📄 复杂文档 +31，✍️ 脚本、历史与手写 +20，🧪 人为构造与对抗 +2）。
- **[2026-09-21]** 新增 98 篇论文（方法 +51，基准与数据集 +47；🌍 退化与真实世界 +12，📄 复杂文档 +70，✍️ 脚本、历史与手写 +29，🧪 人为构造与对抗 +6）。

*🆕 标记本次新增。论文总数去重，同一篇可计入多个分项。*
<!-- UPDATE_LOG_END -->

<a id="contents"></a>

## 目录

- [介绍](#introduction)
  - [收录范围](./SCOPE_CN.md)
  - [分类体系](#taxonomy)
- [Benchmarks 与数据集](#benchmarks-datasets)
  - [退化与真实世界 OCR](#bench-degraded-and-in-the-wild-ocr)
  - [复杂文档与结构化 OCR](#bench-complex-document-and-structured-ocr)
  - [脚本多样、历史与手写 OCR](#bench-script-diverse-historical-and-handwritten-ocr)
  - [人为构造与对抗性文字识别](#bench-synthetic-hidden-and-adversarial-hard-ocr)
- [研究论文](#research-papers)
  - [退化与真实世界 OCR](#degraded-and-in-the-wild-ocr)
  - [复杂文档与结构化 OCR](#complex-document-and-structured-ocr)
  - [脚本多样、历史与手写 OCR](#script-diverse-historical-and-handwritten-ocr)
  - [人为构造与对抗性文字识别](#synthetic-hidden-and-adversarial-hard-ocr)
- [竞赛](#competitions)
- [联系我们](#contact-us)

---

<a id="introduction"></a>

## ✨ 介绍

**Hard OCR** 指的是在图像质量、语言、版面结构或人为设计增加阅读难度时的 OCR 识别或 OCR 中心理解任务。本仓库的目标是追踪那些 OCR 不只是预处理步骤，而是多模态感知与推理核心瓶颈的研究工作。

<a id="taxonomy"></a>

### 🧭 分类体系

所有 **benchmarks 和数据集** 统一放在 **Benchmarks 与数据集** 中。**研究论文** 下的四个子章节只包含模型、方法或系统论文，不包含单独的 benchmark 条目。

两个分区共用下列四类。方法和基准分别判断，两项都达标的论文同时列入两区。具体标准见[收录范围](./SCOPE_CN.md)。

下载或代码栏中的「-」表示暂未找到相应的公开资源。

| 类别 | 关注点 | 包含 | 不包含 |
|---|---|---|---|
| Benchmarks 与数据集 | 四类困难下的文字感知训练与评测 | 能独立用于训练或直接评测 VLM 文字定位、识别或结构还原能力的标注图像数据集、测试集或评测协议 | 仅在现有基准上跑分、审计榜单或小规模对比现成接口的工作，以及论文附带的零散训练样本 |
| 退化与真实世界 OCR | 模糊、遮挡、小字与实拍噪声 | VLM 直接定位或转写弱光、模糊或遮挡下的文字，以及屏摄图像和扫描件中的密集小字 | 传统场景文字识别（STR）网络、用 VLM 编码器构建的独立 STR 网络，以及仅用 OCR 得分评价画质或修复效果的工作 |
| 复杂文档与结构化 OCR | 阅读顺序、表格、公式与版面结构 | 定位或转写字段原文与图表标签，还原版面、跨页阅读顺序、表格单元格和公式结构 | 仅做文档检索、RAG、问答、证据归因或图例关系推理 |
| 脚本多样、历史与手写 OCR | 多文字系统、古籍与手写体 | 辨认低资源文字、古籍异体字和附加符号，忠实转写手稿与手写公式，或定位手写笔画 | 仅做字义推断、翻译、语法纠错或 OCR 文本校对 |
| 人为构造与对抗性文字识别 | 刻意隐藏、变形或叠加的文字 | 定位或读出视觉错觉中的隐字、变形艺术字或多层叠印的文字 | 仅评测图像质量、攻击成功率或内容审核效果 |

---

### 🏷️ 交叉标签

一篇论文可能拥有多个标签，因为 hard OCR 的困难因素经常相互重叠。标签按其描述论文的作用进行分组。

| 分组 | 标签 | 含义 |
|---|---|---|
| 核心任务 | `recognition`, `localization` | 直接文本转录、字符/词识别、文本检测、grounding 或区域级 OCR。 |
| 辅助任务 | `reasoning`, `text-rich-vqa`, `document-qa`, `translation`, `KIE` | 描述共同评测的下游任务，收录依据仍是文字感知贡献。 |
| 视觉难度 | `degraded`, `occlusion`, `dense-text`, `high-resolution`, `scene-text`, `in-the-wild` | 困难视觉条件，如模糊、噪声、低分辨率、压缩、扫描伪影、遮挡或不完整文本、小/密集文本、高分辨率输入和真实世界场景文字。 |
| 文档结构 | `layout`, `structured-output`, `table/chart`, `table`, `formula`, `multi-page`, `long-context` | 页面结构和结构化转换，包括阅读顺序、多栏版面、Markdown/HTML/LaTeX/JSON 风格输出、表格、图表、公式、多页文档和长文本上下文。 |
| 语言与脚本 | `multilingual`, `low-resource`, `script-diverse`, `historical`, `handwriting` | 语言、脚本和书写风格偏移，包括多语种 OCR、低资源脚本、稀有脚本、历史文档、旧字体、书法和手写。 |
| 合成或对抗文本 | `synthetic-hard`, `hidden/adversarial` | 前者标记合成的训练或评测样本，后者标记刻意隐藏、变形或叠加的文字。分类只看文字难读的原因。 |

[[⬆️ 返回目录](#contents)]

---

<a id="benchmarks-datasets"></a>

## 📊 Benchmarks 与数据集

<a id="bench-degraded-and-in-the-wild-ocr"></a>

### 基准 · 🌍 退化与真实世界 OCR

| Benchmark | 论文 | Venue & Year | 亮点 | 标签 | 下载 |
|---|---|---|---|---|---|
| SealBench 🆕 | [SealBench](https://arxiv.org/abs/2612.44173v1) | arXiv 2026 | 印章上的弧排、双环和叠印会打乱文字顺序，磨损又会遮住笔画。SealBench 按印章版式和退化程度分组，用机构名完全匹配率和字符错误率检验模型能否完整抄出印文。 | `recognition`, `synthetic-hard`, `degraded` | - |
| OmniParseBench 🆕 | [OmniParseBench](https://arxiv.org/abs/2612.37952v1) | arXiv 2026 | 同一张表格换一种写法，内容可以完全不变。OmniParseBench 在多语种手写、旋转和退化页面上逐项核对文字、表格与版面，接受等价格式，同时保留对错读数字的检查。 | `recognition`, `layout`, `table` | [HuggingFace](https://huggingface.co/datasets/datalab-to/omni_parse_bench) |
| NusaDoc v3 Benchmark | [NusaDoc v3 Benchmark](https://arxiv.org/abs/2612.31735v1) | arXiv 2026 | NusaDoc 为手写表单等印尼语文档渲染图配上 JSON 标注。测试集分为清晰页面、带印章或倾斜的页面，以及模拟透视变形与阴影的手机拍摄图，分别核对字段、明细行和整条记录。 | `recognition`, `KIE`, `degraded` | [HuggingFace](https://huggingface.co/datasets/ridloabelian/nusadoc-v3-bench) · [GitHub](https://github.com/ridloabelian/nusabench) |
| PureDocBench | [PureDocBench](https://arxiv.org/abs/2605.07492) | arXiv 2026 | 将 1,475 页文档分别制成清晰、数字退化和真实场景三个版本，共 4,425 张图像。对照同一页的三个版本，评测文字、公式、表格和阅读顺序的还原情况。 | `recognition`, `degraded`, `in-the-wild` | [HuggingFace](https://huggingface.co/datasets/zhihengli-casia/puredocbench) |
| MDPBench | [MDPBench](https://arxiv.org/abs/2603.28130) | NeurIPS 2026 | 用 17 种语言的 3,400 张文档图像比较数字原页和实拍页面的解析效果，覆盖多种文字系统和低资源语言。评测分为公开集和私有集。 | `recognition`, `in-the-wild`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/Delores-Lin/MDPBench) |
| Dynamic Video OCR Benchmark | [Dynamic Video OCR Benchmark](https://arxiv.org/abs/2502.06445) | arXiv 2025 | 在新闻、广告、代码编辑器等场景的 1,477 张人工标注视频帧上，用词错误率、字符错误率和准确率评测文字转写，涵盖遮挡和艺术字。 | `recognition`, `in-the-wild`, `occlusion` | [GitHub](https://github.com/video-db/ocr-benchmark#dataset) |
| BrailleBench | [BrailleBench](https://arxiv.org/abs/2610.36195v2) | arXiv 2026 | 生成器模拟盲文凸点、纸张纹理和拍摄退化。用合成数据训练后，模型在实拍图上的转写更准。基准用 259 张照片分别评测英语全写和缩写盲文。 | `recognition`, `script-diverse`, `in-the-wild` | [GitHub](https://github.com/Kartik0806/BrailleBench/tree/main/real-braille-images) |
| Ocean-OCR | [Ocean-OCR](https://arxiv.org/abs/2501.15558) | arXiv 2025 | 30 亿参数的视觉语言模型用原生分辨率编码图像。配套评测覆盖中英文密集文档、场景文字和手写文本，提供图像、转写标注和评分脚本。 | `recognition`, `scene-text`, `handwriting` | [GitHub](https://github.com/guoxy25/Ocean-OCR/tree/main/OCR_eval_data) |
| SceneFaith | [SceneFaith](https://arxiv.org/abs/2609.34781v1) | arXiv 2026 | 模型可能把场景中的异常拼写改成常见词。SceneFaith 记录图中实际拼写和常规拼写，通过模糊目标文字或只替换背景，测量上下文对转写的影响。 | `recognition`, `scene-text`, `synthetic-hard` | [GitHub](https://github.com/pasterinjlu/Context_OCR) |
| SAVIOR | [SAVIOR](https://arxiv.org/abs/2611.27319v1) | WACVW 2026 | SAVIOR 按小字、竖排和退化扫描等识别失败类型筛选金融文档，适配 Qwen2.5-VL。SAVIOR-Bench 用 PaIRS 检查词间相对位置，公开版含 509 份文档图像，标注需另申请。 | `recognition`, `degraded`, `layout` | [HuggingFace](https://huggingface.co/datasets/hyperbots-inc/SAVIOR-Bench) |
| Hawkeye | [Hawkeye](https://arxiv.org/abs/2610.41254v1) | arXiv 2026 | Hawkeye 用模糊视频帧和词袋 F1 奖励训练 Qwen3-VL 转写小字。BSTRB 将同一物体在不同距离拍摄的图像与转写配对，验证集和测试集由人工核对，数据需申请访问。 | `recognition`, `degraded`, `scene-text` | [HuggingFace](https://huggingface.co/datasets/byron123t/BSTRB) |
| inkGround | [inkGround](https://arxiv.org/abs/2610.38720v1) | arXiv 2026 | 给定目标词，模型在整页手写照片中定位并描出连笔笔画。基准用轨迹距离和点集距离比对经人工核验的参考笔迹，另在真实记录的书写轨迹上复核。 | `localization`, `handwriting`, `in-the-wild` | - |
| DDVR-Net | [DDVR-Net](https://arxiv.org/abs/2610.16956v1) | ACM MM 2026 | 在整页图像和给定字框上分离字形与损伤特征，按字符可见性调节上下文补全。配套基准为藏文、蒙古文和维吾尔文历史文档标注字符、位置和损伤类型。 | `recognition`, `historical`, `degraded` | - |
| NA-GOT / HANS | [NA-GOT / HANS](https://arxiv.org/abs/2610.12363v1) | arXiv 2026 | HANS 保留手写解题过程的分行，标注涂改区域并从参考转写中剔除已删内容。NA-GOT 通过视觉特征门控和注意力校正抑制涂改干扰，按原文还原文字和公式。 | `recognition`, `handwriting`, `formula` | - |
| PolyOCR-Venus / OCRBench v2.1 | [PolyOCR-Venus / OCRBench v2.1](https://arxiv.org/abs/2609.37712v1) | arXiv 2026 | PolyOCR-Venus 根据教师可靠性和相对学生的优势调节蒸馏权重，直接定位文字并转写整页。OCRBench v2.1 修订参考标注和评分方法，单独评测文字、公式与文档还原。 | `recognition`, `localization`, `layout` | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus/blob/main/evaluation/ocrbench_v2/data/ocrbench_v21.tsv) |
| DecoyBench | [DecoyBench](https://arxiv.org/abs/2609.31403v1) | DocInsights 2026 | 同一张图用清晰轮廓和柔和阴影叠印两段不同的文字。DecoyBench 在两种分辨率下分别核对每层转写，检验模型是否漏读其中一层。 | `recognition`, `hidden/adversarial`, `synthetic-hard` | [GitHub](https://github.com/yesdopepe/DecoyBench#dataset) · [GitHub](https://github.com/yesdopepe/DecoyBench) |
| ClearText-Video | [ClearText-Video](https://arxiv.org/abs/2608.28784v1) | arXiv 2026 | MLLM 在真实视频中读字对模糊、低分辨率极敏感,而既有基准忽略质量变化。CTVid 发布 4,639 条富文本第一视角视频、160 万场景文字标注与 22 万中英 QA 对,每条含高质/降质/复原三种版本。评测发现模糊比低分辨率更致命,复原甚至会篡改 MLLM 依赖的文字证据。 | `degraded`, `in-the-wild`, `scene-text` | [HuggingFace](https://huggingface.co/datasets/jinlong17/CTVid-Bench) · [GitHub](https://github.com/jinlong17/CTVid-Bench) |
| WildHandBench | [WildHandBench](https://arxiv.org/abs/2608.22959v1) | arXiv 2026 | 印刷文档 OCR 已超 96%,但手写文本仍被忽视。WildHandBench 收集 500 份手写文档,覆盖 4 语言、3 结构(正文/表格/公式)与 9 类真实场景,并提出 PDE 指标。18 个 MLLM 最佳仅 71.85%,人类 77.09%;模型错误 63-91% 为先验驱动。 | `recognition`, `handwriting`, `degraded` | - |
| ClinOCR-Bench | [ClinOCR-Bench](https://arxiv.org/abs/2607.03650v1) | arXiv 2026 | 临床扫描文档(化验单、表单)是 OCR 长期痛点,既有研究多使用私有数据。作者发布 ClinOCR-Bench,含 384 张扫描图像、六类子集(正常/手写/低质/旋转/表格/混合伪影),并对主流开源与商业 VLM 给出基线评测。 | `recognition`, `degraded`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/ClinOCR-Bench/ClinOCR-Bench) · [GitHub](https://github.com/ClinOCR-Bench/ClinOCR-Bench) |
| sinhala-ocr-lk-acts-1010 | [sinhala-ocr-lk-acts-1010](https://arxiv.org/abs/2606.29378v1) | MERCon 2026 | 僧伽罗语页面级 OCR 此前无真实数据集。作者发布 sinhala-ocr-lk-acts-1010(1010 页,跨 1981-2019),用 QLoRA 微调 DeepSeek-OCR、LightOnOCR-2-1B;LightOnOCR-2-1B 达 CER 1.05%,优于 Surya、Tesseract v5 与 Google Document AI。 | `recognition`, `low-resource`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/avishadilhara/sinhala-ocr-lk-acts-1010) · [GitHub](https://github.com/avishadilhara/Cross-Temporal-Sinhala-OCR) |
| Devanagari OCR-VLM Bench | [Devanagari OCR-VLM Bench](https://arxiv.org/abs/2606.29213v1) | arXiv 2026 | OCR-VLM 在印度系文字上的表现缺乏刻画。作者对 10 个系统(经典、开放 VLM、专用 OCR-VLM、前沿闭源)在印地语四种退化与 300 张真实扫描上做基准,并做 ByT5 后校正;真实扫描拉开 76 点差距,英文 OCR 强不代表印地语强。 | `recognition`, `script-diverse`, `degraded` | [构建与评测代码](https://github.com/Aditya-PS-05/devanagari-ocr-benchmark) |
| BanglaWild | [BanglaWild](https://arxiv.org/abs/2608.03884v1) | arXiv 2026 | 提出 BanglaWild,2535 张真实场景孟加拉语文字基准;评测 15 个 VLM 与 3 个 OCR 系统,给出 15 类错误分类。 | `recognition`, `scene-text`, `in-the-wild` | - |
| ConfBench | [ConfBench](https://arxiv.org/abs/2608.01792v1) | arXiv 2026 | 同一文档经过多种受控退化，纯图像输入下按字符串编辑相似度核验可见字段。 | `KIE`, `degraded`, `dense-text` | [HuggingFace](https://huggingface.co/datasets/amazon/ConfBench) |
| CC-OCR V2 | [CC-OCR V2: Benchmarking Large Multimodal Models for Literacy in Real-world Document Processing](https://arxiv.org/abs/2605.03903) | arXiv 2026 | 面向企业真实文档处理的 OCR benchmark，覆盖解析、grounding 和 QA 中的 hard/corner cases。 | `recognition`, `layout`, `KIE`, `document-qa` | [HuggingFace](https://huggingface.co/datasets/Eioss/CC-OCR-V2) |
| CC-OCR | [CC-OCR: A Comprehensive and Challenging OCR Benchmark for Evaluating Large Multimodal Models in Literacy](https://arxiv.org/abs/2412.02210) | ICCV 2025 | 四个赛道覆盖多场景阅读、多语种阅读、文档解析和 KIE。 | `recognition`, `multilingual`, `layout`, `KIE` | [HuggingFace](https://huggingface.co/datasets/wulipc/CC-OCR) |
| GlotOCR Bench | [GlotOCR Bench: OCR Models Still Struggle Beyond a Handful of Unicode Scripts](https://arxiv.org/abs/2604.12978) | arXiv 2026 | 跨 100+ Unicode 脚本的 OCR 泛化 benchmark，包含干净和退化渲染文本。 | `recognition`, `multilingual`, `script-diverse`, `degraded` | [HuggingFace](https://huggingface.co/datasets/cis-lmu/glotocr-bench) |
| KazakhOCR | [KazakhOCR: A Synthetic Benchmark for Evaluating Multimodal Models in Low-Resource Kazakh Script OCR](https://huggingface.co/papers/2603.13238) | ACL AbjadNLP 2026 | 合成哈萨克文字 OCR，覆盖字体、颜色、噪声、模糊和旋转变化。 | `recognition`, `multilingual`, `low-resource`, `synthetic-hard`, `degraded` | [HuggingFace](https://huggingface.co/datasets/henrygagnier/kazakh-ocr) |
| OCRBench v2 | [OCRBench v2: An Improved Benchmark for Evaluating Large Multimodal Models on Visual Text Localization and Reasoning](https://arxiv.org/abs/2501.00321) | NeurIPS D&B 2025 | 双语 benchmark，包含 31 个场景，评估识别、定位、版面感知和 OCR 推理。 | `recognition`, `localization`, `layout`, `reasoning` | [Google Drive](https://drive.google.com/file/d/1Hk1TMu--7nr5vJ7iaNwMQZ_Iw9W_KI3C/view?usp=sharing) · [GitHub](https://github.com/Yuliang-Liu/MultimodalOCR/blob/main/OCRBench_v2/README.md) |
| OCRBench | [OCRBench: On the Hidden Mystery of OCR in Large Multimodal Models](https://arxiv.org/abs/2305.07895) | arXiv 2023 | 面向 MLLM 的 OCR 评测，覆盖场景文本、文档 VQA、KIE 和手写数学。 | `recognition`, `document-qa`, `KIE`, `formula`, `handwriting` | [图像](https://drive.google.com/file/d/1a3VRJx3V3SdOmPr7499Ky0Ug8AwqGUHO/view?usp=drive_link) · [GitHub](https://github.com/Yuliang-Liu/MultimodalOCR/blob/main/OCRBench/README.md) |
| RIO-Bench | [Read or Ignore? A Unified Benchmark for Typographic-Attack Robustness and Text Recognition in Vision-Language Models](https://arxiv.org/abs/2512.11899) | arXiv 2025 | 文字读取分项要求模型按提示读出场景文字，可与忽略叠字后的物体判断分开评测。 | `recognition`, `hidden/adversarial`, `reasoning` | [HuggingFace](https://huggingface.co/datasets/turing-motors/RIO-Bench) |
| VCR-Wiki | [VCR: Visual Caption Restoration](https://arxiv.org/abs/2406.06462) | ICLR 2025 | 利用像素级提示和视觉上下文恢复部分遮挡的 caption。 | `recognition`, `occlusion`, `reasoning` | [HuggingFace](https://huggingface.co/collections/vcr-org/vcr-visual-caption-restoration) · [GitHub](https://github.com/tianyu-z/VCR) |

[[⬆️ 返回目录](#contents)]

<a id="bench-complex-document-and-structured-ocr"></a>

### 基准 · 📄 复杂文档与结构化 OCR

| Benchmark | 论文 | Venue & Year | 亮点 | 标签 | 下载 |
|---|---|---|---|---|---|
| MoganOCR-TR / TurkishOCR-Bench 🆕 | [MoganOCR-TR / TurkishOCR-Bench](https://arxiv.org/abs/2612.41708v1) | arXiv 2026 | 土耳其语附标、手写和密集表格容易在页面缩放时丢失细节。MoganOCR-TR 微调 Qwen3.5-2B，在推理时提高分辨率，输出带表格和公式的 Markdown。TurkishOCR-Bench 逐页核验文字、数字和结构。 | `recognition`, `structured-output`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/moganai/TurkishOCR-Bench) |
| OmniParseBench 🆕 | [OmniParseBench](https://arxiv.org/abs/2612.37952v1) | arXiv 2026 | 同一张表格换一种写法，内容可以完全不变。OmniParseBench 在多语种手写、旋转和退化页面上逐项核对文字、表格与版面，接受等价格式，同时保留对错读数字的检查。 | `recognition`, `layout`, `table` | [HuggingFace](https://huggingface.co/datasets/datalab-to/omni_parse_bench) |
| MarketChartBench | [MarketChartBench](https://arxiv.org/abs/2612.32316v1) | arXiv 2026 | 报告图表中的数值、量级和时间范围可能分散在页面各处。MarketChartBench 将报告页面与人工复核的数值记录配对，分别评测数值召回和整条记录的准确性。模型常能读出数字，却漏掉或错配时间范围。 | `recognition`, `KIE`, `table/chart` | - |
| NusaDoc v3 Benchmark | [NusaDoc v3 Benchmark](https://arxiv.org/abs/2612.31735v1) | arXiv 2026 | NusaDoc 为手写表单等印尼语文档渲染图配上 JSON 标注。测试集分为清晰页面、带印章或倾斜的页面，以及模拟透视变形与阴影的手机拍摄图，分别核对字段、明细行和整条记录。 | `recognition`, `KIE`, `degraded` | [HuggingFace](https://huggingface.co/datasets/ridloabelian/nusadoc-v3-bench) · [GitHub](https://github.com/ridloabelian/nusabench) |
| CaRP | [CaRP](https://arxiv.org/abs/2612.31361v1) | arXiv 2026 | 文档解析器可能对误读的词给出高置信度。CaRP 先用人工复核的区域标注核对词和文本块，再检验置信度能否揭示错误。整份文档另行评测文字、版面、表格和公式还原。 | `recognition`, `layout`, `table` | - |
| Rosheta | [Rosheta](https://arxiv.org/abs/2612.11437v1) | arXiv 2026 | 埃及手写处方常混用阿拉伯语和英语。Rosheta 将图像与药师核验的字段配对，按规范化后的完全匹配评测可见商品名，区分漏读和错读。原图仅供非商业研究，须申请访问。 | `recognition`, `handwriting`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/youssefkhalil320/rosheta) · [GitHub](https://github.com/youssefkhalil320/Rosheta_benchmarking) |
| OBIVR / OBI-GCoT | [OBIVR / OBI-GCoT](https://arxiv.org/abs/2612.07018v1) | AAAI 2027 | 甲骨拓片中的字形细小，阅读顺序不一。OBI-GCoT 将字框、字类和专家标注的阅读顺序关联起来。OBIVR 先学习字符定位与识别，再利用阅读顺序监督进行区域排序和释读。 | `localization`, `recognition`, `historical` | - |
| DiploMat | [DiploMat](https://arxiv.org/abs/2611.38852v1) | arXiv 2026 | 转写手写算式时，模型可能擅自把写错的数字改对。DiploMat 用真实笔迹组成仅一位数字不同的正误算式对，按各模型的数字混淆率估计偶然改对的次数，检验算术关系对忠实转写的影响。 | `recognition`, `handwriting`, `formula` | - |
| DocAtlas | [DocAtlas](https://arxiv.org/abs/2605.12623) | arXiv 2026 | 通过 DOCX 差分渲染和 LaTeX 合成获取文字与版面标注。用这些标注替代模型预测作为 DPO 正样本，提升了跨语言文档解析的准确率。基准涵盖 82 种语言和 9 项任务。 | `recognition`, `multilingual`, `low-resource` | [HuggingFace](https://huggingface.co/datasets/ahmedheakl/DocAtlas-Bench) |
| PureDocBench | [PureDocBench](https://arxiv.org/abs/2605.07492) | arXiv 2026 | 将 1,475 页文档分别制成清晰、数字退化和真实场景三个版本，共 4,425 张图像。对照同一页的三个版本，评测文字、公式、表格和阅读顺序的还原情况。 | `recognition`, `degraded`, `in-the-wild` | [HuggingFace](https://huggingface.co/datasets/zhihengli-casia/puredocbench) |
| MDPBench | [MDPBench](https://arxiv.org/abs/2603.28130) | NeurIPS 2026 | 用 17 种语言的 3,400 张文档图像比较数字原页和实拍页面的解析效果，覆盖多种文字系统和低资源语言。评测分为公开集和私有集。 | `recognition`, `in-the-wild`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/Delores-Lin/MDPBench) |
| OmniDocBench | [OmniDocBench](https://arxiv.org/abs/2412.07626) | CVPR 2025 | 原版涵盖手写笔记、密排报纸等 9 类文档，标注 19 种版面类别和 15 种属性。可评测整页解析，也可按任务和属性分析错误。 | `recognition`, `layout`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/opendatalab/OmniDocBench) |
| GroundTeX | [GroundTeX](https://arxiv.org/abs/2612.07483v1) | arXiv 2026 | 从带标签的 PDF 结构树中提取文本框、阅读顺序、LaTeX 公式和 HTML 表格。作者发布了超过 120 万页标注，并用等量训练数据比较不同标注流程对科学文档解析的影响。 | `layout`, `formula`, `table` | [HuggingFace](https://huggingface.co/datasets/piushorn/groundtex) |
| AmbiHTMLBench | [AmbiHTMLBench](https://arxiv.org/abs/2611.06449v1) | arXiv 2026 | 用忠实转写原页的 HTML 训练模型，按内容块召回率筛选和重采样。等预算对照验证了转写目标的效果。1,115 页专家标注和配套评测代码用于核对文字、表格单元格和版面。 | `recognition`, `structured-output`, `layout` | [HuggingFace](https://huggingface.co/datasets/Theseus-Lab/AmbiHTMLBench) |
| GOT-OCR2.0 | [GOT-OCR2.0](https://arxiv.org/abs/2409.01704) | arXiv 2024 | 端到端模型可输出纯文本或保留公式、表格结构的转写。作者另建了经人工核验的中英文评测集，包含 400 张场景照片和 90 页格式化文档。 | `recognition`, `structured-output`, `formula` | [Google Drive](https://drive.google.com/drive/folders/1OdDtsJ8bFJYlNUzCQG4hRkUL6V-qBQaN?usp=sharing) |
| Synth-JDoc | [Synth-JDoc](https://arxiv.org/abs/2608.28248v1) | arXiv 2026 | Synth-JDoc 将日文排成横排或竖排多栏页面，按段落插入配图和图注，生成带转写标注的训练集。对照实验在真实竖排文档上验证了配图和图注对 VLM 识别的作用。 | `recognition`, `layout`, `script-diverse` | [HuggingFace](https://huggingface.co/datasets/llm-jp/Synth-JDoc) |
| REGARD | [REGARD](https://arxiv.org/abs/2612.20606v1) | arXiv 2026 | REGARD 联合核对多个目标文字框及框内原文，单独报告位置与转写质量。模型通过裁图教师蒸馏与集合匹配奖励学习在整图上找全目标。 | `localization`, `recognition`, `dense-text` | - |
| WordPin | [WordPin](https://arxiv.org/abs/2612.16237v2) | arXiv 2026 | 逐词标注页面上的文字框，单独检查相同词语多次出现时能否找对每个位置。 | `localization`, `layout`, `dense-text` | - |
| FineRich / FRBench | [FineRich / FRBench](https://arxiv.org/abs/2612.11339v1) | arXiv 2026 | FineRich 用局部裁图提供监督，训练模型从整图精读指定区域。FRBench 通过标框、坐标指读和整页结构评测核验结果。 | `recognition`, `localization`, `structured-output` | [ModelScope](https://www.modelscope.cn/datasets/inclusionAI/finerich) |
| Nuqta OCR | [Nuqta OCR](https://arxiv.org/abs/2612.03484v1) | arXiv 2026 | 模型学习照图转写阿拉伯语附标，通过对照样本减少漏标和臆造。评测保留原始附标，分别统计命中、漏写和多写。 | `recognition`, `script-diverse`, `structured-output` | [GitHub](https://github.com/SalahAlHaismawi/nuqta-ocr) |
| Dianjin-DocBench | [Dianjin-DocBench](https://arxiv.org/abs/2612.08145v1) | arXiv 2026 | 中英文金融文档同时标注单页区域和跨页接续关系。评测分别核对文字、公式、表格以及被分页截断的段落和表格。 | `multi-page`, `table`, `layout` | - |
| WSP-VLM | [WSP-VLM](https://arxiv.org/abs/2611.39858v1) | arXiv 2026 | 阿拉伯语文档、表格和手写转写数据可用于独立评测 VLM。公开划分区分调试样本与保留测试样本，可逐任务核对文字识别结果。 | `recognition`, `handwriting`, `table` | [HuggingFace](https://huggingface.co/collections/Misraj/wsp) · [GitHub](https://github.com/misraj-ai/wsp-vlm) |
| Granite Docling V2 | [Granite Docling V2](https://arxiv.org/abs/2611.37727v1) | arXiv 2026 | 模型从单页图像直接生成 DocLang，记录内容、元素类型、位置和阅读顺序。配套基准按统一规则重标注页面，分别核验内容与结构。 | `structured-output`, `layout`, `table` | [Download](https://docling.ai/benchmarks/) |
| IntentBench | [IntentBench](https://arxiv.org/abs/2611.32446v3) | arXiv 2026 | 按批注中的插入、删除和替换标记还原文档，分别评估全文、修改区与未修改区的转写。 | `recognition`, `structured-output`, `layout` | - |
| SAVIOR | [SAVIOR](https://arxiv.org/abs/2611.27319v1) | WACVW 2026 | SAVIOR 按小字、竖排和退化扫描等识别失败类型筛选金融文档，适配 Qwen2.5-VL。SAVIOR-Bench 用 PaIRS 检查词间相对位置，公开版含 509 份文档图像，标注需另申请。 | `recognition`, `degraded`, `layout` | [HuggingFace](https://huggingface.co/datasets/hyperbots-inc/SAVIOR-Bench) |
| ParseBench-2 | [ParseBench-2](https://arxiv.org/abs/2611.17400v1) | arXiv 2026 | ParseBench-2 用 4,317 页文档分别评测正文、格式、表格、图表、区域定位和表单。数值改写、表头错配等严重错误会限制相应任务的得分。 | `recognition`, `layout`, `table/chart` | [HuggingFace](https://huggingface.co/datasets/llamaindex/ParseBench-2) · [GitHub](https://github.com/run-llama/ParseBench) |
| Unlimited OCR 2 | [Unlimited OCR 2](https://arxiv.org/abs/2610.39308v2) | arXiv 2026 | Unlimited OCR 2 用稀疏滑窗注意力限制每步读取的视觉词元数，分块解码时复用边界页缓存。MarathonDocBench 用 100 份百页级文档评测跨页文字、表格和阅读顺序的还原。 | `recognition`, `multi-page`, `long-context` | [ModelScope](https://www.modelscope.cn/datasets/baidu/MarathonDocBench) |
| SARA / RPD-Unidoc | [SARA / RPD-Unidoc](https://arxiv.org/abs/2610.20335v2) | NeurIPS 2026 | SARA 对齐多层视觉特征，再将其注入冻结的 VLM，联合预测区域框、文本和阅读顺序。Read-Parse-Describe 数据集还提供表格结构标注。 | `localization`, `recognition`, `layout` | [HuggingFace](https://huggingface.co/datasets/chen-doc-ai/Unified_Document_Understanding_Dataset) |
| CLDoc-HHRBench | [CLDoc-HHRBench](https://arxiv.org/abs/2610.18238v1) | arXiv 2026 | 给定标题文字、框和阅读顺序，模型保留每级最近标题所在的页图，用版式线索还原跨页标题树。CLDoc-HHRBench 提供长文档的标题层级标注。 | `layout`, `multi-page`, `long-context` | - |
| NA-GOT / HANS | [NA-GOT / HANS](https://arxiv.org/abs/2610.12363v1) | arXiv 2026 | HANS 保留手写解题过程的分行，标注涂改区域并从参考转写中剔除已删内容。NA-GOT 通过视觉特征门控和注意力校正抑制涂改干扰，按原文还原文字和公式。 | `recognition`, `handwriting`, `formula` | - |
| PolyOCR-Venus / OCRBench v2.1 | [PolyOCR-Venus / OCRBench v2.1](https://arxiv.org/abs/2609.37712v1) | arXiv 2026 | PolyOCR-Venus 根据教师可靠性和相对学生的优势调节蒸馏权重，直接定位文字并转写整页。OCRBench v2.1 修订参考标注和评分方法，单独评测文字、公式与文档还原。 | `recognition`, `localization`, `layout` | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus/blob/main/evaluation/ocrbench_v2/data/ocrbench_v21.tsv) |
| TORQUE | [Tables Decoded (DELTA/TARQA)](https://arxiv.org/abs/2609.17458v1) | arXiv 2026 | 印地语表格图像配有单元格及结构真值，覆盖原生电子表格和扫描件。表格还原与问答分别评测。 | `table`, `structured-output`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/bharatgenai/TORQUE) · [GitHub](https://github.com/Tihiitborg/Tables-Decoded) |
| WildHandBench | [WildHandBench](https://arxiv.org/abs/2608.22959v1) | arXiv 2026 | 印刷文档 OCR 已超 96%,但手写文本仍被忽视。WildHandBench 收集 500 份手写文档,覆盖 4 语言、3 结构(正文/表格/公式)与 9 类真实场景,并提出 PDE 指标。18 个 MLLM 最佳仅 71.85%,人类 77.09%;模型错误 63-91% 为先验驱动。 | `recognition`, `handwriting`, `degraded` | - |
| FinixDoc-VL / FinixDocBench | [FinixDoc-VL](https://arxiv.org/abs/2608.22842v1) | arXiv 2026 | 同形字对比训练和分阶段强化学习改进金融文档解析。配套基准检验密集表格、拍照退化与超大页面。 | `structured-output`, `table`, `recognition` | [HuggingFace](https://huggingface.co/datasets/inclusionAI/FinixDocBench) |
| OmniHandwritingOCR | [OmniHandwritingOCR](https://arxiv.org/abs/2608.18586v1) | arXiv 2026 | MLLM 在真实手写 OCR 上的能力长期缺考,旧基准偏向印刷体或单行。作者整合 7.76 万标注图,覆盖英中文本与单/多行公式并按结构复杂度分层,以五种统一指标评测 13 个系统,揭示多行公式性能骤降与幻觉式纠正等失效模式。 | `recognition`, `handwriting`, `formula` | [HuggingFace](https://huggingface.co/datasets/gzn020619/OmniHandwritingOCR) |
| CADP-Bench | [CADP-Bench](https://arxiv.org/abs/2608.17550v1) | arXiv 2026 | 学术页面的表格、公式、图表、伪代码等结构在 Markdown 中难以保真。作者提出可编译学术文档解析范式,将页面重构为上下文 LaTeX + 可执行 Python,发布 1,630 张专家标注的多结构页面基准与回灌编译评测协议;前沿 MLLM 仍难做高保真可执行重构。 | `structured-output`, `formula`, `table/chart` | [GitHub](https://github.com/AriKing11/CADP-Bench) |
| TableParseMap | [DEC / TableParseMap](https://arxiv.org/abs/2608.09842v1) | arXiv 2026 | 复杂表格按场景与错误类型标注。独立的结构相似度评测支持按单元格、合并关系和内容分析错误。 | `table`, `structured-output`, `layout` | - |
| Infinity-Parser2 | [Infinity-Parser2](https://arxiv.org/abs/2607.07836v3) | arXiv 2026 | 文档解析受限于表格/公式/图表/阅读顺序的高质量标注稀缺。Infinity-Parser2 将可控渲染+迭代精修合成引擎与可验证多任务 RLVR 结合,联合训练八项目标(解析、版面、表格、数学、图表、化学式、文档 VQA、通用多模态理解),开源中英双语 500 万样本 Infinity-Doc2-5M。Pro 版在 olmOCR-Bench 达 87.6%、ParseBench 74.3%,超越 DeepSeek-OCR-2 等。 | `recognition`, `layout`, `structured-output` | [HuggingFace](https://huggingface.co/datasets/infly/Infinity-Doc2-5M) |
| HunyuanOCR-1.5 / CHAOS-Bench | [HunyuanOCR-1.5](https://arxiv.org/abs/2607.04884v3) | arXiv 2026 | DFlash 加速密集文档的文字解码。CHAOS-Bench 独立评测困难页面的文字和结构还原。 | `recognition`, `structured-output`, `multilingual` | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanOCR/tree/main/benchmarks/CHAOS-Bench) |
| ClinOCR-Bench | [ClinOCR-Bench](https://arxiv.org/abs/2607.03650v1) | arXiv 2026 | 临床扫描文档(化验单、表单)是 OCR 长期痛点,既有研究多使用私有数据。作者发布 ClinOCR-Bench,含 384 张扫描图像、六类子集(正常/手写/低质/旋转/表格/混合伪影),并对主流开源与商业 VLM 给出基线评测。 | `recognition`, `degraded`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/ClinOCR-Bench/ClinOCR-Bench) · [GitHub](https://github.com/ClinOCR-Bench/ClinOCR-Bench) |
| MORE | [MORE](https://arxiv.org/abs/2607.02956v1) | arXiv 2026 | 现有文档解析基准偏重英文与中文,长尾语言成为评测盲区。作者发布 MORE:覆盖 149 种语言、1,288 页真实文档,带文本/公式/表格/代码/目录/阅读顺序结构标注。对主流 VLM 与专用 OCR 模型的基线评测揭示长尾语言与结构化解析的薄弱环节。 | `multilingual`, `low-resource`, `script-diverse` | [HuggingFace](https://huggingface.co/datasets/zimoqingfeng/MORE) · [GitHub](https://github.com/zimoqingfeng/MORE) |
| KhatianDoc | [KhatianDoc](https://arxiv.org/abs/2609.03597v1) | arXiv 2026 | 孟加拉语手写地契中的特殊数字和分数符号有独立识别标注，可单独核验原始符号。 | `recognition`, `low-resource`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/RaiyanKhaan/KhatianDoc) |
| LongDocBench | [LongDocBench](https://arxiv.org/abs/2608.15064v1) | arXiv 2026 | 长文档 TOC 层级与上下文关系恢复基准;85 篇文档 2,582 页,含 3,937 标题节点与 3,258 关系。 | `long-context`, `multi-page`, `layout` | - |
| ConfBench | [ConfBench](https://arxiv.org/abs/2608.01792v1) | arXiv 2026 | 同一文档经过多种受控退化，纯图像输入下按字符串编辑相似度核验可见字段。 | `KIE`, `degraded`, `dense-text` | [HuggingFace](https://huggingface.co/datasets/amazon/ConfBench) |
| AncientDoc | [Benchmarking Vision-Language Models on Chinese Ancient Documents: From OCR to Knowledge Reasoning](https://arxiv.org/abs/2509.09731) | arXiv 2025 | 中文古籍文档 benchmark，覆盖页面级 OCR、翻译、知识 QA 和推理 QA。 | `recognition`, `historical`, `script-diverse`, `reasoning`, `translation` | [HuggingFace](https://huggingface.co/datasets/ByteDance/AncientDoc) |
| CC-OCR V2 | [CC-OCR V2: Benchmarking Large Multimodal Models for Literacy in Real-world Document Processing](https://arxiv.org/abs/2605.03903) | arXiv 2026 | 面向企业真实文档处理的 OCR benchmark，覆盖解析、grounding 和 QA 中的 hard/corner cases。 | `recognition`, `layout`, `KIE`, `document-qa` | [HuggingFace](https://huggingface.co/datasets/Eioss/CC-OCR-V2) |
| CC-OCR | [CC-OCR: A Comprehensive and Challenging OCR Benchmark for Evaluating Large Multimodal Models in Literacy](https://arxiv.org/abs/2412.02210) | ICCV 2025 | 四个赛道覆盖多场景阅读、多语种阅读、文档解析和 KIE。 | `recognition`, `multilingual`, `layout`, `KIE` | [HuggingFace](https://huggingface.co/datasets/wulipc/CC-OCR) |
| KITAB-Bench | [KITAB-Bench: A Comprehensive Multi-Domain Benchmark for Arabic OCR and Document Understanding](https://arxiv.org/abs/2502.14949) | ACL Findings 2025 | 阿拉伯语 OCR/文档 benchmark，覆盖版面、行识别、表格、图表和 PDF-to-Markdown。 | `recognition`, `multilingual`, `layout`, `structured-output`, `table/chart` | [HuggingFace](https://huggingface.co/kitab-bench) |
| OCRBench v2 | [OCRBench v2: An Improved Benchmark for Evaluating Large Multimodal Models on Visual Text Localization and Reasoning](https://arxiv.org/abs/2501.00321) | NeurIPS D&B 2025 | 双语 benchmark，包含 31 个场景，评估识别、定位、版面感知和 OCR 推理。 | `recognition`, `localization`, `layout`, `reasoning` | [Google Drive](https://drive.google.com/file/d/1Hk1TMu--7nr5vJ7iaNwMQZ_Iw9W_KI3C/view?usp=sharing) · [GitHub](https://github.com/Yuliang-Liu/MultimodalOCR/blob/main/OCRBench_v2/README.md) |
| OCRBench | [OCRBench: On the Hidden Mystery of OCR in Large Multimodal Models](https://arxiv.org/abs/2305.07895) | arXiv 2023 | 面向 MLLM 的 OCR 评测，覆盖场景文本、文档 VQA、KIE 和手写数学。 | `recognition`, `document-qa`, `KIE`, `formula`, `handwriting` | [图像](https://drive.google.com/file/d/1a3VRJx3V3SdOmPr7499Ky0Ug8AwqGUHO/view?usp=drive_link) · [GitHub](https://github.com/Yuliang-Liu/MultimodalOCR/blob/main/OCRBench/README.md) |
| TemplatedDocExtraction | [TemplatedDocExtraction](https://arxiv.org/abs/2609.15706v1) | arXiv 2026 | 合成支票生成器提供带扰动的图像与字段原文，可在固定留出集上核对姓名、金额等字段。 | `KIE`, `structured-output`, `recognition` | [构建与评测代码](https://github.com/manulife-ai/beyond-accuracy-vlm-emnlp2026) |
| CENTURIA | [CENTURIA](https://arxiv.org/abs/2608.30616v1) | arXiv 2026 | 专家核对陶器档案上的手写文字、文字框和字段，支持直接测试档案识别。 | `handwriting`, `historical`, `KIE` | [Zenodo](https://zenodo.org/records/24145080) · [GitHub](https://github.com/gissuvalentina/CENTURIA) |
| Sanskrit Manuscripts | [Iterative Sanskrit OCR Pipeline](https://arxiv.org/abs/2608.18696v1) | arXiv 2026 | 三份梵文写本提供 PAGE-XML 版面与转写标注，可独立检查多模态模型的手稿识别。 | `recognition`, `historical`, `handwriting` | [数据](https://github.com/flame-cai/gnn-synthetic-layout-historical/tree/circular-layout-attempt-2/dataset_release) · [GitHub](https://github.com/flame-cai/gnn-synthetic-layout-historical/) |
| MonkeyOCRv2 / MonkeyDoc v2 | [MonkeyOCRv2](https://arxiv.org/abs/2607.11562v1) | arXiv 2026 | 文档视觉编码器联合学习转写和图像重建，接入语言模型后直接解析页面。MonkeyDoc v2 提供多语种真实及合成图文对。 | `recognition`, `formula`, `structured-output` | [ModelScope](https://modelscope.cn/datasets/zenosai/MonkeyDocv2) |
| Armenian Reading Order | [Hybrid Armenian RO](https://arxiv.org/abs/2607.00596v1) | arXiv 2026 | 亚美尼亚文历史印刷页包含区域和阅读顺序标注，可独立评测端到端文档模型的顺序恢复。 | `historical`, `low-resource`, `script-diverse` | [GitHub](https://github.com/CVidalG/HYEpress-RO) |
| KOSMOS-2.5 / OCREval / MarkdownEval | [KOSMOS-2.5: A Multimodal Literate Model](https://arxiv.org/abs/2309.11419) | arXiv 2023 | 模型从图像生成带位置的文字或 Markdown。两个评测协议分别核对整页原文和文档结构。 | `recognition`, `dense-text`, `structured-output` | [GitHub](https://github.com/microsoft/unilm/tree/master/kosmos-2.5) |
| MonkeyOCR / MonkeyDoc | [MonkeyOCR: Document Parsing with a Structure-Recognition-Relation Triplet Paradigm](https://arxiv.org/abs/2506.05218) | arXiv 2025 | 连续剪枝得到可独立运行的识别 VLM，直接还原文字、公式和表格。MonkeyDoc 提供中英文文档标注。 | `recognition`, `layout`, `structured-output` | [ModelScope](https://www.modelscope.cn/datasets/zenosai/MonkeyDoc) |
| PaddleOCR-VL-1.5 / Real5-OmniDocBench | [PaddleOCR-VL-1.5: Towards a Multi-Task 0.9B VLM for Robust In-the-Wild Document Parsing](https://arxiv.org/abs/2601.21957) | arXiv 2026 | VLM 可直接输出文字和四边形框。Real5-OmniDocBench 用五种拍摄和扫描条件对照评测文档解析。 | `recognition`, `layout`, `table/chart`, `formula` | [HuggingFace](https://huggingface.co/datasets/PaddlePaddle/Real5-OmniDocBench) |
| mPLUG-DocOwl2 / MP-DocStruct1M | [mPLUG-DocOwl2: High-resolution Compressing for OCR-free Multi-page Document Understanding](https://aclanthology.org/2025.acl-long.291/) | ACL 2025 | 视觉压缩器支持指定页面的密集原文转写。MP-DocStruct1M 提供多页图像与独立的解析标注。 | `layout`, `multi-page`, `document-qa` | [HuggingFace](https://huggingface.co/datasets/mPLUG/MP-DocStruct1M/tree/main) |
| olmOCR 2 / olmOCR-mix-1025 | [olmOCR 2: Unit Test Rewards for Document OCR](https://huggingface.co/papers/2510.19817) | arXiv 2025 | 模型通过文字和版式单元测试学习整页转写，配套开放页面图像和转写训练集。 | `structured-output`, `formula`, `table`, `layout` | [HuggingFace](https://huggingface.co/datasets/allenai/olmOCR-mix-1025) |

[[⬆️ 返回目录](#contents)]

<a id="bench-script-diverse-historical-and-handwritten-ocr"></a>

### 基准 · ✍️ 脚本多样、历史与手写 OCR

| Benchmark | 论文 | Venue & Year | 亮点 | 标签 | 下载 |
|---|---|---|---|---|---|
| MoganOCR-TR / TurkishOCR-Bench 🆕 | [MoganOCR-TR / TurkishOCR-Bench](https://arxiv.org/abs/2612.41708v1) | arXiv 2026 | 土耳其语附标、手写和密集表格容易在页面缩放时丢失细节。MoganOCR-TR 微调 Qwen3.5-2B，在推理时提高分辨率，输出带表格和公式的 Markdown。TurkishOCR-Bench 逐页核验文字、数字和结构。 | `recognition`, `structured-output`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/moganai/TurkishOCR-Bench) |
| Sindhi-Jev 🆕 | [Sindhi-Jev](https://arxiv.org/abs/2612.41507v1) | arXiv 2026 | 信德语字母有时只差一个点，误读后仍可能拼成合法词。Sindhi-Jev 用母语者核对的词、行转写和逐字符错误标注检验点号识别。公开材料含转写和裁剪坐标，原扫描件需另行获取。 | `recognition`, `low-resource`, `script-diverse` | [GitHub](https://github.com/ArsalanKaleem/sindhi-JEV#the-real-test-set) |
| Augsburger Zechzettel 🆕 | [Augsburger Zechzettel](https://arxiv.org/abs/2612.38585v1) | arXiv 2026 | 16 世纪奥格斯堡手稿中的缩写、拼写和笔迹随书手变化。数据集将图像与逐行转写对齐，并标注书写和语言特征，便于分析模型换到新馆藏后容易读错哪些字。公开链接提供样例。 | `recognition`, `historical`, `handwriting` | [GitHub](https://github.com/zechzettel/sample_data) |
| OmniParseBench 🆕 | [OmniParseBench](https://arxiv.org/abs/2612.37952v1) | arXiv 2026 | 同一张表格换一种写法，内容可以完全不变。OmniParseBench 在多语种手写、旋转和退化页面上逐项核对文字、表格与版面，接受等价格式，同时保留对错读数字的检查。 | `recognition`, `layout`, `table` | [HuggingFace](https://huggingface.co/datasets/datalab-to/omni_parse_bench) |
| Word and Line Consistency 🆕 | [Word and Line Consistency](https://arxiv.org/abs/2612.43198v1) | arXiv 2026 | 模型单独抄一个手写词时能保留错拼，抄整行时却可能悄悄改正。作者在同一张图上比较两种转写，用正常拼写和同义提示作对照，再用学生手稿复核，量化读取范围对转写一致性的影响。 | `recognition`, `handwriting`, `synthetic-hard` | - |
| NusaDoc v3 Benchmark | [NusaDoc v3 Benchmark](https://arxiv.org/abs/2612.31735v1) | arXiv 2026 | NusaDoc 为手写表单等印尼语文档渲染图配上 JSON 标注。测试集分为清晰页面、带印章或倾斜的页面，以及模拟透视变形与阴影的手机拍摄图，分别核对字段、明细行和整条记录。 | `recognition`, `KIE`, `degraded` | [HuggingFace](https://huggingface.co/datasets/ridloabelian/nusadoc-v3-bench) · [GitHub](https://github.com/ridloabelian/nusabench) |
| CaRP | [CaRP](https://arxiv.org/abs/2612.31361v1) | arXiv 2026 | 文档解析器可能对误读的词给出高置信度。CaRP 先用人工复核的区域标注核对词和文本块，再检验置信度能否揭示错误。整份文档另行评测文字、版面、表格和公式还原。 | `recognition`, `layout`, `table` | - |
| Rosheta | [Rosheta](https://arxiv.org/abs/2612.11437v1) | arXiv 2026 | 埃及手写处方常混用阿拉伯语和英语。Rosheta 将图像与药师核验的字段配对，按规范化后的完全匹配评测可见商品名，区分漏读和错读。原图仅供非商业研究，须申请访问。 | `recognition`, `handwriting`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/youssefkhalil320/rosheta) · [GitHub](https://github.com/youssefkhalil320/Rosheta_benchmarking) |
| OBIVR / OBI-GCoT | [OBIVR / OBI-GCoT](https://arxiv.org/abs/2612.07018v1) | AAAI 2027 | 甲骨拓片中的字形细小，阅读顺序不一。OBI-GCoT 将字框、字类和专家标注的阅读顺序关联起来。OBIVR 先学习字符定位与识别，再利用阅读顺序监督进行区域排序和释读。 | `localization`, `recognition`, `historical` | - |
| OBS-VM / OracleVis | [OBS-VM / OracleVis](https://arxiv.org/abs/2612.01735v2) | AAAI 2026 | OracleVis 将甲骨文字形与对应汉字、实物参考图和经专家核验的象形解释配对。OBS-VM 先学习领域文本，再结合字形和实物图训练，提高了单字识别准确率。下载链接指向作者整理的原始数据。 | `recognition`, `historical`, `low-resource` | [Google Drive](https://drive.google.com/drive/folders/1bwEQnHB7kD37C-S5ALkBfq5Cks-yu34_?usp=sharing) |
| DiploMat | [DiploMat](https://arxiv.org/abs/2611.38852v1) | arXiv 2026 | 转写手写算式时，模型可能擅自把写错的数字改对。DiploMat 用真实笔迹组成仅一位数字不同的正误算式对，按各模型的数字混淆率估计偶然改对的次数，检验算术关系对忠实转写的影响。 | `recognition`, `handwriting`, `formula` | - |
| Tibetan OCR Evaluation | [Tibetan OCR Evaluation](https://arxiv.org/abs/2611.21303v1) | arXiv 2026 | 藏文标明音节边界，词与词之间却没有固定分隔符。该协议按页划分排印、木刻和手写行图，分别计算字符、音节和分词后的词错误率。配对检验揭示了不同指标何时会改变识别器的排名。 | `recognition`, `low-resource`, `handwriting` | - |
| ATHAAR | [ATHAAR](https://arxiv.org/abs/2611.08091v1) | arXiv 2026 | 中世纪阿拉伯科学手稿的书体、连写和数字记法因抄本而异。ATHAAR 对齐同一文本的多份抄本，按行标注图像与原文，评测视觉语言模型跨书体、章节和著作的转写能力。 | `recognition`, `handwriting`, `historical` | - |
| DocAtlas | [DocAtlas](https://arxiv.org/abs/2605.12623) | arXiv 2026 | 通过 DOCX 差分渲染和 LaTeX 合成获取文字与版面标注。用这些标注替代模型预测作为 DPO 正样本，提升了跨语言文档解析的准确率。基准涵盖 82 种语言和 9 项任务。 | `recognition`, `multilingual`, `low-resource` | [HuggingFace](https://huggingface.co/datasets/ahmedheakl/DocAtlas-Bench) |
| MDPBench | [MDPBench](https://arxiv.org/abs/2603.28130) | NeurIPS 2026 | 用 17 种语言的 3,400 张文档图像比较数字原页和实拍页面的解析效果，覆盖多种文字系统和低资源语言。评测分为公开集和私有集。 | `recognition`, `in-the-wild`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/Delores-Lin/MDPBench) |
| OmniDocBench | [OmniDocBench](https://arxiv.org/abs/2412.07626) | CVPR 2025 | 原版涵盖手写笔记、密排报纸等 9 类文档，标注 19 种版面类别和 15 种属性。可评测整页解析，也可按任务和属性分析错误。 | `recognition`, `layout`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/opendatalab/OmniDocBench) |
| BrailleBench | [BrailleBench](https://arxiv.org/abs/2610.36195v2) | arXiv 2026 | 生成器模拟盲文凸点、纸张纹理和拍摄退化。用合成数据训练后，模型在实拍图上的转写更准。基准用 259 张照片分别评测英语全写和缩写盲文。 | `recognition`, `script-diverse`, `in-the-wild` | [GitHub](https://github.com/Kartik0806/BrailleBench/tree/main/real-braille-images) |
| ExpertHTR | [ExpertHTR](https://arxiv.org/abs/2609.12705v1) | arXiv 2026 | 用稀疏混合专家模型联合学习整页转写、行数统计、短语定位和指定行段转写。数据集统一了页、区域和行的标注，需申请访问，发布版不含 HWDB/CASIA。 | `recognition`, `handwriting`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/DAIR-Group/ExpertHTR-Dataset) |
| Nayana OCR | [Nayana OCR](https://aclanthology.org/2025.lm4uc-1.11/) | LM4UC 2025 | 按版面合成页面，用 LoRA 适配视觉语言模型，在十种印度语言上评测 OCR。配套多语种语料提供页面图像、区域框和对应文字。 | `recognition`, `multilingual`, `low-resource` | [HuggingFace](https://huggingface.co/datasets/Cognitive-Lab/NayanaOCR_Corpus_2025) |
| Uni-MuMER | [Uni-MuMER](https://huggingface.co/papers/2505.23566) | arXiv 2025 | 用多任务微调将手写公式转写为 LaTeX。训练集在已有公式图像上补充表达式树、错误定位和纠错标注。 | `handwriting`, `formula`, `structured-output` | [HuggingFace](https://huggingface.co/datasets/phxember/Uni-MuMER-Data) |
| QARI-OCR | [QARI-OCR](https://arxiv.org/abs/2506.02295) | arXiv 2025 | 分阶段微调 Qwen2-VL，识别印刷、手写和带附标的阿拉伯文。v0.3 训练集提供图像链接、保留附标和排版的转写及数据来源。 | `recognition`, `multilingual`, `low-resource` | [HuggingFace](https://huggingface.co/datasets/NAMAA-Space/QariOCR-v0.3-markdown-mixed-dataset) |
| Synth-JDoc | [Synth-JDoc](https://arxiv.org/abs/2608.28248v1) | arXiv 2026 | Synth-JDoc 将日文排成横排或竖排多栏页面，按段落插入配图和图注，生成带转写标注的训练集。对照实验在真实竖排文档上验证了配图和图注对 VLM 识别的作用。 | `recognition`, `layout`, `script-diverse` | [HuggingFace](https://huggingface.co/datasets/llm-jp/Synth-JDoc) |
| Nuqta OCR | [Nuqta OCR](https://arxiv.org/abs/2612.03484v1) | arXiv 2026 | 模型学习照图转写阿拉伯语附标，通过对照样本减少漏标和臆造。评测保留原始附标，分别统计命中、漏写和多写。 | `recognition`, `script-diverse`, `structured-output` | [GitHub](https://github.com/SalahAlHaismawi/nuqta-ocr) |
| WSP-VLM | [WSP-VLM](https://arxiv.org/abs/2611.39858v1) | arXiv 2026 | 阿拉伯语文档、表格和手写转写数据可用于独立评测 VLM。公开划分区分调试样本与保留测试样本，可逐任务核对文字识别结果。 | `recognition`, `handwriting`, `table` | [HuggingFace](https://huggingface.co/collections/Misraj/wsp) · [GitHub](https://github.com/misraj-ai/wsp-vlm) |
| ArEssays | [ArEssays](https://arxiv.org/abs/2611.32211v1) | arXiv 2026 | 阿拉伯语学生手写作文配有原样转写和语言修订两套标注。原样转写分项可单独衡量模型对真实笔迹和错字的识别能力。 | `recognition`, `handwriting`, `script-diverse` | - |
| Escriba-OCR | [Escriba-OCR](https://arxiv.org/abs/2611.29874v1) | arXiv 2026 | 模型混合学习整页、段落和行图，保留葡语手写作文里的错拼和增删标记。配套评测区分漏抄、擅自纠正和凭空添加的错误。 | `recognition`, `handwriting`, `layout` | [GitHub](https://github.com/tardellirs/escriba-ocr) |
| Mabillon | [Mabillon](https://arxiv.org/abs/2612.11774v1) | arXiv 2026 | 同一 VLM 自行选择区域放大、重读并修订手稿转写。Mabillon-eval 的人工核对转写集和评分程序可向作者申请。 | `historical`, `handwriting`, `recognition` | [GitHub](https://github.com/Paullllllllllllllllll/Mabillon) |
| Urdu Nastaliq VLM Benchmark | [Urdu Nastaliq VLM Benchmark](https://arxiv.org/abs/2611.01635v1) | arXiv 2026 | 从 UNHD 手写行图中控制句子和书写者重复，采用固定提示并保留附加符号，评测乌尔都语逐行转写。 | `handwriting`, `script-diverse`, `recognition` | - |
| inkGround | [inkGround](https://arxiv.org/abs/2610.38720v1) | arXiv 2026 | 给定目标词，模型在整页手写照片中定位并描出连笔笔画。基准用轨迹距离和点集距离比对经人工核验的参考笔迹，另在真实记录的书写轨迹上复核。 | `localization`, `handwriting`, `in-the-wild` | - |
| DDVR-Net | [DDVR-Net](https://arxiv.org/abs/2610.16956v1) | ACM MM 2026 | 在整页图像和给定字框上分离字形与损伤特征，按字符可见性调节上下文补全。配套基准为藏文、蒙古文和维吾尔文历史文档标注字符、位置和损伤类型。 | `recognition`, `historical`, `degraded` | - |
| NA-GOT / HANS | [NA-GOT / HANS](https://arxiv.org/abs/2610.12363v1) | arXiv 2026 | HANS 保留手写解题过程的分行，标注涂改区域并从参考转写中剔除已删内容。NA-GOT 通过视觉特征门控和注意力校正抑制涂改干扰，按原文还原文字和公式。 | `recognition`, `handwriting`, `formula` | - |
| Erlangen | [Erlangen](https://arxiv.org/abs/2610.11818v1) | arXiv 2026 | 馆藏手稿图像配有人工核对的逐字段转写和固定数据划分，可单独评测原文与结构化字段。 | `historical`, `handwriting`, `structured-output` | [Zenodo](https://zenodo.org/records/20668191) · [GitHub](https://github.com/uddipan77/Analysis-of-Lightweight-Vision-Language-Models-for-Document-OCR-and-Structured-Output-Generation) |
| Entity-Aware OCR Evaluation | [Entity-Aware OCR Evaluation](https://arxiv.org/abs/2610.33004v3) | arXiv 2026 | 在乌拉圭历史档案的转写中标出人名、日期、编号等片段，用实体字符错误率和不同编辑距离下的覆盖率衡量 OCR 对这些原文的保留程度。 | `recognition`, `historical`, `degraded` | [图像和转写](https://github.com/camilomarino/ocr_berrutti_dataset) |
| PolyOCR-Venus / OCRBench v2.1 | [PolyOCR-Venus / OCRBench v2.1](https://arxiv.org/abs/2609.37712v1) | arXiv 2026 | PolyOCR-Venus 根据教师可靠性和相对学生的优势调节蒸馏权重，直接定位文字并转写整页。OCRBench v2.1 修订参考标注和评分方法，单独评测文字、公式与文档还原。 | `recognition`, `localization`, `layout` | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus/blob/main/evaluation/ocrbench_v2/data/ocrbench_v21.tsv) |
| Ancient-Bench | [Ancient-Bench](https://arxiv.org/abs/2608.27169v1) | arXiv 2026 | 中文古器物文字识别缺乏跨年代、跨介质、跨字形的综合基准。Ancient-Bench 发布 2700 图,覆盖 3000 年、9 类器物、7 种古文字,并定义符号/字符/解析三类标注规范。评测 VLM 与 OCR 专用模型显示任务远未解决,最优 F1 仅 57.86%。 | `recognition`, `historical`, `script-diverse` | [HuggingFace](https://huggingface.co/datasets/hiuyi/Ancient-Bench) · [GitHub](https://github.com/SCUT-DLVCLab/Ancient_Bench) |
| WildHandBench | [WildHandBench](https://arxiv.org/abs/2608.22959v1) | arXiv 2026 | 印刷文档 OCR 已超 96%,但手写文本仍被忽视。WildHandBench 收集 500 份手写文档,覆盖 4 语言、3 结构(正文/表格/公式)与 9 类真实场景,并提出 PDE 指标。18 个 MLLM 最佳仅 71.85%,人类 77.09%;模型错误 63-91% 为先验驱动。 | `recognition`, `handwriting`, `degraded` | - |
| OmniHandwritingOCR | [OmniHandwritingOCR](https://arxiv.org/abs/2608.18586v1) | arXiv 2026 | MLLM 在真实手写 OCR 上的能力长期缺考,旧基准偏向印刷体或单行。作者整合 7.76 万标注图,覆盖英中文本与单/多行公式并按结构复杂度分层,以五种统一指标评测 13 个系统,揭示多行公式性能骤降与幻觉式纠正等失效模式。 | `recognition`, `handwriting`, `formula` | [HuggingFace](https://huggingface.co/datasets/gzn020619/OmniHandwritingOCR) |
| HunyuanOCR-1.5 / CHAOS-Bench | [HunyuanOCR-1.5](https://arxiv.org/abs/2607.04884v3) | arXiv 2026 | DFlash 加速密集文档的文字解码。CHAOS-Bench 独立评测困难页面的文字和结构还原。 | `recognition`, `structured-output`, `multilingual` | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanOCR/tree/main/benchmarks/CHAOS-Bench) |
| Interpres | [Interpres](https://arxiv.org/abs/2607.03836v1) | arXiv 2026 | 中世纪拉丁手稿行图与原文逐行对齐，字符错误率可独立衡量缩写及退化笔迹的转写。 | `historical`, `translation`, `low-resource` | [HuggingFace](https://huggingface.co/datasets/wnkh/IPC) |
| MORE | [MORE](https://arxiv.org/abs/2607.02956v1) | arXiv 2026 | 现有文档解析基准偏重英文与中文,长尾语言成为评测盲区。作者发布 MORE:覆盖 149 种语言、1,288 页真实文档,带文本/公式/表格/代码/目录/阅读顺序结构标注。对主流 VLM 与专用 OCR 模型的基线评测揭示长尾语言与结构化解析的薄弱环节。 | `multilingual`, `low-resource`, `script-diverse` | [HuggingFace](https://huggingface.co/datasets/zimoqingfeng/MORE) · [GitHub](https://github.com/zimoqingfeng/MORE) |
| sinhala-ocr-lk-acts-1010 | [sinhala-ocr-lk-acts-1010](https://arxiv.org/abs/2606.29378v1) | MERCon 2026 | 僧伽罗语页面级 OCR 此前无真实数据集。作者发布 sinhala-ocr-lk-acts-1010(1010 页,跨 1981-2019),用 QLoRA 微调 DeepSeek-OCR、LightOnOCR-2-1B;LightOnOCR-2-1B 达 CER 1.05%,优于 Surya、Tesseract v5 与 Google Document AI。 | `recognition`, `low-resource`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/avishadilhara/sinhala-ocr-lk-acts-1010) · [GitHub](https://github.com/avishadilhara/Cross-Temporal-Sinhala-OCR) |
| Devanagari OCR-VLM Bench | [Devanagari OCR-VLM Bench](https://arxiv.org/abs/2606.29213v1) | arXiv 2026 | OCR-VLM 在印度系文字上的表现缺乏刻画。作者对 10 个系统(经典、开放 VLM、专用 OCR-VLM、前沿闭源)在印地语四种退化与 300 张真实扫描上做基准,并做 ByT5 后校正;真实扫描拉开 76 点差距,英文 OCR 强不代表印地语强。 | `recognition`, `script-diverse`, `degraded` | [构建与评测代码](https://github.com/Aditya-PS-05/devanagari-ocr-benchmark) |
| KhatianDoc | [KhatianDoc](https://arxiv.org/abs/2609.03597v1) | arXiv 2026 | 孟加拉语手写地契中的特殊数字和分数符号有独立识别标注，可单独核验原始符号。 | `recognition`, `low-resource`, `handwriting` | [HuggingFace](https://huggingface.co/datasets/RaiyanKhaan/KhatianDoc) |
| BanglaWild | [BanglaWild](https://arxiv.org/abs/2608.03884v1) | arXiv 2026 | 提出 BanglaWild,2535 张真实场景孟加拉语文字基准;评测 15 个 VLM 与 3 个 OCR 系统,给出 15 类错误分类。 | `recognition`, `scene-text`, `in-the-wild` | - |
| AncientDoc | [Benchmarking Vision-Language Models on Chinese Ancient Documents: From OCR to Knowledge Reasoning](https://arxiv.org/abs/2509.09731) | arXiv 2025 | 中文古籍文档 benchmark，覆盖页面级 OCR、翻译、知识 QA 和推理 QA。 | `recognition`, `historical`, `script-diverse`, `reasoning`, `translation` | [HuggingFace](https://huggingface.co/datasets/ByteDance/AncientDoc) |
| BABMLLM | [BABMLLM: Benchmarking the Ancient Books Capability of MLLMs](https://www.nature.com/articles/s40494-025-01897-3) | npj Heritage Science 2025 | 评估 MLLM 对印刷和手写古籍的多模态处理能力。 | `recognition`, `historical`, `handwriting`, `reasoning` | [评测代码与样例](https://github.com/zhudongmei123/BABMLLM/tree/main/BABMLLM) |
| CC-OCR | [CC-OCR: A Comprehensive and Challenging OCR Benchmark for Evaluating Large Multimodal Models in Literacy](https://arxiv.org/abs/2412.02210) | ICCV 2025 | 四个赛道覆盖多场景阅读、多语种阅读、文档解析和 KIE。 | `recognition`, `multilingual`, `layout`, `KIE` | [HuggingFace](https://huggingface.co/datasets/wulipc/CC-OCR) |
| Chronicles-OCR | [Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters](https://arxiv.org/abs/2605.11960) | arXiv 2026 | 覆盖七类汉字形态演化的跨时间 benchmark，评估 spotting、古文字识别、解析和脚本分类。 | `recognition`, `historical`, `script-diverse`, `localization` | [HuggingFace](https://huggingface.co/datasets/VirtualLUO/Chronicles-OCR) · [GitHub](https://github.com/VirtualLUOUCAS/Chronicles-OCR) |
| GlotOCR Bench | [GlotOCR Bench: OCR Models Still Struggle Beyond a Handful of Unicode Scripts](https://arxiv.org/abs/2604.12978) | arXiv 2026 | 跨 100+ Unicode 脚本的 OCR 泛化 benchmark，包含干净和退化渲染文本。 | `recognition`, `multilingual`, `script-diverse`, `degraded` | [HuggingFace](https://huggingface.co/datasets/cis-lmu/glotocr-bench) |
| IndicVisionBench | [IndicVisionBench: Benchmarking Cultural and Multilingual Understanding in VLMs](https://arxiv.org/abs/2511.04727) | ICLR 2026 | 面向印度语言的 Indic 脚本 OCR、多模态翻译和 VQA。 | `recognition`, `multilingual`, `translation`, `document-qa` | [HuggingFace](https://huggingface.co/datasets/krutrim-ai-labs/IndicVisionBench) |
| KITAB-Bench | [KITAB-Bench: A Comprehensive Multi-Domain Benchmark for Arabic OCR and Document Understanding](https://arxiv.org/abs/2502.14949) | ACL Findings 2025 | 阿拉伯语 OCR/文档 benchmark，覆盖版面、行识别、表格、图表和 PDF-to-Markdown。 | `recognition`, `multilingual`, `layout`, `structured-output`, `table/chart` | [HuggingFace](https://huggingface.co/kitab-bench) |
| KazakhOCR | [KazakhOCR: A Synthetic Benchmark for Evaluating Multimodal Models in Low-Resource Kazakh Script OCR](https://huggingface.co/papers/2603.13238) | ACL AbjadNLP 2026 | 合成哈萨克文字 OCR，覆盖字体、颜色、噪声、模糊和旋转变化。 | `recognition`, `multilingual`, `low-resource`, `synthetic-hard`, `degraded` | [HuggingFace](https://huggingface.co/datasets/henrygagnier/kazakh-ocr) |
| OBI-Bench | [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](https://arxiv.org/abs/2412.01175) | ICLR 2025 | 综合性甲骨文 benchmark，覆盖识别、缀合、分类、检索和释读。 | `recognition`, `historical`, `script-diverse`, `reasoning` | [GitHub](https://github.com/zijianchen98/OBI-Bench) |
| OCRBench v2 | [OCRBench v2: An Improved Benchmark for Evaluating Large Multimodal Models on Visual Text Localization and Reasoning](https://arxiv.org/abs/2501.00321) | NeurIPS D&B 2025 | 双语 benchmark，包含 31 个场景，评估识别、定位、版面感知和 OCR 推理。 | `recognition`, `localization`, `layout`, `reasoning` | [Google Drive](https://drive.google.com/file/d/1Hk1TMu--7nr5vJ7iaNwMQZ_Iw9W_KI3C/view?usp=sharing) · [GitHub](https://github.com/Yuliang-Liu/MultimodalOCR/blob/main/OCRBench_v2/README.md) |
| OCRBench | [OCRBench: On the Hidden Mystery of OCR in Large Multimodal Models](https://arxiv.org/abs/2305.07895) | arXiv 2023 | 面向 MLLM 的 OCR 评测，覆盖场景文本、文档 VQA、KIE 和手写数学。 | `recognition`, `document-qa`, `KIE`, `formula`, `handwriting` | [图像](https://drive.google.com/file/d/1a3VRJx3V3SdOmPr7499Ky0Ug8AwqGUHO/view?usp=drive_link) · [GitHub](https://github.com/Yuliang-Liu/MultimodalOCR/blob/main/OCRBench/README.md) |
| PsOCR | [PsOCR: Benchmarking Large Multimodal Models for Optical Character Recognition in Low-resource Pashto Language](https://arxiv.org/abs/2505.10055) | arXiv 2025 | 面向低资源普什图语、波斯-阿拉伯文字识别的合成 OCR 数据集与 benchmark。 | `recognition`, `multilingual`, `low-resource`, `script-diverse` | [HuggingFace](https://huggingface.co/datasets/zirak-ai/PashtoOCR) |
| ThaiOCRBench | [ThaiOCRBench: A Task-Diverse Benchmark for Vision-Language Understanding in Thai](https://arxiv.org/abs/2511.04479) | IJCNLP-AACL 2025 | 泰语富文本 VLM benchmark，包含细粒度识别和手写内容抽取。 | `recognition`, `multilingual`, `handwriting`, `text-rich-vqa` | [HuggingFace](https://huggingface.co/datasets/typhoon-ai/ThaiOCRBench) |
| CENTURIA | [CENTURIA](https://arxiv.org/abs/2608.30616v1) | arXiv 2026 | 专家核对陶器档案上的手写文字、文字框和字段，支持直接测试档案识别。 | `handwriting`, `historical`, `KIE` | [Zenodo](https://zenodo.org/records/24145080) · [GitHub](https://github.com/gissuvalentina/CENTURIA) |
| Sanskrit Manuscripts | [Iterative Sanskrit OCR Pipeline](https://arxiv.org/abs/2608.18696v1) | arXiv 2026 | 三份梵文写本提供 PAGE-XML 版面与转写标注，可独立检查多模态模型的手稿识别。 | `recognition`, `historical`, `handwriting` | [数据](https://github.com/flame-cai/gnn-synthetic-layout-historical/tree/circular-layout-attempt-2/dataset_release) · [GitHub](https://github.com/flame-cai/gnn-synthetic-layout-historical/) |
| Armenian Reading Order | [Hybrid Armenian RO](https://arxiv.org/abs/2607.00596v1) | arXiv 2026 | 亚美尼亚文历史印刷页包含区域和阅读顺序标注，可独立评测端到端文档模型的顺序恢复。 | `historical`, `low-resource`, `script-diverse` | [GitHub](https://github.com/CVidalG/HYEpress-RO) |
| Baseer / Misraj-DocOCR | [Baseer: An Arabic Vision-Language Model for Document-to-Markdown OCR](https://arxiv.org/abs/2509.18174) | arXiv 2025 | Baseer 将阿拉伯语页面还原为 Markdown。Misraj-DocOCR 提供由专家核对的文档识别基准。 | `recognition`, `multilingual`, `structured-output`, `layout` | [HuggingFace](https://huggingface.co/datasets/Misraj/Misraj-DocOCR) |
| CHURRO / Churro-DS | [CHURRO: Making History Readable with an Open-Weight Large Vision-Language Model for High-Accuracy, Low-Cost Historical Text Recognition](https://arxiv.org/abs/2509.19768) | EMNLP 2025 | 模型直接转写历史印刷页和手稿，Churro-DS 提供跨语言、跨时期的页面图像与原文。 | `recognition`, `historical`, `handwriting`, `multilingual` | [HuggingFace](https://huggingface.co/datasets/stanford-oval/churro-dataset) |
| CalliBench | [CalliReader: Contextualizing Chinese Calligraphy via Embedding-Aligned Vision-Language Model](https://arxiv.org/abs/2503.06472) | ICCV 2025 | 中文书法整页图像配有转写标注，可独立检验行列顺序与字形识别。 | `recognition`, `historical`, `script-diverse`, `reasoning` | [HuggingFace](https://huggingface.co/datasets/gtang666/CalliBench) · [GitHub](https://github.com/LoYuXr/CalliReader) |
| CalligraphicOCR | [CalligraphicOCR: Towards End-to-End Chinese Calligraphy Recognition with Large Multimodal Model](https://aclanthology.org/2025.emnlp-main.245/) | EMNLP 2025 | 通过字体和图像增强训练 VLM 直接转写书法。配套图文数据用于评测独立识别器，另有移除外部校正器的消融。 | `recognition`, `historical`, `script-diverse` | [GitHub](https://github.com/HoraceXIaoyiBao/COCR-EMNLP2025) |

[[⬆️ 返回目录](#contents)]

<a id="bench-synthetic-hidden-and-adversarial-hard-ocr"></a>

### 基准 · 🧪 人为构造与对抗性文字识别

| Benchmark | 论文 | Venue & Year | 亮点 | 标签 | 下载 |
|---|---|---|---|---|---|
| SealBench 🆕 | [SealBench](https://arxiv.org/abs/2612.44173v1) | arXiv 2026 | 印章上的弧排、双环和叠印会打乱文字顺序，磨损又会遮住笔画。SealBench 按印章版式和退化程度分组，用机构名完全匹配率和字符错误率检验模型能否完整抄出印文。 | `recognition`, `synthetic-hard`, `degraded` | - |
| GenRead-CN | [GenRead-CN](https://arxiv.org/abs/2612.32301v1) | arXiv 2026 | 生成海报中的汉字常有笔画扭曲或部件粘连，读者仍能辨认。GenRead-CN 将局部图与完整海报、文字框及人工转写配对。整图上下文有助于自由转写，却可能干扰形近字辨别。 | `recognition`, `synthetic-hard`, `dense-text` | - |
| Squint OPSD / SquintBench / SquintCtrl | [Squint OPSD / SquintBench / SquintCtrl](https://arxiv.org/abs/2610.13465v2) | arXiv 2026 | 模型容易漏读隐藏在图像整体轮廓中的文字。Squint OPSD 让教师借助缩略图和真值转写指导学生，推理时学生只看原图。下载链接提供合成对照集 SquintCtrl，真实图像基准 SquintBench 需另行申请。 | `recognition`, `hidden/adversarial`, `synthetic-hard` | [Download](https://anonymous-hf.com/a/jci2bjb3m7x2/) |
| DecoyBench | [DecoyBench](https://arxiv.org/abs/2609.31403v1) | DocInsights 2026 | 同一张图用清晰轮廓和柔和阴影叠印两段不同的文字。DecoyBench 在两种分辨率下分别核对每层转写，检验模型是否漏读其中一层。 | `recognition`, `hidden/adversarial`, `synthetic-hard` | [GitHub](https://github.com/yesdopepe/DecoyBench#dataset) · [GitHub](https://github.com/yesdopepe/DecoyBench) |
| AdvSpot | [ArmorOCR](https://arxiv.org/abs/2608.20122v2) | ICLR 2027 | AdvSpot 包含 383 张图像和 389 组带区域标注的问答对，覆盖 5 大类、13 种对抗文字类型。评测指标包括回答准确率、平均定位 IoU 和 Joint@0.5（回答正确且定位 IoU ≥ 0.5 的样本占比）。 | `recognition`, `localization`, `hidden/adversarial` | [HuggingFace](https://huggingface.co/datasets/inclusionAI/advspot-public) |
| SemVink / HC-Bench | [SemVink](https://arxiv.org/abs/2506.02803) | [EMNLP 2025](https://aclanthology.org/2025.emnlp-main.1381/) | SemVink 通过调整输入尺度帮助 VLM 读出错觉图像中的隐藏文字。HC-Bench 的文字子集可单独评测识别效果。 | `hidden/adversarial`, `synthetic-hard`, `recognition` | [HuggingFace](https://huggingface.co/datasets/JohnnyZeppelin/HC-Bench) |
| AdvOCR | [VACoT: Rethinking Visual Data Augmentation with VLMs](https://arxiv.org/abs/2512.02361) | arXiv 2025 | 对抗 OCR benchmark，配合推理时视觉增强方法。 | `recognition`, `hidden/adversarial`, `synthetic-hard` | [HuggingFace](https://huggingface.co/datasets/SincereX/AdvOCR) |
| SupGRPO / ATS | [SupGRPO](https://arxiv.org/abs/2609.07081v1) | arXiv 2026 | 坐标词元匹配监督与强化学习联合训练艺术字定位和识别。ATS 单独评测文字框与原文。 | `recognition`, `localization`, `scene-text` | [GitHub](https://github.com/Psycho-9/SupGRPO) |
| SmuggleBench | [SmuggleBench](https://arxiv.org/abs/2604.06950) | arXiv 2026 | 人工转写与图中文字配对，独立的文本读出率检验模型在隐藏或扭曲文字下的识别表现。 | `hidden/adversarial`, `recognition`, `reasoning` | [HuggingFace](https://huggingface.co/datasets/zhihengli-casia/smugglebench/tree/main) · [GitHub](https://github.com/zhihengli-casia/smugglebench) |

[[⬆️ 返回目录](#contents)]

---

<a id="research-papers"></a>
<a id="methods"></a>

## 🚀 研究论文

<a id="degraded-and-in-the-wild-ocr"></a>

### 🌍 退化与真实世界 OCR

| 方法/系统 | 论文 | Venue & Year | 亮点 | 标签 | 代码 |
|---|---|---|---|---|---|
| BrailleBench | [BrailleBench](https://arxiv.org/abs/2610.36195v2) | arXiv 2026 | 生成器模拟盲文凸点、纸张纹理和拍摄退化。用合成数据训练后，模型在实拍图上的转写更准。基准用 259 张照片分别评测英语全写和缩写盲文。 | `recognition`, `script-diverse`, `in-the-wild` | [GitHub](https://github.com/Kartik0806/BrailleBench) |
| Ocean-OCR | [Ocean-OCR](https://arxiv.org/abs/2501.15558) | arXiv 2025 | 30 亿参数的视觉语言模型用原生分辨率编码图像。配套评测覆盖中英文密集文档、场景文字和手写文本，提供图像、转写标注和评分脚本。 | `recognition`, `scene-text`, `handwriting` | [GitHub](https://github.com/guoxy25/Ocean-OCR) |
| PaddleOCR-VL-1.8 | [PaddleOCR-VL-1.8](https://arxiv.org/abs/2612.04209v1) | arXiv 2026 | 独立运行的 VLM 直接定位图中文字并转写行图。错例挖掘、多模型校标和定向合成改善长尾字符识别。 | `recognition`, `localization`, `in-the-wild` | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) |
| SAVIOR | [SAVIOR](https://arxiv.org/abs/2611.27319v1) | WACVW 2026 | SAVIOR 按小字、竖排和退化扫描等识别失败类型筛选金融文档，适配 Qwen2.5-VL。SAVIOR-Bench 用 PaIRS 检查词间相对位置，公开版含 509 份文档图像，标注需另申请。 | `recognition`, `degraded`, `layout` | - |
| Hawkeye | [Hawkeye](https://arxiv.org/abs/2610.41254v1) | arXiv 2026 | Hawkeye 用模糊视频帧和词袋 F1 奖励训练 Qwen3-VL 转写小字。BSTRB 将同一物体在不同距离拍摄的图像与转写配对，验证集和测试集由人工核对，数据需申请访问。 | `recognition`, `degraded`, `scene-text` | [GitHub](https://github.com/byron123t/hawkeye) |
| Youtu-Parsing-Omni | [Youtu-Parsing-Omni](https://arxiv.org/abs/2610.39301v1) | arXiv 2026 | 用共享编码器和统一输出格式从文档图像还原文字、阅读顺序、公式和表格。自蒸馏训练为内容词元和结构标记分别设置监督信号。 | `recognition`, `structured-output`, `table/chart` | [GitHub](https://github.com/TencentCloudADP/youtu-parsing) |
| OvisOCR3 | [OvisOCR3](https://arxiv.org/abs/2610.33066v1) | arXiv 2026 | 通过多教师蒸馏训练统一的文档解析器，识别不同语种和拍摄条件下的文字与表格。解析器结合相邻页图和自身的单页输出，逐次拼接跨页表格。 | `recognition`, `table`, `multi-page` | [HuggingFace](https://huggingface.co/ATH-MaaS/OvisOCR3/blob/main/document_crosspage.py) |
| P2TPO | [P2TPO](https://arxiv.org/abs/2610.21979v1) | arXiv 2026 | 将整页输出与参考文本、公式和表格逐块对齐，在页级奖励总量不变的前提下，把反馈分配到对应词元。出现漏读时，将反馈分配给缺失片段边界的词元。 | `recognition`, `structured-output`, `layout` | - |
| DDVR-Net | [DDVR-Net](https://arxiv.org/abs/2610.16956v1) | ACM MM 2026 | 在整页图像和给定字框上分离字形与损伤特征，按字符可见性调节上下文补全。配套基准为藏文、蒙古文和维吾尔文历史文档标注字符、位置和损伤类型。 | `recognition`, `historical`, `degraded` | - |
| NA-GOT / HANS | [NA-GOT / HANS](https://arxiv.org/abs/2610.12363v1) | arXiv 2026 | HANS 保留手写解题过程的分行，标注涂改区域并从参考转写中剔除已删内容。NA-GOT 通过视觉特征门控和注意力校正抑制涂改干扰，按原文还原文字和公式。 | `recognition`, `handwriting`, `formula` | - |
| SP-DocReader (OCR-free variant) | [SP-DocReader (OCR-free variant)](https://arxiv.org/abs/2610.11148v1) | arXiv 2026 | 无外部 OCR 的变体直接从文档图像转写整页。自博弈训练将上一轮转写与参考文本对齐，针对不匹配的词元进行对比学习，并加强对正确词元的监督。 | `recognition`, `degraded`, `multilingual` | - |
| PolyOCR-Venus / OCRBench v2.1 | [PolyOCR-Venus / OCRBench v2.1](https://arxiv.org/abs/2609.37712v1) | arXiv 2026 | PolyOCR-Venus 根据教师可靠性和相对学生的优势调节蒸馏权重，直接定位文字并转写整页。OCRBench v2.1 修订参考标注和评分方法，单独评测文字、公式与文档还原。 | `recognition`, `localization`, `layout` | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus) |
| Failure-Conditioned Decomposition Repair | [Failure-Conditioned Decomposition Repair](https://arxiv.org/abs/2609.23592v1) | arXiv 2026 | 密集文档可能让整页解码耗尽输出预算。模型根据终止状态和输出长度筛出可疑页面，沿空白切分后用同一模型重读并按阅读顺序合并。 | `recognition`, `dense-text`, `layout` | - |
| SPaTS | [SPaTS](https://arxiv.org/abs/2607.27902v2) | arXiv 2026 | 多 patch 视觉 token grounding 在密集/小文本场景引入噪声与定位歧义。SPaTS 用单锚点视觉 token 路由每个文本实例,配合 RL 优化的 token 选择、方向嵌入对齐与 patch 增强解码,超越前沿闭源与 OCR MLLM。 | `localization`, `recognition`, `scene-text` | [GitHub](https://github.com/eeNickTang/SPaTS) |
| Jina-OCR-v1 | [Jina-OCR-v1](https://arxiv.org/abs/2609.03181v1) | arXiv 2026 | 端到端文档解析 VLM 在低端 GPU 上推理代价高,公式与表格结构奖励覆盖不足。Jina-OCR-v1 在 DeepSeek-OCR 压缩视觉编码器与 3B MoE 解码器上加入复用的 FastMTP 投机解码头,并结合 SFT 与基于公式/表格稠密可验证奖励的 GRPO 后训练。模型在主流解析榜单匹敌更大系统,同时在低端 GPU 保持高吞吐。 | `recognition`, `structured-output`, `table` | [HuggingFace](https://huggingface.co/jinaai/jina-ocr-v1/blob/main/example.py) |
| NaviDC-OCR | [NaviDC-OCR](https://arxiv.org/abs/2608.12898v1) | arXiv 2026 | 独立提示驱动同一 VLM 输出文档区域框、原文与结构，适用于电子页面和拍摄文档。 | `structured-output`, `layout`, `table` | [GitHub](https://github.com/caipeng328/NaviDC-OCR) |

[[⬆️ 返回目录](#contents)]

<a id="complex-document-and-structured-ocr"></a>

### 📄 复杂文档与结构化 OCR

| 方法/系统 | 论文 | Venue & Year | 亮点 | 标签 | 代码 |
|---|---|---|---|---|---|
| MoganOCR-TR / TurkishOCR-Bench 🆕 | [MoganOCR-TR / TurkishOCR-Bench](https://arxiv.org/abs/2612.41708v1) | arXiv 2026 | 土耳其语附标、手写和密集表格容易在页面缩放时丢失细节。MoganOCR-TR 微调 Qwen3.5-2B，在推理时提高分辨率，输出带表格和公式的 Markdown。TurkishOCR-Bench 逐页核验文字、数字和结构。 | `recognition`, `structured-output`, `handwriting` | [HuggingFace](https://huggingface.co/moganai/MoganOCR-TR#usage) |
| Inthanon OCR 🆕 | [Inthanon OCR](https://arxiv.org/abs/2612.39360v1) | arXiv 2026 | 同一张泰文页面既可能要求整页解析，也可能只需抄录圈出的手写答案。Inthanon OCR 在 OvisOCR3 上分别微调再平均权重，并用强化学习改进手写与指定区域转写。外部整页评测中相对底座的提升尚不显著。 | `recognition`, `handwriting`, `structured-output` | [HuggingFace](https://huggingface.co/Mahasamut-Lab/inthanon-ocr-th#usage) |
| BlackHoleMerge | [BlackHoleMerge](https://arxiv.org/abs/2612.33950v1) | AAAI 2027 | 高分辨率文档的空白区域会占用大量视觉词元。BlackHoleMerge 在视觉编码器内用注意力键向量的范数估计内容密度，合并稀疏区域并保留密集文字。最后再训练投影层和解码器，减少表格与公式结构损失。 | `recognition`, `high-resolution`, `dense-text` | - |
| DARL | [DARL](https://arxiv.org/abs/2612.30164v1) | ECCV 2026 | 复杂文档转成标记文本时，逐词元解码耗时较长。DARL 保留已验证的自回归前缀，在滑动窗口内用离散扩散并行预测后续内容。训练同时奖励当前匹配与后续预测，兼顾解码速度和结构还原。 | `recognition`, `structured-output`, `layout` | [GitHub](https://github.com/SCUT-DLVCLab/DARL) |
| OBIVR / OBI-GCoT | [OBIVR / OBI-GCoT](https://arxiv.org/abs/2612.07018v1) | AAAI 2027 | 甲骨拓片中的字形细小，阅读顺序不一。OBI-GCoT 将字框、字类和专家标注的阅读顺序关联起来。OBIVR 先学习字符定位与识别，再利用阅读顺序监督进行区域排序和释读。 | `localization`, `recognition`, `historical` | - |
| TabletVLM | [TabletVLM](https://arxiv.org/abs/2611.35339v1) | arXiv 2026 | 楔形文字泥板常缺少完整的字框标注。TabletVLM 先学习单字识别和文本序列，再从合成行、合成板面过渡到真实板面。模型按阅读顺序转写整面泥板，并可通过交叉注意力检查字形与图像区域的对应关系。 | `recognition`, `historical`, `layout` | - |
| Confidence-Gated Bengali Land Records | [Confidence-Gated Bengali Land Records](https://arxiv.org/abs/2611.38024v2) | arXiv 2026 | 手写孟加拉语土地登记簿中，形近数字容易混淆。微调后的视觉语言模型在推理时提高图像分辨率，直接从整页生成 JSON 记录。系统按字段内最低词元概率提示可能的误读，供人工复核。 | `recognition`, `handwriting`, `KIE` | - |
| DocAtlas | [DocAtlas](https://arxiv.org/abs/2605.12623) | arXiv 2026 | 通过 DOCX 差分渲染和 LaTeX 合成获取文字与版面标注。用这些标注替代模型预测作为 DPO 正样本，提升了跨语言文档解析的准确率。基准涵盖 82 种语言和 9 项任务。 | `recognition`, `multilingual`, `low-resource` | [GitHub](https://github.com/ahmedheakl/DocAtlas) |
| GroundTeX | [GroundTeX](https://arxiv.org/abs/2612.07483v1) | arXiv 2026 | 从带标签的 PDF 结构树中提取文本框、阅读顺序、LaTeX 公式和 HTML 表格。作者发布了超过 120 万页标注，并用等量训练数据比较不同标注流程对科学文档解析的影响。 | `layout`, `formula`, `table` | [GitHub](https://github.com/phorn1/groundtex) |
| AmbiHTMLBench | [AmbiHTMLBench](https://arxiv.org/abs/2611.06449v1) | arXiv 2026 | 用忠实转写原页的 HTML 训练模型，按内容块召回率筛选和重采样。等预算对照验证了转写目标的效果。1,115 页专家标注和配套评测代码用于核对文字、表格单元格和版面。 | `recognition`, `structured-output`, `layout` | [GitHub](https://github.com/theseus-labs-rsi/AmbiHTMLBench) |
| GOT-OCR2.0 | [GOT-OCR2.0](https://arxiv.org/abs/2409.01704) | arXiv 2024 | 端到端模型可输出纯文本或保留公式、表格结构的转写。作者另建了经人工核验的中英文评测集，包含 400 张场景照片和 90 页格式化文档。 | `recognition`, `structured-output`, `formula` | [GitHub](https://github.com/Ucas-HaoranWei/GOT-OCR2.0) |
| Synth-JDoc | [Synth-JDoc](https://arxiv.org/abs/2608.28248v1) | arXiv 2026 | Synth-JDoc 将日文排成横排或竖排多栏页面，按段落插入配图和图注，生成带转写标注的训练集。对照实验在真实竖排文档上验证了配图和图注对 VLM 识别的作用。 | `recognition`, `layout`, `script-diverse` | [GitHub](https://github.com/llm-jp/synth-jdoc) |
| REGARD | [REGARD](https://arxiv.org/abs/2612.20606v1) | arXiv 2026 | REGARD 联合核对多个目标文字框及框内原文，单独报告位置与转写质量。模型通过裁图教师蒸馏与集合匹配奖励学习在整图上找全目标。 | `localization`, `recognition`, `dense-text` | - |
| Stockmark-OCR | [Stockmark-OCR](https://arxiv.org/abs/2612.12515v1) | arXiv 2026 | 面向日文纵横混排与手写页，模型用针对常见错误的合成页面学习转写和阅读顺序，再用原生 PDF 的文字层校验输出并优化训练。 | `layout`, `recognition`, `handwriting` | [推理客户端](https://huggingface.co/stockmark/Stockmark-OCR/blob/main/stockmark_ocr_client.py) |
| FineRich / FRBench | [FineRich / FRBench](https://arxiv.org/abs/2612.11339v1) | arXiv 2026 | FineRich 用局部裁图提供监督，训练模型从整图精读指定区域。FRBench 通过标框、坐标指读和整页结构评测核验结果。 | `recognition`, `localization`, `structured-output` | [GitHub](https://github.com/inclusionAI/FineRich) |
| PaddleOCR-VL-1.8 | [PaddleOCR-VL-1.8](https://arxiv.org/abs/2612.04209v1) | arXiv 2026 | 独立运行的 VLM 直接定位图中文字并转写行图。错例挖掘、多模型校标和定向合成改善长尾字符识别。 | `recognition`, `localization`, `in-the-wild` | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) |
| Nuqta OCR | [Nuqta OCR](https://arxiv.org/abs/2612.03484v1) | arXiv 2026 | 模型学习照图转写阿拉伯语附标，通过对照样本减少漏标和臆造。评测保留原始附标，分别统计命中、漏写和多写。 | `recognition`, `script-diverse`, `structured-output` | [GitHub](https://github.com/SalahAlHaismawi/nuqta-ocr) |
| Granite Docling V2 | [Granite Docling V2](https://arxiv.org/abs/2611.37727v1) | arXiv 2026 | 模型从单页图像直接生成 DocLang，记录内容、元素类型、位置和阅读顺序。配套基准按统一规则重标注页面，分别核验内容与结构。 | `structured-output`, `layout`, `table` | [GitHub](https://github.com/docling-project/docling) |
| DocSEAM | [DocSEAM](https://arxiv.org/abs/2611.34420v1) | arXiv 2026 | 在视觉编码器与语言模型之间融合相邻页特征，恢复跨页断开的段落和表格。 | `multi-page`, `table`, `structured-output` | [GitHub](https://github.com/mossbee/DocSEAM) |
| VenusOCR 2.0 | [VenusOCR 2.0](https://arxiv.org/abs/2611.32617v1) | arXiv 2026 | 区域级 VLM 将给定图块转写为文字、公式或表格。PTPv2 让小型草稿网络并行预测词元，再由识别模型验证，并逐词元核对解码结果。 | `recognition`, `table`, `formula` | [GitHub](https://github.com/flow3rdown/VenusOCR) |
| Typhoon OCR 2 | [Typhoon OCR 2](https://arxiv.org/abs/2611.27494v2) | arXiv 2026 | Typhoon OCR 2 按阅读顺序输出泰文、英文和中文页面的区域框、类别与转写内容。训练时综合文字相似度、区域框重合度和结构有效性评分，对因长度限制而截断的输出给零分。 | `recognition`, `script-diverse`, `layout` | [GitHub](https://github.com/srn-source/typhoon-ocr2) |
| SAVIOR | [SAVIOR](https://arxiv.org/abs/2611.27319v1) | WACVW 2026 | SAVIOR 按小字、竖排和退化扫描等识别失败类型筛选金融文档，适配 Qwen2.5-VL。SAVIOR-Bench 用 PaIRS 检查词间相对位置，公开版含 509 份文档图像，标注需另申请。 | `recognition`, `degraded`, `layout` | - |
| Qwen3-VL-4B HMER | [Qwen3-VL-4B HMER](https://arxiv.org/abs/2611.27208v1) | SIMC 2026 | 研究用低秩适配微调量化的 Qwen3-VL，使其从手写公式图像直接生成线性化符号标签图。输出序列同时记录数学符号及上下标等二维关系。 | `recognition`, `handwriting`, `formula` | [GitHub](https://github.com/tuanfptu/Qwen3-VL-HMER) |
| Select and Compensate | [Select and Compensate](https://arxiv.org/abs/2611.25506v2) | arXiv 2026 | 压缩视觉词元容易丢失小数点、上标或重复的表格项。该方法结合全局重要性和局部对比度选取词元，再将附近被删内容及其相对位置编码到保留的词元中。 | `recognition`, `dense-text`, `layout` | - |
| Unlimited OCR 2 | [Unlimited OCR 2](https://arxiv.org/abs/2610.39308v2) | arXiv 2026 | Unlimited OCR 2 用稀疏滑窗注意力限制每步读取的视觉词元数，分块解码时复用边界页缓存。MarathonDocBench 用 100 份百页级文档评测跨页文字、表格和阅读顺序的还原。 | `recognition`, `multi-page`, `long-context` | [GitHub](https://github.com/baidu/Unlimited-OCR) |
| Youtu-Parsing-Omni | [Youtu-Parsing-Omni](https://arxiv.org/abs/2610.39301v1) | arXiv 2026 | 用共享编码器和统一输出格式从文档图像还原文字、阅读顺序、公式和表格。自蒸馏训练为内容词元和结构标记分别设置监督信号。 | `recognition`, `structured-output`, `table/chart` | [GitHub](https://github.com/TencentCloudADP/youtu-parsing) |
| OCRia-1 | [OCRia-1](https://arxiv.org/abs/2611.00092v2) | arXiv 2026 | OCRia-1 将页面转为 Markdown，用 HTML 保留跨行跨列的单元格，并将图表数据写成表格。训练时根据采样结果的方差调整表格结构、图表数值和文字格式等奖励的权重。 | `recognition`, `table/chart`, `structured-output` | [HuggingFace](https://huggingface.co/llamaindex/OCRia-1/blob/main/ocria_grounding/__init__.py) |
| OvisOCR3 | [OvisOCR3](https://arxiv.org/abs/2610.33066v1) | arXiv 2026 | 通过多教师蒸馏训练统一的文档解析器，识别不同语种和拍摄条件下的文字与表格。解析器结合相邻页图和自身的单页输出，逐次拼接跨页表格。 | `recognition`, `table`, `multi-page` | [HuggingFace](https://huggingface.co/ATH-MaaS/OvisOCR3/blob/main/document_crosspage.py) |
| P2TPO | [P2TPO](https://arxiv.org/abs/2610.21979v1) | arXiv 2026 | 将整页输出与参考文本、公式和表格逐块对齐，在页级奖励总量不变的前提下，把反馈分配到对应词元。出现漏读时，将反馈分配给缺失片段边界的词元。 | `recognition`, `structured-output`, `layout` | - |
| SARA / RPD-Unidoc | [SARA / RPD-Unidoc](https://arxiv.org/abs/2610.20335v2) | NeurIPS 2026 | SARA 对齐多层视觉特征，再将其注入冻结的 VLM，联合预测区域框、文本和阅读顺序。Read-Parse-Describe 数据集还提供表格结构标注。 | `localization`, `recognition`, `layout` | [HuggingFace](https://huggingface.co/chen-doc-ai/Qwen3.5-2B_with_SARA/tree/main) |
| CLDoc-HHRBench | [CLDoc-HHRBench](https://arxiv.org/abs/2610.18238v1) | arXiv 2026 | 给定标题文字、框和阅读顺序，模型保留每级最近标题所在的页图，用版式线索还原跨页标题树。CLDoc-HHRBench 提供长文档的标题层级标注。 | `layout`, `multi-page`, `long-context` | - |
| NA-GOT / HANS | [NA-GOT / HANS](https://arxiv.org/abs/2610.12363v1) | arXiv 2026 | HANS 保留手写解题过程的分行，标注涂改区域并从参考转写中剔除已删内容。NA-GOT 通过视觉特征门控和注意力校正抑制涂改干扰，按原文还原文字和公式。 | `recognition`, `handwriting`, `formula` | - |
| PolyOCR-Venus / OCRBench v2.1 | [PolyOCR-Venus / OCRBench v2.1](https://arxiv.org/abs/2609.37712v1) | arXiv 2026 | PolyOCR-Venus 根据教师可靠性和相对学生的优势调节蒸馏权重，直接定位文字并转写整页。OCRBench v2.1 修订参考标注和评分方法，单独评测文字、公式与文档还原。 | `recognition`, `localization`, `layout` | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus) |
| Xiaomi-OCR-0 | [Xiaomi-OCR-0](https://arxiv.org/abs/2609.36136v1) | arXiv 2026 | Xiaomi-OCR-0 在预训练中同时学习文字区域和转写，再用分任务奖励优化内容与结构还原。单图测试分别考察表格单元格、数学公式和多种书体的识别。 | `recognition`, `table`, `formula` | [GitHub](https://github.com/xiaomi-research/Xiaomi-OCR-0) |
| GravityOCR | [GravityOCR](https://arxiv.org/abs/2609.26638v1) | arXiv 2026 | 表格和公式的长序列会拖慢逐词元解码。GravityOCR 用共享参数的块扩散分支并行起草，再由自回归分支验证，并单独评测表格与公式还原。 | `recognition`, `table`, `formula` | [GitHub](https://github.com/trillion-labs/GravityOCR) |
| Failure-Conditioned Decomposition Repair | [Failure-Conditioned Decomposition Repair](https://arxiv.org/abs/2609.23592v1) | arXiv 2026 | 密集文档可能让整页解码耗尽输出预算。模型根据终止状态和输出长度筛出可疑页面，沿空白切分后用同一模型重读并按阅读顺序合并。 | `recognition`, `dense-text`, `layout` | - |
| WeVisDoc | [WeVisDoc](https://arxiv.org/abs/2609.20423v1) | arXiv 2026 | 端到端文档解析受限于训练语料偏向清洁常见文档,且单纯扩覆盖不解决残存弱点。WeVisDoc 两阶段:data-centric 扩语义/结构/外观覆盖并合成退化,再用留出探针诊断残差并重分配 token 预算。4B 模型在 OmniDocBench v1.6 与 PureDocBench 三赛道均居首,退化赛道增益最大。 | `structured-output`, `layout`, `degraded` | [GitHub](https://github.com/Tencent/WeVisDoc) |
| SCVER | [SCVER](https://arxiv.org/abs/2608.28698v1) | arXiv 2026 | 文档解析需细粒度感知,而全局压缩视觉 token 每步都全量重读。SCVER 将感知建模为状态条件视觉证据检索:粗表征负责结构,按当前 token 动态检索高分辨率区域;SGLO 损失稳定隐式检索过程,计算量降 70% 以上而精度几乎无损。 | `structured-output`, `layout`, `high-resolution` | [GitHub](https://github.com/SII-sc22mc/SCVER) |
| FinixDoc-VL / FinixDocBench | [FinixDoc-VL](https://arxiv.org/abs/2608.22842v1) | arXiv 2026 | 同形字对比训练和分阶段强化学习改进金融文档解析。配套基准检验密集表格、拍照退化与超大页面。 | `structured-output`, `table`, `recognition` | - |
| SmolDocling-KV | [SmolDocling-KV](https://arxiv.org/abs/2608.20868v1) | arXiv 2026 | OCR 与下游抽取级联会逐级传播误差。作者微调 256M 的 SmolDocling VLM,一次性端到端完成键值抽取(识别、定位、关联),无需 OCR 前处理,扩展 DocTags 以支持多对多键值关系。结合合成表单与图裁剪增强,在 FUNSD/XFUND 上以 27 倍小模型超越零样本 Qwen2.5-VL (7B)。 | `KIE`, `structured-output`, `layout` | - |
| JapanDocReader | [JapanDocReader](https://arxiv.org/abs/2608.06758v1) | arXiv 2026 | 向推理型多模态模型注入日语结构化文档解析能力会引发 VQA 遗忘。JapanDocReader 采用混合 SFT 加 DAPO 解析强化学习,以 JSON 校验门控奖励与方差过滤 prompt,在保留文档问答的同时取得结构化解析 SOTA(Overall 87.67)。 | `recognition`, `structured-output`, `layout` | - |
| PaDoc | [PaDoc](https://arxiv.org/abs/2608.06146v1) | arXiv 2026 | 端到端文档解析把版式与内容串行化,延迟随总内容增长。PaDoc 将预测版式作为共享页编码上的分支结构,经 ancestor attention 与共享前缀 KV 复用实现区域并行解码,在 OmniDocBench 上达顶级质量,吞吐提升 67-118%。 | `recognition`, `layout`, `structured-output` | [GitHub](https://github.com/Longin-Yu/Padoc) |
| LayoutLite | [LayoutLite](https://arxiv.org/abs/2607.22200v1) | arXiv 2026 | VLM 文档 OCR 大量视觉 token 耗在空白区,通用压缩又易损文字细节。LayoutLite 在视觉编码器与解码器之间做 token 级隐式版面打分,以 GRPO 与 OCR 一致性奖励剪枝低信息 token;50% 压缩下精度几乎不变,prefill、FLOPs 与 KV 缓存节省逾 40%。 | `recognition`, `layout`, `structured-output` | [GitHub](https://github.com/dpxudong/LayoutLite/) |
| HPD-Parsing | [HPD-Parsing](https://arxiv.org/abs/2607.18839v1) | arXiv 2026 | 统一 VLM 文档解析受自回归串行瓶颈所限。HPD-Parsing 改用分层并行解码:主版面分支调度并发块分支,渐进多 token 预测进一步减少步数。吞吐达 4752 tok/s,是最快方法的 2.62 倍,且保持有竞争力的精度。 | `structured-output`, `layout`, `recognition` | [HuggingFace](https://huggingface.co/PaddlePaddle/HPD-Parsing/blob/main/modeling_internvl_chat.py) |
| OvisOCR2 | [OvisOCR2](https://arxiv.org/abs/2607.13639v1) | arXiv 2026 | 端到端文档解析需按阅读序输出覆盖正文、公式、表格的 Markdown。OvisOCR2(0.8B)用 SFT、4B 分支多分量奖励 RL、在策略蒸馏与模型融合训练,在 OmniDocBench 以 96.58 登顶,PureDocBench Avg3 达 75.06,展示端到端解析可超越流水线方法。 | `recognition`, `structured-output`, `layout` | [HuggingFace](https://huggingface.co/spaces/ATH-MaaS/OvisOCR2/blob/main/app.py) |
| MonkeyOCRv2 / MonkeyDoc v2 | [MonkeyOCRv2](https://arxiv.org/abs/2607.11562v1) | arXiv 2026 | 文档视觉编码器联合学习转写和图像重建，接入语言模型后直接解析页面。MonkeyDoc v2 提供多语种真实及合成图文对。 | `recognition`, `formula`, `structured-output` | [GitHub](https://github.com/Yuliang-Liu/MonkeyOCRv2) |
| Infinity-Parser2 | [Infinity-Parser2](https://arxiv.org/abs/2607.07836v3) | arXiv 2026 | 文档解析受限于表格/公式/图表/阅读顺序的高质量标注稀缺。Infinity-Parser2 将可控渲染+迭代精修合成引擎与可验证多任务 RLVR 结合,联合训练八项目标(解析、版面、表格、数学、图表、化学式、文档 VQA、通用多模态理解),开源中英双语 500 万样本 Infinity-Doc2-5M。Pro 版在 olmOCR-Bench 达 87.6%、ParseBench 74.3%,超越 DeepSeek-OCR-2 等。 | `recognition`, `layout`, `structured-output` | [GitHub](https://github.com/infly-ai/INF-MLLM) |
| HunyuanOCR-1.5 / CHAOS-Bench | [HunyuanOCR-1.5](https://arxiv.org/abs/2607.04884v3) | arXiv 2026 | DFlash 加速密集文档的文字解码。CHAOS-Bench 独立评测困难页面的文字和结构还原。 | `recognition`, `structured-output`, `multilingual` | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanOCR) |
| P-MTP | [P-MTP](https://arxiv.org/abs/2606.24447v1) | arXiv 2026 | VLM 文档解析在密集文本页上受推理延迟制约,而多 token 预测加深时优化不稳。P-MTP 引入渐进式课程损失与置信度门控动态起草,扩展前瞻深度,以可忽略精度损失换取最高 5 倍加速,首次验证文档解析中的深度前瞻 MTP。 | `structured-output`, `dense-text`, `long-context` | [GitHub](https://github.com/Hor1zonz/PMTP) |
| PreciseDoc | [PreciseDoc](https://arxiv.org/abs/2606.24118v2) | arXiv 2026 | 现有大模型在富文本文档图上的元素定位精度差,影响推理可靠性。PreciseDoc 合成带相机效应的填写文档以提供细粒度坐标监督,并用强化学习联合训练定位与推理,提升文档空间定位与 VQA 表现。 | `localization`, `document-qa`, `dense-text` | - |
| Unlimited OCR | [Unlimited OCR](https://arxiv.org/abs/2606.23050v1) | arXiv 2026 | 以 LLM 为解码器的 OCR 随输出变长 KV 缓存膨胀而变慢,与人类长抄写形成对比。Unlimited OCR 用参考滑动窗注意力替换解码器注意力,保持 KV 缓存恒定,32K 单次前向可转录数十页;R-SWA 亦可迁移至 ASR、翻译。 | `recognition`, `multi-page`, `long-context` | [GitHub](http://github.com/baidu/Unlimited-OCR) |
| Jina-OCR-v1 | [Jina-OCR-v1](https://arxiv.org/abs/2609.03181v1) | arXiv 2026 | 端到端文档解析 VLM 在低端 GPU 上推理代价高,公式与表格结构奖励覆盖不足。Jina-OCR-v1 在 DeepSeek-OCR 压缩视觉编码器与 3B MoE 解码器上加入复用的 FastMTP 投机解码头,并结合 SFT 与基于公式/表格稠密可验证奖励的 GRPO 后训练。模型在主流解析榜单匹敌更大系统,同时在低端 GPU 保持高吞吐。 | `recognition`, `structured-output`, `table` | [HuggingFace](https://huggingface.co/jinaai/jina-ocr-v1/blob/main/example.py) |
| NaviDC-OCR | [NaviDC-OCR](https://arxiv.org/abs/2608.12898v1) | arXiv 2026 | 独立提示驱动同一 VLM 输出文档区域框、原文与结构，适用于电子页面和拍摄文档。 | `structured-output`, `layout`, `table` | [GitHub](https://github.com/caipeng328/NaviDC-OCR) |
| TongGuOCR | [TongGuOCR](https://arxiv.org/abs/2608.07917v2) | arXiv 2026 | 识别模型扩展了生僻字词表，并显式学习行间跳转。整页输入对照与分项消融分别测试转写和阅读顺序。 | `recognition`, `historical`, `layout` | [GitHub](https://github.com/jzzh2004/TongGuOCR) |
| DocPO | [DocPO](https://arxiv.org/abs/2608.00536v3) | arXiv 2026 | 文档策略优化框架,步感知退火奖励覆盖文本/表格/公式;在 OmniDocBench 与 DocElemHard 提升 GRPO。 | `structured-output`, `table`, `formula` | - |
| DeepSeek-OCR | [DeepSeek-OCR: Contexts Optical Compression](https://arxiv.org/abs/2510.18234) | arXiv 2025 | DeepEncoder 压缩密集文档的视觉表示，由混合专家解码器恢复原文、表格和公式。 | `recognition`, `dense-text`, `long-context` | [GitHub](https://github.com/deepseek-ai/DeepSeek-OCR) |
| GLM-OCR | [GLM-OCR Technical Report](https://arxiv.org/abs/2603.10910) | arXiv 2026 | 独立识别模型通过多词元预测直接转写图像中的文字、表格和公式，可在给定图块上单独评测。 | `recognition`, `layout`, `formula`, `KIE` | [GitHub](https://github.com/zai-org/GLM-OCR) |
| KOSMOS-2.5 / OCREval / MarkdownEval | [KOSMOS-2.5: A Multimodal Literate Model](https://arxiv.org/abs/2309.11419) | arXiv 2023 | 模型从图像生成带位置的文字或 Markdown。两个评测协议分别核对整页原文和文档结构。 | `recognition`, `dense-text`, `structured-output` | [GitHub](https://github.com/microsoft/unilm/tree/master/kosmos-2.5) |
| MonkeyOCR v1.5 | [MonkeyOCR v1.5: Unlocking Robust Document Parsing for Complex Patterns](https://arxiv.org/abs/2511.10390) | arXiv 2025 | 同一 VLM 先定位页面区域和阅读顺序，再识别各区域内容。视觉一致性奖励改善表格还原。 | `recognition`, `layout`, `structured-output` | [GitHub](https://github.com/Yuliang-Liu/MonkeyOCR) |
| MonkeyOCR / MonkeyDoc | [MonkeyOCR: Document Parsing with a Structure-Recognition-Relation Triplet Paradigm](https://arxiv.org/abs/2506.05218) | arXiv 2025 | 连续剪枝得到可独立运行的识别 VLM，直接还原文字、公式和表格。MonkeyDoc 提供中英文文档标注。 | `recognition`, `layout`, `structured-output` | [GitHub](https://github.com/Yuliang-Liu/MonkeyOCR) |
| PaddleOCR-VL | [PaddleOCR-VL: Boosting Multilingual Document Parsing via a 0.9B Ultra-Compact Vision-Language Model](https://arxiv.org/abs/2510.14528) | arXiv 2025 | 动态分辨率 VLM 接收给定的图像区域，直接识别多语种文字、公式与表格。 | `recognition`, `multilingual`, `table/chart`, `formula` | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) |
| PaddleOCR-VL-1.5 / Real5-OmniDocBench | [PaddleOCR-VL-1.5: Towards a Multi-Task 0.9B VLM for Robust In-the-Wild Document Parsing](https://arxiv.org/abs/2601.21957) | arXiv 2026 | VLM 可直接输出文字和四边形框。Real5-OmniDocBench 用五种拍摄和扫描条件对照评测文档解析。 | `recognition`, `layout`, `table/chart`, `formula` | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) |
| Qianfan-OCR | [Qianfan-OCR: A Unified End-to-End Model for Document Intelligence](https://arxiv.org/abs/2603.13398) | arXiv 2026 | 4B VLM，使用 Layout-as-Thought 在最终输出前进行显式版面推理。 | `layout`, `structured-output`, `reasoning`, `KIE` | [GitHub](https://github.com/baidubce/Qianfan-VL) |
| TextMonkey | [TextMonkey: An OCR-Free Large Multimodal Model for Understanding Document](https://huggingface.co/papers/2403.04473) | arXiv 2024 / TPAMI 2026 | 面向高分辨率文档、截图、spotting 和 grounding 的文本中心 MLLM。 | `recognition`, `localization`, `dense-text` | [GitHub](https://github.com/Yuliang-Liu/Monkey) |
| dots.ocr | [dots.ocr: Multilingual Document Layout Parsing in a Single Vision-Language Model](https://arxiv.org/abs/2512.02498) | arXiv 2025 | 单一 VLM 同时进行多语种版面检测、文本识别和关系理解。 | `recognition`, `layout`, `multilingual` | [GitHub](https://github.com/rednote-hilab/dots.ocr) |
| mPLUG-DocOwl2 / MP-DocStruct1M | [mPLUG-DocOwl2: High-resolution Compressing for OCR-free Multi-page Document Understanding](https://aclanthology.org/2025.acl-long.291/) | ACL 2025 | 视觉压缩器支持指定页面的密集原文转写。MP-DocStruct1M 提供多页图像与独立的解析标注。 | `layout`, `multi-page`, `document-qa` | [GitHub](https://github.com/X-PLUG/mPLUG-DocOwl) |
| olmOCR 2 / olmOCR-mix-1025 | [olmOCR 2: Unit Test Rewards for Document OCR](https://huggingface.co/papers/2510.19817) | arXiv 2025 | 模型通过文字和版式单元测试学习整页转写，配套开放页面图像和转写训练集。 | `structured-output`, `formula`, `table`, `layout` | [GitHub](https://github.com/allenai/olmocr) |

[[⬆️ 返回目录](#contents)]

<a id="script-diverse-historical-and-handwritten-ocr"></a>

### ✍️ 脚本多样、历史与手写 OCR

| 方法/系统 | 论文 | Venue & Year | 亮点 | 标签 | 代码 |
|---|---|---|---|---|---|
| MoganOCR-TR / TurkishOCR-Bench 🆕 | [MoganOCR-TR / TurkishOCR-Bench](https://arxiv.org/abs/2612.41708v1) | arXiv 2026 | 土耳其语附标、手写和密集表格容易在页面缩放时丢失细节。MoganOCR-TR 微调 Qwen3.5-2B，在推理时提高分辨率，输出带表格和公式的 Markdown。TurkishOCR-Bench 逐页核验文字、数字和结构。 | `recognition`, `structured-output`, `handwriting` | [HuggingFace](https://huggingface.co/moganai/MoganOCR-TR#usage) |
| Inthanon OCR 🆕 | [Inthanon OCR](https://arxiv.org/abs/2612.39360v1) | arXiv 2026 | 同一张泰文页面既可能要求整页解析，也可能只需抄录圈出的手写答案。Inthanon OCR 在 OvisOCR3 上分别微调再平均权重，并用强化学习改进手写与指定区域转写。外部整页评测中相对底座的提升尚不显著。 | `recognition`, `handwriting`, `structured-output` | [HuggingFace](https://huggingface.co/Mahasamut-Lab/inthanon-ocr-th#usage) |
| OBIVR / OBI-GCoT | [OBIVR / OBI-GCoT](https://arxiv.org/abs/2612.07018v1) | AAAI 2027 | 甲骨拓片中的字形细小，阅读顺序不一。OBI-GCoT 将字框、字类和专家标注的阅读顺序关联起来。OBIVR 先学习字符定位与识别，再利用阅读顺序监督进行区域排序和释读。 | `localization`, `recognition`, `historical` | - |
| OBS-VM / OracleVis | [OBS-VM / OracleVis](https://arxiv.org/abs/2612.01735v2) | AAAI 2026 | OracleVis 将甲骨文字形与对应汉字、实物参考图和经专家核验的象形解释配对。OBS-VM 先学习领域文本，再结合字形和实物图训练，提高了单字识别准确率。下载链接指向作者整理的原始数据。 | `recognition`, `historical`, `low-resource` | - |
| TabletVLM | [TabletVLM](https://arxiv.org/abs/2611.35339v1) | arXiv 2026 | 楔形文字泥板常缺少完整的字框标注。TabletVLM 先学习单字识别和文本序列，再从合成行、合成板面过渡到真实板面。模型按阅读顺序转写整面泥板，并可通过交叉注意力检查字形与图像区域的对应关系。 | `recognition`, `historical`, `layout` | - |
| Compositional Cuneiform Pretraining | [Compositional Cuneiform Pretraining](https://arxiv.org/abs/2611.35319v1) | arXiv 2026 | 楔形文字行图与转写配对稀缺。作者按语料中的符号序列，从真实字形库取样并拼成带标注的行图。单独评测表明，合成预训练降低了 PaddleOCR-VL 在按真值字框重组的测试行上的符号错误率。 | `recognition`, `synthetic-hard`, `historical` | - |
| Confidence-Gated Bengali Land Records | [Confidence-Gated Bengali Land Records](https://arxiv.org/abs/2611.38024v2) | arXiv 2026 | 手写孟加拉语土地登记簿中，形近数字容易混淆。微调后的视觉语言模型在推理时提高图像分辨率，直接从整页生成 JSON 记录。系统按字段内最低词元概率提示可能的误读，供人工复核。 | `recognition`, `handwriting`, `KIE` | - |
| DocAtlas | [DocAtlas](https://arxiv.org/abs/2605.12623) | arXiv 2026 | 通过 DOCX 差分渲染和 LaTeX 合成获取文字与版面标注。用这些标注替代模型预测作为 DPO 正样本，提升了跨语言文档解析的准确率。基准涵盖 82 种语言和 9 项任务。 | `recognition`, `multilingual`, `low-resource` | [GitHub](https://github.com/ahmedheakl/DocAtlas) |
| BrailleBench | [BrailleBench](https://arxiv.org/abs/2610.36195v2) | arXiv 2026 | 生成器模拟盲文凸点、纸张纹理和拍摄退化。用合成数据训练后，模型在实拍图上的转写更准。基准用 259 张照片分别评测英语全写和缩写盲文。 | `recognition`, `script-diverse`, `in-the-wild` | [GitHub](https://github.com/Kartik0806/BrailleBench) |
| ExpertHTR | [ExpertHTR](https://arxiv.org/abs/2609.12705v1) | arXiv 2026 | 用稀疏混合专家模型联合学习整页转写、行数统计、短语定位和指定行段转写。数据集统一了页、区域和行的标注，需申请访问，发布版不含 HWDB/CASIA。 | `recognition`, `handwriting`, `multilingual` | [GitHub](https://github.com/DAIR-Group/ExpertHTR) |
| Nayana OCR | [Nayana OCR](https://aclanthology.org/2025.lm4uc-1.11/) | LM4UC 2025 | 按版面合成页面，用 LoRA 适配视觉语言模型，在十种印度语言上评测 OCR。配套多语种语料提供页面图像、区域框和对应文字。 | `recognition`, `multilingual`, `low-resource` | - |
| Uni-MuMER | [Uni-MuMER](https://huggingface.co/papers/2505.23566) | arXiv 2025 | 用多任务微调将手写公式转写为 LaTeX。训练集在已有公式图像上补充表达式树、错误定位和纠错标注。 | `handwriting`, `formula`, `structured-output` | [GitHub](https://github.com/bflameswift/uni-mumer) |
| QARI-OCR | [QARI-OCR](https://arxiv.org/abs/2506.02295) | arXiv 2025 | 分阶段微调 Qwen2-VL，识别印刷、手写和带附标的阿拉伯文。v0.3 训练集提供图像链接、保留附标和排版的转写及数据来源。 | `recognition`, `multilingual`, `low-resource` | [GitHub](https://github.com/NAMAA-ORG/qari-ocr-paper-2025) |
| Synth-JDoc | [Synth-JDoc](https://arxiv.org/abs/2608.28248v1) | arXiv 2026 | Synth-JDoc 将日文排成横排或竖排多栏页面，按段落插入配图和图注，生成带转写标注的训练集。对照实验在真实竖排文档上验证了配图和图注对 VLM 识别的作用。 | `recognition`, `layout`, `script-diverse` | [GitHub](https://github.com/llm-jp/synth-jdoc) |
| Wayu-Paxa-OCR-Zero | [Wayu-Paxa-OCR-Zero](https://arxiv.org/abs/2609.03595v1) | arXiv 2026 | 泰文 OCR 因非拉丁脚本与真实标签稀缺而受限。作者构建受控合成数据重建流水线,解耦源域、字体多样性、二维版面与字形差异以研究合成→真实迁移规律。Wayu-Paxa-OCR-Zero 仅用合成页微调 0.9B PaddleOCR-VL,即可媲美或超越更大参数量的泰文 OCR。 | `recognition`, `synthetic-hard`, `low-resource` | [GitHub](https://github.com/wayu-research/wayu-ocr-inference) |
| Stockmark-OCR | [Stockmark-OCR](https://arxiv.org/abs/2612.12515v1) | arXiv 2026 | 面向日文纵横混排与手写页，模型用针对常见错误的合成页面学习转写和阅读顺序，再用原生 PDF 的文字层校验输出并优化训练。 | `layout`, `recognition`, `handwriting` | [推理客户端](https://huggingface.co/stockmark/Stockmark-OCR/blob/main/stockmark_ocr_client.py) |
| Nuqta OCR | [Nuqta OCR](https://arxiv.org/abs/2612.03484v1) | arXiv 2026 | 模型学习照图转写阿拉伯语附标，通过对照样本减少漏标和臆造。评测保留原始附标，分别统计命中、漏写和多写。 | `recognition`, `script-diverse`, `structured-output` | [GitHub](https://github.com/SalahAlHaismawi/nuqta-ocr) |
| Escriba-OCR | [Escriba-OCR](https://arxiv.org/abs/2611.29874v1) | arXiv 2026 | 模型混合学习整页、段落和行图，保留葡语手写作文里的错拼和增删标记。配套评测区分漏抄、擅自纠正和凭空添加的错误。 | `recognition`, `handwriting`, `layout` | [GitHub](https://github.com/tardellirs/escriba-ocr) |
| Mabillon | [Mabillon](https://arxiv.org/abs/2612.11774v1) | arXiv 2026 | 同一 VLM 自行选择区域放大、重读并修订手稿转写。Mabillon-eval 的人工核对转写集和评分程序可向作者申请。 | `historical`, `handwriting`, `recognition` | [GitHub](https://github.com/Paullllllllllllllllll/Mabillon) |
| Typhoon OCR 2 | [Typhoon OCR 2](https://arxiv.org/abs/2611.27494v2) | arXiv 2026 | Typhoon OCR 2 按阅读顺序输出泰文、英文和中文页面的区域框、类别与转写内容。训练时综合文字相似度、区域框重合度和结构有效性评分，对因长度限制而截断的输出给零分。 | `recognition`, `script-diverse`, `layout` | [GitHub](https://github.com/srn-source/typhoon-ocr2) |
| Qwen3-VL-4B HMER | [Qwen3-VL-4B HMER](https://arxiv.org/abs/2611.27208v1) | SIMC 2026 | 研究用低秩适配微调量化的 Qwen3-VL，使其从手写公式图像直接生成线性化符号标签图。输出序列同时记录数学符号及上下标等二维关系。 | `recognition`, `handwriting`, `formula` | [GitHub](https://github.com/tuanfptu/Qwen3-VL-HMER) |
| OvisOCR3 | [OvisOCR3](https://arxiv.org/abs/2610.33066v1) | arXiv 2026 | 通过多教师蒸馏训练统一的文档解析器，识别不同语种和拍摄条件下的文字与表格。解析器结合相邻页图和自身的单页输出，逐次拼接跨页表格。 | `recognition`, `table`, `multi-page` | [HuggingFace](https://huggingface.co/ATH-MaaS/OvisOCR3/blob/main/document_crosspage.py) |
| DDVR-Net | [DDVR-Net](https://arxiv.org/abs/2610.16956v1) | ACM MM 2026 | 在整页图像和给定字框上分离字形与损伤特征，按字符可见性调节上下文补全。配套基准为藏文、蒙古文和维吾尔文历史文档标注字符、位置和损伤类型。 | `recognition`, `historical`, `degraded` | - |
| NA-GOT / HANS | [NA-GOT / HANS](https://arxiv.org/abs/2610.12363v1) | arXiv 2026 | HANS 保留手写解题过程的分行，标注涂改区域并从参考转写中剔除已删内容。NA-GOT 通过视觉特征门控和注意力校正抑制涂改干扰，按原文还原文字和公式。 | `recognition`, `handwriting`, `formula` | - |
| SP-DocReader (OCR-free variant) | [SP-DocReader (OCR-free variant)](https://arxiv.org/abs/2610.11148v1) | arXiv 2026 | 无外部 OCR 的变体直接从文档图像转写整页。自博弈训练将上一轮转写与参考文本对齐，针对不匹配的词元进行对比学习，并加强对正确词元的监督。 | `recognition`, `degraded`, `multilingual` | - |
| PolyOCR-Venus / OCRBench v2.1 | [PolyOCR-Venus / OCRBench v2.1](https://arxiv.org/abs/2609.37712v1) | arXiv 2026 | PolyOCR-Venus 根据教师可靠性和相对学生的优势调节蒸馏权重，直接定位文字并转写整页。OCRBench v2.1 修订参考标注和评分方法，单独评测文字、公式与文档还原。 | `recognition`, `localization`, `layout` | [GitHub](https://github.com/inclusionAI/PolyOCR-Venus) |
| Xiaomi-OCR-0 | [Xiaomi-OCR-0](https://arxiv.org/abs/2609.36136v1) | arXiv 2026 | Xiaomi-OCR-0 在预训练中同时学习文字区域和转写，再用分任务奖励优化内容与结构还原。单图测试分别考察表格单元格、数学公式和多种书体的识别。 | `recognition`, `table`, `formula` | [GitHub](https://github.com/xiaomi-research/Xiaomi-OCR-0) |
| JapanDocReader | [JapanDocReader](https://arxiv.org/abs/2608.06758v1) | arXiv 2026 | 向推理型多模态模型注入日语结构化文档解析能力会引发 VQA 遗忘。JapanDocReader 采用混合 SFT 加 DAPO 解析强化学习,以 JSON 校验门控奖励与方差过滤 prompt,在保留文档问答的同时取得结构化解析 SOTA(Overall 87.67)。 | `recognition`, `structured-output`, `layout` | - |
| HunyuanOCR-1.5 / CHAOS-Bench | [HunyuanOCR-1.5](https://arxiv.org/abs/2607.04884v3) | arXiv 2026 | DFlash 加速密集文档的文字解码。CHAOS-Bench 独立评测困难页面的文字和结构还原。 | `recognition`, `structured-output`, `multilingual` | [GitHub](https://github.com/Tencent-Hunyuan/HunyuanOCR) |
| TongGuOCR | [TongGuOCR](https://arxiv.org/abs/2608.07917v2) | arXiv 2026 | 识别模型扩展了生僻字词表，并显式学习行间跳转。整页输入对照与分项消融分别测试转写和阅读顺序。 | `recognition`, `historical`, `layout` | [GitHub](https://github.com/jzzh2004/TongGuOCR) |
| Baseer / Misraj-DocOCR | [Baseer: An Arabic Vision-Language Model for Document-to-Markdown OCR](https://arxiv.org/abs/2509.18174) | arXiv 2025 | Baseer 将阿拉伯语页面还原为 Markdown。Misraj-DocOCR 提供由专家核对的文档识别基准。 | `recognition`, `multilingual`, `structured-output`, `layout` | - |
| CHURRO / Churro-DS | [CHURRO: Making History Readable with an Open-Weight Large Vision-Language Model for High-Accuracy, Low-Cost Historical Text Recognition](https://arxiv.org/abs/2509.19768) | EMNLP 2025 | 模型直接转写历史印刷页和手稿，Churro-DS 提供跨语言、跨时期的页面图像与原文。 | `recognition`, `historical`, `handwriting`, `multilingual` | [GitHub](https://github.com/stanford-oval/Churro) |
| CalligraphicOCR | [CalligraphicOCR: Towards End-to-End Chinese Calligraphy Recognition with Large Multimodal Model](https://aclanthology.org/2025.emnlp-main.245/) | EMNLP 2025 | 通过字体和图像增强训练 VLM 直接转写书法。配套图文数据用于评测独立识别器，另有移除外部校正器的消融。 | `recognition`, `historical`, `script-diverse` | [GitHub](https://github.com/HoraceXIaoyiBao/COCR-EMNLP2025) |

[[⬆️ 返回目录](#contents)]

<a id="synthetic-hidden-and-adversarial-hard-ocr"></a>

### 🧪 人为构造与对抗性文字识别

| 方法/系统 | 论文 | Venue & Year | 亮点 | 标签 | 代码 |
|---|---|---|---|---|---|
| Squint OPSD / SquintBench / SquintCtrl | [Squint OPSD / SquintBench / SquintCtrl](https://arxiv.org/abs/2610.13465v2) | arXiv 2026 | 模型容易漏读隐藏在图像整体轮廓中的文字。Squint OPSD 让教师借助缩略图和真值转写指导学生，推理时学生只看原图。下载链接提供合成对照集 SquintCtrl，真实图像基准 SquintBench 需另行申请。 | `recognition`, `hidden/adversarial`, `synthetic-hard` | [Code](https://anonymous.4open.science/r/Squint_Text-3456/run.py) |
| SupGRPO / ATS | [SupGRPO](https://arxiv.org/abs/2609.07081v1) | arXiv 2026 | 坐标词元匹配监督与强化学习联合训练艺术字定位和识别。ATS 单独评测文字框与原文。 | `recognition`, `localization`, `scene-text` | [GitHub](https://github.com/Psycho-9/SupGRPO) |
| ArmorOCR | [ArmorOCR](https://arxiv.org/abs/2608.20122v2) | ICLR 2027 | ArmorOCR 基于 Qwen3-VL-8B-Instruct，先利用变换后的图像进行自蒸馏，再用任务相关奖励进行 GRPO 训练。推理时仅需对原图做一次前向计算。AdvSpot 上的 Joint@0.5 从基座模型的 24.7% 提升至 46.0%。 | `recognition`, `localization`, `hidden/adversarial` | [GitHub](https://github.com/ant-research/ArmorOCR) · [HuggingFace](https://huggingface.co/inclusionAI/ArmorOCR) · [GGUF (Q8_0, Q4_K_M)](https://huggingface.co/inclusionAI/ArmorOCR-GGUF) |
| SemVink / HC-Bench | [SemVink](https://arxiv.org/abs/2506.02803) | [EMNLP 2025](https://aclanthology.org/2025.emnlp-main.1381/) | SemVink 通过调整输入尺度帮助 VLM 读出错觉图像中的隐藏文字。HC-Bench 的文字子集可单独评测识别效果。 | `hidden/adversarial`, `synthetic-hard`, `recognition` | [GitHub](https://github.com/johnnyZeppelin/vlm-semvink) |
| VACoT | [VACoT: Rethinking Visual Data Augmentation with VLMs](https://arxiv.org/abs/2512.02361) | arXiv 2025 | 推理时 VLM 视觉增强方法，包含 crop、denoise、enhance 和工具选择，用于困难感知和对抗 OCR。 | `hidden/adversarial`, `synthetic-hard`, `recognition` | - |

[[⬆️ 返回目录](#contents)]

---

<a id="competitions"></a>

## 🏆 竞赛

| 竞赛 | Venue / Platform & Year | 亮点 | 链接 |
|---|---|---|---|
| GlobalForms · Track A 🆕 | ICDAR 2027 | 空白 PDF 中的标签可能对应横线、复选框或一组填写区域。GlobalForms 的 Track A 要求检出字段并将标签与作答区域配对，输出可核验的表单结构和填写规则。 | [Competition Website](https://globalforms.fillmigo.com/) |
| VRD-IU 2024 Track B | IJCAI 2024 Competition | 赛题只给出表单图像和字段名，参赛者须在印刷和手写表单中找出对应的取值，提交文字框坐标与置信度。各字段类别分别计算平均精度，再取均值排名。 | [Kaggle](https://www.kaggle.com/competitions/vrd-iu2024-trackb) |
| LRLPR 2027 | ICDAR 2027 Competition | 参赛者从单张低分辨率监控图或连续五帧中读出车牌，提交完整号码和置信度。两个赛道分别按盲测集上的整牌精确匹配率排名，同分时比较正确与错误预测的平均置信度之差。 | [Competition Website](https://icdar27lrlpr.github.io/) |
| MuseumSCAT | CVNH @ ECCV 2026 | 从博物馆标本标签上转写采集日期和地点，难点包括字迹褪色和手写、印刷文字混排。评测按置信度从高到低纳入预测，用归一化编辑距离衡量转写误差。两个字段的风险–覆盖率曲线下面积（AURC）取平均，越低越好。 | [Kaggle](https://www.kaggle.com/competitions/museumscat-specimen-collection-annotation-task) |
| CMMHWR26 | ICDAR 2026 Competition | 参赛者按行转写中世纪手稿，以字符和词错误率评测。第一项取法语、拉丁语和西班牙语的宏平均，另两项分别用奥克语和捷克语测试跨语言泛化。 | [Competition Website](https://cmmhwr26.inria.fr) |
| TROGS-26 | ICDAR 2026 Competition | 参赛者从纸质拓本的扫描图中转写古希腊铭文，按字符错误率排名。训练集含 224 份标注拓本，每份在两个相互垂直的光照方向下各扫描一次，共 448 张图。 | [Competition Website](https://www.science.smith.edu/~nhowe/contest/trogs26.html) |
| Seal Title 2023 | ICDAR 2023 Competition | 印章标题文字在公文与金融场景随处可见,却长期被成熟 OCR 技术忽视。任务需在多样印章形状、弯曲文本、背景噪声与文字重叠下读出印章文字。赛事提供专门的基准数据与榜单,推动这一 hard OCR 场景的研究。 | [RRC Page](https://rrc.cvc.uab.es/?ch=20) |
| SVRD 2023 | ICDAR 2023 Competition | 视觉富文档的结构化文本抽取是 Document AI 核心方向,但既有基准场景有限、且只评测流水线子模块。SVRD 赛事设两条赛道推进端到端抽取,并提供针对完整方案的基准与榜单。 | [RRC Page](https://rrc.cvc.uab.es/?ch=21) |
| DataMFM · Document Parsing | CVPR Workshop 2026 | 参赛者将 89 份文档的 1,005 张页面图按阅读顺序还原为 Markdown，每份文档提交一个文件。评测分别核对正文、表格、公式和阅读顺序。 | [Competition Website](https://datamfm.github.io/challenge.html) |
| Handwritten to Data: Ukrainian OCR | Kaggle 2026 | 参赛者在乌克兰语手写和印刷混排的文档中标出各区域，判断类别并转写原文。区域和整页转写分别占总分的 30% 和 50%，其余分数来自检测和分类。 | [Kaggle](https://www.kaggle.com/competitions/handwritten-to-data) |
| HTR-Simancas · Track 1 | ICDAR 2025 | 参赛者将 16 世纪西班牙档案的手写页面转写为纯文本。评测按页计算词袋错误率（bWER），核对漏词、多词和错词，忽略词序与位置。 | [Competition Website](https://prhlt-carabela.prhlt.upv.es/simancasContest/) |
| Indic Handwritten Document Recognition | ICDAR 2025 | 跨多种脚本和版面的 Indic 页面级手写识别 | [Competition Website](https://ilocr.iiit.ac.in/icdar_2025_Indic_HDR/) |
| FEST: Few-shot Text-line Segmentation of Ancient Handwritten Documents | ICDAR 2025 | 面向古代手写文档的低标注文本行分割 | [Competition Website](https://ai4ch.uniud.it/FESTcompICDAR25/) |
| Historical Map Text Detection, Recognition, and Linking | ICDAR 2025 | 旋转、弯曲、低质量历史地图文本，以及词到短语链接 | [RRC Page](https://rrc.cvc.uab.es/?ch=32) |
| MLT-RSTR · Tasks A, C, D | ICDAR 2025 | 参赛者在多语种路侧图像中定位单词。A 评词框检测，C 同时核对词框和语种，D 要求定位并转写每个单词。 | [Competition Website](https://ilocr.iiit.ac.in/icdar_2025_MLT-RSTR/) |
| Glyph Detection in 15th-Century European Printed Documents | ICDAR 2025 | 15 世纪欧洲早期印刷文档中的历史字形检测与识别 | [Competition Website](https://lme.tf.fau.de/competitions/icdar-2025-competition-on-glyph-detection-in-15th-century-european-printed-documents/) |
| HWD · Tasks A, B | ICDAR 2024 | A 要求识别裁剪出的手写单词，B 要求按阅读顺序转写整页手稿。两项分别考查局部字形识别和跨行连续阅读。 | [Competition Website](https://ilocr.iiit.ac.in/icdar_2024_hwd/) |
| Reading Documents Through Aria Glasses | ICDAR 2024 | 低分辨率可穿戴相机文档 OCR、阅读顺序和页面阅读 | [Competition Website](https://ilocr.iiit.ac.in/icdar_2024_rdtag/) |
| Historical Map Text Detection, Recognition, and Linking | ICDAR 2024 | 历史地图 OCR 与文本链接 | [RRC Page](https://rrc.cvc.uab.es/?ch=28) |
| Historical Ciphers | ICDAR 2024 | 具有特殊符号的历史手写密码识别 | [RRC Page](https://rrc.cvc.uab.es/?ch=27) |
| Indic Handwriting Text Recognition | ICDAR 2023 | 十种 Indic 语言，覆盖连写字符、手写变化和非结构化书写 | [Competition Website](https://ilocr.iiit.ac.in/ihtr/) |
| HierText: Hierarchical Text Detection and Recognition | ICDAR 2023 | 自然图像中的层级文本检测、识别和版面分析 | [Google Research](https://research.google/pubs/icdar-2023-competition-on-hierarchical-text-detection-and-recognition/) |
| CROHME · Offline and Bimodal | ICDAR 2023 | 离线组从图像识别手写数学公式，双模态组还提供书写轨迹。两组均核对数学符号及其二维关系，如上下标和分式结构。 | [Competition Website](https://zenodo.org/records/8428035) |

[[⬆️ 返回顶部](#contents)]

<a id="contact-us"></a>

## 📮 联系我们

如果你有问题、建议，或希望讨论潜在合作，欢迎联系：

- Linhan Cao: `caolinhan@sjtu.edu.cn`
- Siyuan Li: `kongfu.lsy@antgroup.com`
- Jun Lan: `yelan.lj@antgroup.com`
