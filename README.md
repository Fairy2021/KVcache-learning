# Learn KV Cache — 以 vLLM 为例
 https://fairy2021.github.io/KVcache-learning/
> 本教程采用与 [Learn Hermes Agent](https://github.com/Fairy2021/Hermes-learning) 相同的交互式设计风格，
> 聚焦 **KV Cache（Key-Value Cache）** 的原理与实现，以 **vLLM** 的 PagedAttention 为主线深度讲解。

---

## 这是什么

一份从原理到实践的 KV Cache 交互式学习指南。共 13 章，按 4 个阶段组织：

| 阶段 | 章节 | 主题 |
|------|------|------|
| 🔵 **核心概念** | s00–s03 | 自注意力回顾、KV Cache 定义、传统实现的问题 |
| 🩷 **vLLM 深度** | s04–s07 | vLLM 架构、PagedAttention、Block Manager、调度策略 |
| 🟡 **优化技术** | s08–s10 | Prefix Caching、量化 KV Cache、分布式管理 |
| 🟢 **实践与对比** | s11–s13 | 配置调优指南、系统对比（TRT-LLM/SGLang/TGI）、监控调试 |

## 核心知识

- **KV Cache** = 用显存换时间，缓存历史 K/V 避免重复计算
- **PagedAttention** = 用虚拟内存的分页思想管理 KV Cache，解决碎片和浪费
- **vLLM** = 目前最流行的 LLM 推理引擎，PagedAttention 的诞生地
- **FP8 量化** = KV Cache 显存减半，精度损失极小

## 项目结构

```
kvcache-learning/
├── index.html       # 完整交互式页面（纯 HTML + CSS + JS）
└── README.md        # 本文件
```

## 相关链接

- **vLLM 论文：** [https://arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180) (PagedAttention, SOSP 2023)
- **vLLM 源码：** [https://github.com/vllm-project/vllm](https://github.com/vllm-project/vllm)
- **vLLM 文档：** [https://docs.vllm.ai](https://docs.vllm.ai)
- **Hermes Learning（本教程设计参考）：** [https://github.com/Fairy2021/Hermes-learning](https://github.com/Fairy2021/Hermes-learning)
- **Learn Claude Code（原始设计参考）：** [https://learn.shareai.run/zh/s05/](https://learn.shareai.run/zh/s05/)
