<!-- 本文件由 scripts/render.py 自动生成，请修改 data/*.yaml，不要直接编辑 -->
# Awesome Origen

[English](README.md)

Origen 关注的前沿技术、工程实践与工具精选。每一项都写明了**我们为什么关注它**，并用技术雷达标注团队态度。

🌐 可搜索、可筛选的交互式雷达：**https://origen-ae.github.io/awesome-origen/?lang=zh**

共 **107** 个项目： [🔭 前沿 18](docs/frontier.zh-CN.md) · [📐 实践 11](docs/practice.zh-CN.md) · [🛠 工具 78](docs/tool.zh-CN.md) · [🎯 按雷达查看](docs/radar.zh-CN.md)

- 类型: 🔭 **前沿**: 前沿模型、研究代码、论文合集 · 📐 **实践**: 工程实践、Cookbook、参考实现、教程 · 🛠 **工具**: 可直接使用的框架、平台、库
- 雷达: **采用** (adopt): 已在项目中使用，推荐默认选型 · **试用** (trial): 值得在真实项目中小范围试用 · **评估** (assess): 值得关注和调研，尚未实践 · **暂缓** (hold): 不再推荐（停更、被替代或不适配）

## 目录

- [AI Native](#ai-native) (32) — Agent、LLM 应用工程与 AI 基础设施
- [Ontology 与知识图谱](#ontology) (19) — 本体建模、语义网、图数据库、GraphRAG
- [VLM 视觉语言模型](#vlm) (15) — 多模态大模型、视觉基础模型、训练与评测
- [遥感与地理空间](#remote-sensing) (21) — 遥感基础模型、遥感智能解译、地理空间数据基础设施
- [知识库与 RAG](#knowledge-base) (20) — RAG 引擎、文档解析、向量数据库、知识库应用

<a id="ai-native"></a>

## AI Native

> Agent、LLM 应用工程与 AI 基础设施

### Agent 框架与编排

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [microsoft/autogen](https://github.com/microsoft/autogen) | 🛠 工具 | 评估 | 多 Agent 对话式协作框架 | 61.2k | 2026-04-15 |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 🛠 工具 | 评估 | 基于角色的多 Agent 协作 | 59.0k | 2026-09-26 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 🛠 工具 | 评估 | 有状态、可持久化的 Agent 图编排 | 42.3k | 2026-09-26 |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | 🛠 工具 | 评估 | 轻量多 Agent 框架，handoff / guardrail 设计值得参考 | 29.7k | 2026-09-25 |

### AI 编程与自主 Agent

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 🛠 工具 | 评估 | 为编程 Agent 补齐技能、记忆与安全的增强套件 | 317.7k | 2026-12-01 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 🛠 工具 | 评估 | DeepSeek 官方开源的插件化 Agent 运行框架 | 291.6k | 2026-12-05 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 🛠 工具 | 评估 | 自带技能学习闭环的自进化自主 Agent | 268.8k | 2026-12-07 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 📐 实践 | 评估 | 约束 AI 编程 Agent 过度设计的技能包 | 206.0k | 2026-11-22 |
| [stablyai/orca](https://github.com/stablyai/orca) | 🛠 工具 | 评估 | 并行编排多个编程 Agent 的 Agent IDE | 160.2k | 2026-12-07 |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 🛠 工具 | 评估 | 终端 AI 编程 Agent，skill / hook / MCP 扩展体系 | 148.2k | 2026-09-26 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 🛠 工具 | 评估 | 让 Agent 操作浏览器 | 116.4k | 2026-09-26 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 🛠 工具 | 评估 | 开源自主软件工程 Agent | 89.2k | 2026-09-26 |

### MCP 与工具生态

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 🛠 工具 | 评估 | 把网页转成 Agent 可用的结构化数据 | 217.6k | 2026-12-06 |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 🛠 工具 | 评估 | MCP 官方参考 Server 集合 | 90.6k | 2026-09-22 |
| [EtienneLescot/n8n-as-code](https://github.com/EtienneLescot/n8n-as-code) | 🛠 工具 | 评估 | 为 AI Agent 提供 n8n 上下文与 GitOps 工作流 | 1.7k | 2026-12-05 |

### LLM 应用平台

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | 🛠 工具 | 评估 | 工作流自动化，内置 AI 节点 | 206.0k | 2026-09-26 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 🛠 工具 | 评估 | 自主 Agent 开山项目，现为可自托管的 Agent 平台 | 188.3k | 2026-12-07 |
| [langgenius/dify](https://github.com/langgenius/dify) | 🛠 工具 | 评估 | 可视化 LLM 应用 / 工作流平台 | 157.2k | 2026-09-26 |

### 推理与部署

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | 🛠 工具 | 评估 | 本地模型一键运行 | 181.8k | 2026-09-25 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 🛠 工具 | 评估 | 高吞吐 LLM 推理服务 | 92.7k | 2026-09-26 |
| [sgl-project/sglang](https://github.com/sgl-project/sglang) | 🛠 工具 | 评估 | 高性能推理框架，结构化输出强 | 36.4k | 2026-09-26 |
| [Neywa-Labs/mlx-vlm](https://github.com/Neywa-Labs/mlx-vlm) | 🛠 工具 | 评估 | Apple 芯片上本地运行与微调多模态模型 | 6.0k | 2026-12-06 |
| [off-grid-ai/OGAM](https://github.com/off-grid-ai/OGAM) | 🛠 工具 | 评估 | 手机与 Mac 端全离线多模态 AI 套件 | 3.8k | 2026-12-05 |

### 观测、评测与网关

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 🛠 工具 | 评估 | Agent 上下文压缩层，显著降低 token 成本 | 81.6k | 2026-12-06 |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 🛠 工具 | 评估 | 统一多模型调用的网关 | 59.6k | 2026-09-26 |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | 🛠 工具 | 评估 | LLM 调用链观测、评测与 Prompt 管理 | 35.1k | 2026-09-26 |

### 工程实践与学习资料

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 📐 实践 | 评估 | 大量可运行的 Agent 与 RAG 应用范例合集 | 147.1k | 2026-12-05 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | 📐 实践 | 评估 | 从原理到实战的系统化中文智能体教程 | 89.0k | 2026-12-06 |
| [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | 📐 实践 | 评估 | LLM 系统学习路线 | 83.1k | 2026-02-05 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 📐 实践 | 评估 | Prompt / Context 工程指南 | 78.6k | 2026-03-11 |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | 📐 实践 | 评估 | OpenAI 官方工程实践示例 | 76.2k | 2026-09-26 |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | 📐 实践 | 评估 | Claude 官方工程实践示例 | 53.0k | 2026-09-24 |

<a id="ontology"></a>

## Ontology 与知识图谱

> 本体建模、语义网、图数据库、GraphRAG

### 本体建模与语义网

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies) | 🛠 工具 | 评估 | 生产本体变更的规划、验证与回滚 | 3.2k | 2026-12-04 |
| [RDFLib/rdflib](https://github.com/RDFLib/rdflib) | 🛠 工具 | 评估 | Python RDF / SPARQL 基础库 | 2.5k | 2026-09-23 |
| [HelixDB/helix-foundry](https://github.com/HelixDB/helix-foundry) | 🛠 工具 | 评估 | Agent 自动构建企业本体，对标 Palantir | 2.4k | 2026-12-06 |
| [openbkn-ai/bkn-foundry](https://github.com/openbkn-ai/bkn-foundry) | 🛠 工具 | 评估 | 把本体业务语义落地为 Agent 可执行的运行时服务 | 2.1k | 2026-12-06 |
| [protegeproject/protege](https://github.com/protegeproject/protege) | 🛠 工具 | 评估 | 经典 OWL 本体编辑器 | 1.5k | 2026-09-25 |
| [linkml/linkml](https://github.com/linkml/linkml) | 🛠 工具 | 评估 | 用 YAML 定义数据模型 / 本体，可生成多种 schema | 632 | 2026-09-25 |

### 图数据库与三元组存储

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [neo4j/neo4j](https://github.com/neo4j/neo4j) | 🛠 工具 | 评估 | 主流属性图数据库 | 17.3k | 2026-09-22 |
| [oxigraph/oxigraph](https://github.com/oxigraph/oxigraph) | 🛠 工具 | 评估 | Rust 实现的轻量 SPARQL 图数据库 | 2.0k | 2026-09-24 |
| [apache/jena](https://github.com/apache/jena) | 🛠 工具 | 评估 | Java 语义网框架 + Fuseki 三元组存储 | 1.5k | 2026-09-23 |

### GraphRAG 与 Agent 记忆

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 🛠 工具 | 评估 | 把代码库转为知识图谱供编程 Agent 查询 | 157.8k | 2026-12-06 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 🛠 工具 | 评估 | 为编程 Agent 提供跨会话持久记忆 | 122.0k | 2026-12-06 |
| [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) | 🔭 前沿 | 评估 | 轻量 GraphRAG，支持增量更新 | 39.9k | 2026-09-26 |
| [microsoft/graphrag](https://github.com/microsoft/graphrag) | 🔭 前沿 | 评估 | 基于知识图谱的 RAG | 36.1k | 2026-09-24 |
| [getzep/graphiti](https://github.com/getzep/graphiti) | 🛠 工具 | 评估 | 时序知识图谱，适合做 Agent 记忆 | 31.2k | 2026-09-26 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 🛠 工具 | 评估 | 知识图谱式 Agent 记忆层 | 31.0k | 2026-09-26 |
| [semantica-agi/semantica](https://github.com/semantica-agi/semantica) | 🛠 工具 | 评估 | 带本体与溯源的上下文图谱，支撑可信企业 AI | 15.0k | 2026-12-06 |
| [OpenSPG/KAG](https://github.com/OpenSPG/KAG) | 🔭 前沿 | 评估 | 知识增强生成，逻辑推理问答 | 9.1k | 2026-01-28 |
| [deeplethe/utopia](https://github.com/deeplethe/utopia) | 🛠 工具 | 评估 | 双时态本体知识底座，供企业 Agent 可信决策 | 9.0k | 2026-12-07 |
| [trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) | 🛠 工具 | 评估 | 基于本体与超图的可治理 Agent 知识底座 | 3.5k | 2026-12-06 |

<a id="vlm"></a>

## VLM 视觉语言模型

> 多模态大模型、视觉基础模型、训练与评测

### 开源 VLM 模型

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [OpenBMB/MiniCPM-V](https://github.com/OpenBMB/MiniCPM-V) | 🔭 前沿 | 评估 | 端侧可部署的 VLM | 26.5k | 2026-09-08 |
| [haotian-liu/LLaVA](https://github.com/haotian-liu/LLaVA) 💤一年未更新 | 🔭 前沿 | 评估 | 视觉指令微调的奠基工作 | 25.0k | 2024-08-12 |
| [QwenLM/Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) | 🔭 前沿 | 评估 | 通义千问多模态模型 | 20.0k | 2026-01-30 |
| [OpenGVLab/InternVL](https://github.com/OpenGVLab/InternVL) 💤一年未更新 | 🔭 前沿 | 评估 | 书生多模态模型系列 | 10.2k | 2025-09-22 |
| [deepseek-ai/DeepSeek-VL2](https://github.com/deepseek-ai/DeepSeek-VL2) 💤一年未更新 | 🔭 前沿 | 评估 | MoE 架构 VLM | 5.4k | 2025-02-26 |

### 视觉基础模型（分割 / 检测）

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [facebookresearch/sam2](https://github.com/facebookresearch/sam2) | 🔭 前沿 | 评估 | 图像与视频的通用分割 | 19.9k | 2026-05-30 |
| [IDEA-Research/GroundingDINO](https://github.com/IDEA-Research/GroundingDINO) 💤一年未更新 | 🔭 前沿 | 评估 | 开放词汇目标检测 | 10.6k | 2024-08-12 |

### 训练、微调与评测

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [hiyouga/LlamaFactory](https://github.com/hiyouga/LlamaFactory) | 🛠 工具 | 评估 | 一站式 LLM / VLM 微调 | 75.0k | 2026-09-14 |
| [modelscope/ms-swift](https://github.com/modelscope/ms-swift) | 🛠 工具 | 评估 | 魔搭大模型 / 多模态训练框架 | 15.7k | 2026-09-26 |
| [CVHub520/X-AnyLabeling](https://github.com/CVHub520/X-AnyLabeling) | 🛠 工具 | 评估 | 集成 SAM 与 VLM 的多模态智能标注工具 | 11.1k | 2026-11-26 |
| [jingyaogong/minimind-v](https://github.com/jingyaogong/minimind-v) | 📐 实践 | 评估 | 从零训练超小 VLM 的极简教程 | 9.0k | 2026-10-27 |
| [EvolvingLMMs-Lab/lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval) | 🛠 工具 | 评估 | 多模态大模型统一评测框架，结果可复现 | 4.5k | 2026-12-01 |
| [open-compass/VLMEvalKit](https://github.com/open-compass/VLMEvalKit) | 🛠 工具 | 评估 | VLM 评测工具集 | 4.4k | 2026-09-24 |

### 论文与资料合集

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [BradyFU/Awesome-Multimodal-Large-Language-Models](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models) | 🔭 前沿 | 评估 | 多模态大模型论文追踪 | 18.0k | 2026-09-18 |
| [jingyi0000/VLM_survey](https://github.com/jingyi0000/VLM_survey) | 🔭 前沿 | 评估 | TPAMI 综述配套的视觉任务 VLM 论文索引 | 3.1k | 2026-11-16 |

<a id="remote-sensing"></a>

## 遥感与地理空间

> 遥感基础模型、遥感智能解译、地理空间数据基础设施

### 遥感基础模型与遥感 VLM

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [torchgeo/terratorch](https://github.com/torchgeo/terratorch) | 🛠 工具 | 评估 | 地理空间基础模型（Prithvi 等）微调工具 | 864 | 2026-09-25 |
| [mbzuai-oryx/GeoChat](https://github.com/mbzuai-oryx/GeoChat) 💤一年未更新 | 🔭 前沿 | 评估 | 遥感领域 VLM | 757 | 2024-11-28 |
| [ChenDelong1999/RemoteCLIP](https://github.com/ChenDelong1999/RemoteCLIP) 💤一年未更新 | 🔭 前沿 | 评估 | 遥感视觉-语言基础模型 | 594 | 2024-06-27 |

### 遥感深度学习工具

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [obss/sahi](https://github.com/obss/sahi) | 🛠 工具 | 评估 | 切片推理提升大幅影像中小目标检测效果 | 5.6k | 2026-12-07 |
| [torchgeo/torchgeo](https://github.com/torchgeo/torchgeo) | 🛠 工具 | 评估 | PyTorch 地理空间数据集 / 采样器 / 模型 | 4.2k | 2026-09-25 |
| [opengeos/segment-geospatial](https://github.com/opengeos/segment-geospatial) | 🛠 工具 | 评估 | SAM 用于遥感影像分割 | 4.1k | 2026-09-21 |
| [opengeos/geoai](https://github.com/opengeos/geoai) | 🛠 工具 | 评估 | 遥感影像深度学习的一站式工具包 | 3.5k | 2026-12-05 |
| [azavea/raster-vision](https://github.com/azavea/raster-vision) | 🛠 工具 | 评估 | 卫星与航空影像端到端深度学习框架 | 2.2k | 2026-12-03 |
| [open-mmlab/mmrotate](https://github.com/open-mmlab/mmrotate) 💤一年未更新 | 🛠 工具 | 评估 | 旋转目标检测（遥感常用） | 2.2k | 2024-09-28 |

### 地理空间数据基础设施

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [OSGeo/gdal](https://github.com/OSGeo/gdal) | 🛠 工具 | 评估 | 栅格 / 矢量数据处理基石 | 6.1k | 2026-09-22 |
| [gee-community/geemap](https://github.com/gee-community/geemap) | 🛠 工具 | 评估 | 用 Python 交互式调用 GEE 做遥感分析 | 4.1k | 2026-12-06 |
| [opengeos/leafmap](https://github.com/opengeos/leafmap) | 🛠 工具 | 评估 | Notebook 里的交互式地图分析 | 3.8k | 2026-09-21 |
| [opengeos/RustGIS](https://github.com/opengeos/RustGIS) | 🛠 工具 | 评估 | 纯 Rust 编写的高性能跨平台开源 GIS | 3.3k | 2026-12-07 |
| [rasterio/rasterio](https://github.com/rasterio/rasterio) | 🛠 工具 | 评估 | Pythonic 栅格数据读写 | 2.6k | 2026-09-26 |
| [developmentseed/titiler](https://github.com/developmentseed/titiler) | 🛠 工具 | 评估 | 动态瓦片服务（COG / STAC） | 1.2k | 2026-09-23 |
| [stac-utils/pystac](https://github.com/stac-utils/pystac) | 🛠 工具 | 评估 | STAC 时空资产目录标准 | 464 | 2026-09-21 |

### 论文与资料合集

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [satellite-image-deep-learning/techniques](https://github.com/satellite-image-deep-learning/techniques) | 📐 实践 | 评估 | 卫星影像深度学习技术汇总 | 10.3k | 2026-09-19 |
| [sacridini/Awesome-Geospatial](https://github.com/sacridini/Awesome-Geospatial) | 📐 实践 | 评估 | 地理空间工具与数据源的全景索引 | 5.4k | 2026-11-18 |
| [wenhwu/awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection) | 🔭 前沿 | 评估 | 遥感变化检测数据集与方法的系统汇总 | 2.4k | 2026-09-09 |
| [Jack-bo1220/Awesome-Remote-Sensing-Foundation-Models](https://github.com/Jack-bo1220/Awesome-Remote-Sensing-Foundation-Models) | 🔭 前沿 | 评估 | 遥感基础模型论文合集 | 1.9k | 2026-05-07 |
| [satellite-image-deep-learning/datasets](https://github.com/satellite-image-deep-learning/datasets) | 🔭 前沿 | 评估 | 遥感深度学习数据集汇总，便于选型 | 1.2k | 2026-12-05 |

<a id="knowledge-base"></a>

## 知识库与 RAG

> RAG 引擎、文档解析、向量数据库、知识库应用

### RAG 引擎与框架

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 🛠 工具 | 评估 | 深度文档理解的 RAG 引擎 | 91.3k | 2026-09-26 |
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | 🛠 工具 | 评估 | 数据接入与检索框架 | 52.3k | 2026-09-25 |
| [deepset-ai/haystack](https://github.com/deepset-ai/haystack) | 🛠 工具 | 评估 | 生产级 RAG / 搜索管线 | 26.6k | 2026-09-25 |

### 文档解析

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | 🛠 工具 | 评估 | Office / PDF 等文件转 Markdown | 187.1k | 2026-09-21 |
| [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 🛠 工具 | 评估 | 多语种 OCR 与版面分析 | 90.2k | 2026-09-16 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 🛠 工具 | 评估 | 把网页转成适合 RAG 的干净 Markdown | 88.6k | 2026-11-30 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 🛠 工具 | 评估 | PDF → Markdown，公式 / 表格识别强 | 80.7k | 2026-09-24 |
| [docling-project/docling](https://github.com/docling-project/docling) | 🛠 工具 | 评估 | IBM 文档解析与转换 | 68.0k | 2026-09-25 |
| [datalab-to/marker](https://github.com/datalab-to/marker) | 🛠 工具 | 评估 | 高精度高吞吐的文档转 Markdown，适合 RAG 入库 | 41.2k | 2026-12-04 |
| [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) | 🛠 工具 | 评估 | 高精度 PDF 解析，带坐标便于 RAG 溯源 | 30.4k | 2026-12-03 |
| [datalab-to/surya](https://github.com/datalab-to/surya) | 🛠 工具 | 评估 | 轻量多语种 OCR 与版面分析，适合文档入库前解析 | 21.7k | 2026-12-04 |
| [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) | 🛠 工具 | 评估 | 主流文档 ETL，多格式转为 LLM 可用数据 | 15.8k | 2026-12-06 |
| [datalab-to/chandra](https://github.com/datalab-to/chandra) | 🔭 前沿 | 评估 | 擅长表格、表单与手写体的前沿 OCR 模型 | 12.8k | 2026-12-04 |

### 向量数据库

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [milvus-io/milvus](https://github.com/milvus-io/milvus) | 🛠 工具 | 评估 | 分布式向量数据库 | 46.3k | 2026-09-26 |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | 🛠 工具 | 评估 | Rust 向量数据库，过滤检索强 | 34.8k | 2026-09-26 |

### 知识库应用

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 🛠 工具 | 评估 | 自托管 AI 对话 + 知识库界面 | 153.2k | 2026-09-26 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | 🛠 工具 | 评估 | 一体化私有知识库应用 | 66.5k | 2026-09-26 |
| [labring/FastGPT](https://github.com/labring/FastGPT) | 🛠 工具 | 评估 | 知识库问答 + 工作流编排 | 29.7k | 2026-09-25 |
| [yuezhiai/jonex](https://github.com/yuezhiai/jonex) | 🛠 工具 | 评估 | 本体驱动的企业知识引擎，打通多模态解析与检索 | 1.9k | 2026-12-04 |

### RAG 工程实践

| 项目 | 类型 | 雷达 | 为什么关注 | ⭐ | 最近推送 |
|---|---|---|---|---|---|
| [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) | 📐 实践 | 评估 | RAG 进阶技巧 Notebook 合集 | 29.6k | 2026-09-21 |

## 贡献

见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。最简单的方式：用 **推荐项目 / Recommend a project** 模板新建 issue 并贴上 GitHub 链接，或者在本仓库中使用 Claude Code 的 `/curate add <url>`。
