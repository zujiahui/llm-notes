---
title: 《Inference Engineering》全书精读 · 目录
stage: 3
stage_name: Inference Engineering 全书精读
source_title: Inference Engineering
source_file: Inference Engineering.pdf
tags:
  - 精读
  - Inference-Engineering
  - 推理
  - 部署
  - 面试
  - MOC
  - 索引
---

# 《Inference Engineering》全书精读 · 目录

> 书名：*Inference Engineering*（Philip Kiely，Baseten Books，2026）
> 本地 PDF：`personal/Inference Engineering.pdf`（259 页）
> 本目录是这本书的**逐章精读**：每个章节一篇文档，公式展开、配原书截图、讲清"为什么这么设计"。

## 全书地图

| 文档 | 章节 | 一句话 |
|---|---|---|
| [00-序言](00-序言.md) | Preface | 为什么推理工程是个新领域，三层栈 + 六大技术 |
| [01-推理](01-Chapter0-推理.md) | Ch0 | 推理的三层栈（Runtime/Infrastructure/Tooling） |
| [02-前提](02-Chapter1-前提.md) | Ch1 | 优化前先想清楚"最好"是什么，选模型是最重要决策 |
| [03-模型](03-Chapter2-模型.md) | Ch2 | 注意力方程、算术强度手算、Roofline 判断瓶颈 |
| [04-硬件](04-Chapter3-硬件.md) | Ch3 | GPU 架构、带宽阶梯、互联、代际 |
| [05-软件](05-Chapter4-软件.md) | Ch4 | CUDA → PyTorch → 三大引擎 → Dynamo |
| [06-技术](06-Chapter5-技术.md) | Ch5 | 量化/投机/缓存/并行/拆解五大技术 |
| [07-多模态](07-Chapter6-多模态.md) | Ch6 | VLM/Embedding/ASR/TTS/图像/视频 |
| [08-生产](08-Chapter7-生产.md) | Ch7 | 容器化/扩缩容/多云/部署/客户端 |
| [09-术语表](09-附录A-术语表.md) | 附录A | 推理工程术语速查 |
| [10-推荐阅读](10-附录B-推荐阅读.md) | 附录B | 分主题的进一步阅读清单 |

## 阅读建议

1. **零基础**：按顺序 00 → 01 → 02 → 03 读，先建立"推理是什么 + 瓶颈在哪"的框架。
2. **想深入技术**：03（模型/瓶颈）和 06（五大技术）是核心，05（软件）是落地工具。
3. **要上生产**：08（生产）+ 04（硬件）是必读。
4. **随手查**：09 术语表是速查字典。

## 全书一条主线

> **推理 = 让生成式模型更快、更便宜、更可靠，且不牺牲质量。**
> 核心心法只有一句：**你能引入的约束越多，能拿到的性能越好。**
> 全书所有优化（量化、投机、并行、拆解、MoE、kernel fusion）都是这条心法的实例。


---

## 阅读导航与关联

- [[大模型算法岗学习/学习笔记总览|学习笔记总览]]
- [[大模型算法岗学习/阶段3-推理与部署/3.5-推理部署前沿|推理与部署主线]]
