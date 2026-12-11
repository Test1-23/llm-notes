# LLM 架构笔记

四篇可交互的技术长文。纯静态 HTML，无构建、无依赖、无外部资源，直接打开即可阅读。

| 篇目 | 内容 | 篇幅 |
|---|---|---|
| [注意力机制](attention-illustrated.html) | softmax(QKᵀ/√d)V 到底在算什么；稀疏 / 低秩 / 线性 / SSM 四条路各自放弃了什么 | 12 节 · 8 个交互演示 · 37 个变体 |
| [Transformer 与 decoder-only](transformer-decoder.html) | 一个 block 的内脏、残差流、FFN、因果掩码、位置编码的完整拆解 | 15 节 · 13 个交互演示 |
| [Qwen3-32B × Qwen4-35B-A3B](qwen-architectures.html) | 同一团队两代架构的逐项对照，含 KV cache 账本 | 12 节 · 7 个交互演示 |
| [n-gram：从数数到神经网络，再回到查表](ngram.html) | 统计语言模型如何被取代，又为何回到架构里（N-Grammer / Engram / PLE） | 12 节 · 6 个交互演示 |
| [Transformer 注意力（v1）](transformer-attention.html) | 早期版本，内容已被第一篇覆盖，保留存档 | 6 节 |

## 说明

- 全部为单文件 HTML，图表是手写 SVG，交互是原生 JS，**没有任何外部依赖**，也不联网。
- 支持**明暗两套配色**：默认跟随系统 `prefers-color-scheme`，左下角 ◐ 按钮手动切换，选择存在 localStorage 里。
- 内容为技术综述与个人整理，**非官方材料**；具体数值以原论文与模型卡为准。
- 文中交互演示中的网格、条形图部分为**示意**，用于表达结构关系，不构成实测数据。
- 每篇末尾都有「来源与不确定性」一节，标注哪些是官方口径、哪些是第三方推测、哪些没有公开。

## 本地打开

直接双击任意 HTML 文件，或：

```bash
python -m http.server 8000
# 然后访问 http://localhost:8000
```
