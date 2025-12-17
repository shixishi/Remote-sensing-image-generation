# Spatio-temporal controllable remote sensing image generation method explicitly guided by geography-meta information

**[Paper Title]** Spatio-temporal controllable remote sensing image generation method explicitly guided by geography-meta information  
**[Chinese Title]** 地理元信息显式引导的时空可控遥感影像生成方法

---

## 📢 News & Status

> **Note:** This paper has been submitted to **[Acta Geodaetica et Cartographica Sinica]（测绘学报）** and is currently under review. 
>
> The complete source code will be made **available immediately after the paper is accepted**. Please star ⭐ this repository to stay updated!

---

## 📖 Abstract

The visual appearance of land cover objects in remote sensing images is significantly influenced by seasonal evolution and regional differences. Enhancing the spatio-temporal controllability of generation models to accurately reproduce object features under specific spatio-temporal contexts remains a critical challenge. Existing research lacks effective mechanisms for encoding and guiding generation using numerical geographic meta-information (e.g., sampling time, geographical coordinates), making it difficult to accurately model the precise mapping between spatio-temporal conditions and the visual appearance of land cover objects.

To address this problem, this paper proposes a framework for **spatio-temporal controllable remote sensing image generation**. 

1.  **Continuous Structured Encoding Strategy:** We design a strategy that transforms diverse types of discrete geographic meta-information into highly discriminative structured feature embeddings through frequency encoding and independent projections.
2.  **Joint Guidance Module:** We construct a module based on a decoupled attention mechanism. This employs parallel attention branches to facilitate deep interaction between spatio-temporal and visual features, effectively leveraging the constraining role of spatio-temporal information without interfering with text-guided generation.
3.  **Efficient Fine-tuning:** Utilizing a Low-Rank Adaptation (LoRA) strategy to freeze base model parameters, achieving efficient domain knowledge transfer while preserving foundational generation capabilities.

Experiments on a large-scale dataset covering seven typical regions in China demonstrate that the proposed method outperforms state-of-the-art methods by **46.69%** and **14.67%** in terms of spatio-temporal distribution consistency and structural-textural consistency, respectively.

---

*(Citation details will be updated after publication)*

---

## ✉️ Contact

If you have any questions, please feel free to open an issue or contact the authors.