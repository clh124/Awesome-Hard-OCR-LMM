# Hard OCR scope

[简体中文](./SCOPE_CN.md) · [Back to the list](./README.md) · [Benchmarks & Datasets](./README.md#benchmarks-datasets)

**Can a vision-language model locate text, read it faithfully and recover its structure in a difficult image?** We cover methods, benchmarks, datasets and competitions from 2023 onward.

## Core criteria

The work directly studies **text perception**. Its main outputs can be checked against visible text, positions or structure in the image, including word boxes, verbatim transcriptions, reading order, table cells and formulas. The challenge comes from real-world capture and degradation, complex documents, diverse scripts and handwriting, or deliberately hidden, distorted or overlaid text. We classify papers by what makes the text hard to read, regardless of how the data was produced.

| Contribution | What qualifies |
|---|---|
| Methods | An end-to-end vision-language model (VLM) or multimodal large language model directly locates, recognizes or reconstructs text and structure from images. Model design, training and inference improvements qualify with any decoding strategy. Data construction methods qualify when they introduce a distinct technical design and experiments verify its effect on these abilities. |
| Benchmarks and datasets | Reusable image and target annotations, test sets or evaluation protocols designed to train or directly assess VLM text perception. A standalone resource can qualify on its own. |
| Competitions | Formal academic or industry tracks with a defined evaluation of difficult text recognition, localization or structural recovery. |

Methods and benchmarks (including datasets) can qualify independently. A paper appears in both sections only when both contributions qualify. For data construction work, we assess the technical contribution of the method and the reusability of the resulting dataset separately. Both sections use the same four categories of difficulty.

## Boundary notes

- **What is being measured?** Diffusion decoding can produce a transcription. OCR scores used to judge image generation, restoration or image quality measure the image or generator.
- **What is the task?** Grounding words or strokes directly tests perception. We exclude work limited to document retrieval, RAG, question answering, evidence attribution, legend reasoning or translation. In mixed tasks, text perception must be a core research question with an independently verifiable technical contribution or evaluation task.
- **Which model reads the text?** The methods section covers text perception by VLMs, including VLMs trained specifically for OCR. We exclude traditional scene text recognition (STR) networks and standalone STR networks built from pretrained VLM encoders.
- **What runs at inference?** An end-to-end model can have several internal modules. We exclude pipelines that use an external detector to crop regions for a VLM or a separate OCR engine followed by language-model correction. Only the VLM component can qualify, and only if it makes a distinct technical contribution, runs independently and is evaluated separately.
- **What is new?** We exclude survey-only papers. Running an existing benchmark or supplying incidental training samples does not qualify as a benchmark contribution. A routine fine-tuning baseline accompanying a benchmark does not qualify as a method. Leaderboard audits and small comparisons of off-the-shelf APIs alone do not qualify.
