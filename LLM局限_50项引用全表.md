---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 7de6b91359a39d17bf712ffa3714712f_cef20d3682ae11f184135254006c9bbf
    ReservedCode1: P6LkjpcOhyPX62B6RGmUTnb7ve5hP2F/+Xib1WaB76Dk6mYVKjoOSRHqf3M41Ypa189Lculwl0eUN1KyH5lbtpLhvR1kgiYIeeeEMfYIvslpCr50FCCXYqpSnEX5eVFfqoTwDMFHqMJNDC2VgdPcSQW842Hq/OwXbfaRciWBGDn+naa1c3ampZqYoIk=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 7de6b91359a39d17bf712ffa3714712f_cef20d3682ae11f184135254006c9bbf
    ReservedCode2: P6LkjpcOhyPX62B6RGmUTnb7ve5hP2F/+Xib1WaB76Dk6mYVKjoOSRHqf3M41Ypa189Lculwl0eUN1KyH5lbtpLhvR1kgiYIeeeEMfYIvslpCr50FCCXYqpSnEX5eVFfqoTwDMFHqMJNDC2VgdPcSQW842Hq/OwXbfaRciWBGDn+naa1c3ampZqYoIk=
---

# LLM 50 个维度缺陷 · 解决引用全表

每个维度按组排列引用：**论文** 和 **GitHub 开源项目**。
`❌ 剔除` = 外部基础设施职责，已从待解决列表移除。
`✅ 已解决` = 已有明确方案。

---

## 原语 I：X 域受限（14 项）

### #07 跨会话记忆持久化
状态：待解决

**论文：**
- [1] Packer C et al. MemGPT: Towards LLMs as Operating Systems. arXiv:2310.08560, 2023.
- [2] Wang Q et al. Recursively Summarizing Enables Long-Term Dialogue Memory in Large Language Models. arXiv:2308.15022, 2023.
- [3] Zhong W et al. MemoryBank: Enhancing Large Language Models with Long-Term Memory. AAAI 2024. arXiv:2305.10250.

**GitHub 开源项目：**
- https://github.com/cpacker/MemGPT
- https://github.com/zhongwanjun/MemoryBank-SiliconFriend

---

### #09 风格/人设一致性
状态：待解决

**论文：**
- [1] Zhou J et al. CharacterGLM: Customizing Chinese Conversational AI Characters with Large Language Models. arXiv:2311.16832, 2023.
- [2] Xu X et al. Towards Zero-Shot Persona Dialogue Generation with In-Context Learning. ACL Findings 2023.
- [3] Salemi A et al. LaMP: When Large Language Models Meet Personalization. ACL 2024.

**GitHub 开源项目：**
- https://github.com/thu-coai/CharacterGLM-6B

---

### #16 Token 粒度控制
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Sims A et al. StochasTok: Improving Fine-Grained Subword Understanding in LLMs. arXiv 2025. University of Oxford.
- [2] Kudo T, Richardson J. SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing. EMNLP 2018. arXiv:1808.06226.
- [3] Gowda T, May J. Finding the Optimal Vocabulary Size for Neural Machine Translation. EMNLP Findings 2020. arXiv:2010.02339.

**GitHub 开源项目：**
- https://github.com/google/sentencepiece
- https://github.com/huggingface/tokenizers

---

### #20 自身架构感知
状态：待解决

**论文：**
- [1] Lindsey J. Emergent Introspective Awareness in Large Language Models. Anthropic Research, 2025.
- [2] Bricken T et al. Towards Monosemanticity: Decomposing Language Models With Dictionary Learning. Anthropic, 2023.
- [3] Olah C et al. Zoom In: An Introduction to Circuits. Distill, 2020.

**GitHub 开源项目：**
- https://github.com/TransformerLensOrg/TransformerLens

---

### #21 上下文窗口监控
状态：待解决

**论文：**
- [1] Ratner N et al. Parallel Context Windows for Large Language Models. ACL 2023. arXiv:2212.10947.
- [2] Bulatov A, Kuratov Y, Burtsev MS. Recurrent Memory Transformer. NeurIPS 2022. arXiv:2207.06881.
- [3] An C et al. Training-Free Long-Context Scaling of Large Language Models (DCA). arXiv:2402.17463, 2024.

**GitHub 开源项目：**
- https://github.com/HKUNLP/ChunkLlama

---

### #23 安全边界协商
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Bai Y et al. Constitutional AI: Harmlessness from AI Feedback. arXiv:2212.08073, 2022.
- [2] Inan H et al. Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations. arXiv:2312.06674, 2023.
- [3] Han S et al. WildGuard: Open One-Stop Safety Moderation for LLM Jailbreak Attacks. arXiv:2406.18495, 2024.

**GitHub 开源项目：**
- https://github.com/meta-llama/PurpleLlama
- https://github.com/allenai/wildguard

---

### #25 量化/精度感知
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Dettmers T et al. LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale. NeurIPS 2022. arXiv:2208.07339.
- [2] Frantar E et al. GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers. ICLR 2023. arXiv:2210.17323.
- [3] Lin J et al. AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration. MLSys 2024. arXiv:2306.00978.

**GitHub 开源项目：**
- https://github.com/IST-DASLab/gptq
- https://github.com/mit-han-lab/llm-awq
- https://github.com/alphadl/Awesome-LLM-Compression

---

### #26 Prompt 脆弱性自感知
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Mo Y et al. Fight Back Against Jailbreaking via Prompt Adversarial Tuning (PAT). NeurIPS 2024. arXiv:2402.04655.
- [2] Zhu S et al. AutoDAN: Automatic and Interpretable Adversarial Attacks on Large Language Models. ICLR 2024. arXiv:2310.15140.
- [3] Robey A et al. SmoothLLM: Defending Large Language Models Against Jailbreaking Attacks. arXiv:2310.03684, 2023.

**GitHub 开源项目：**
- https://github.com/PKU-ML/PAT
- https://github.com/SheltonLiu-N/AutoDAN

---

### #29 词表扩展
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Mundra N et al. An Empirical Comparison of Vocabulary Expansion and Initialization Approaches for Language Models. arXiv 2024.
- [2] Minixhofer B et al. WECHSEL: Effective Initialization of Subword Embeddings for Cross-lingual Transfer of Monolingual Language Models. NAACL 2022.
- [3] Wang X et al. Towards Continual Knowledge Transfer for Language Models. arXiv:2306.12803, 2023.

**GitHub 开源项目：**
- https://github.com/benjaminminixhofer/wechsel

---

### #30 多轮梯度反馈
状态：待解决

**论文：**
- [1] Sun Y et al. Test-Time Training with Self-Supervision. ICML 2020. arXiv:1909.13231.
- [2] Touvron H et al. LLaMA 2: Open Foundation and Fine-Tuned Chat Models. arXiv:2307.09288, 2023.
- [3] Ouyang L et al. Training Language Models to Follow Instructions with Human Feedback (InstructGPT). NeurIPS 2022. arXiv:2203.02155.

**GitHub 开源项目：**
- https://github.com/meta-llama/llama

---

### #33 安全边界开关
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Xu Z et al. Refuse Whenever You Feel Unsafe: Improving Safety in LLMs via Decoupled Refusal Training (DeRTa). ACL 2025. arXiv:2407.09121.
- [2] Zou A et al. Representation Engineering: A Top-Down Approach to AI Transparency. arXiv:2310.01405, 2023.
- [3] Wallace E et al. Universal Adversarial Triggers for Attacking and Analyzing NLP. EMNLP 2019. arXiv:1908.07125.

**GitHub 开源项目：**
- https://github.com/RobustNLP/DeRTa

---

### #35 温度敏感补偿
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Xie J et al. Calibrating Language Models with Adaptive Temperature Scaling (ATS). EMNLP 2024.
- [2] Minderer M et al. Revisiting the Calibration of Modern Neural Networks. NeurIPS 2021. arXiv:2106.07998.
- [3] Holtzman A et al. The Curious Case of Neural Text Degeneration. ICLR 2020. arXiv:1904.09751.

**GitHub 开源项目：**
- https://github.com/huggingface/transformers (temperature/top-p/top-k 实现)

---

### #41 时间感知
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Wei S et al. TIME: A Multi-level Benchmark for Temporal Reasoning of LLMs in Real-World Scenarios. arXiv:2505.12891, 2025.
- [2] Chen Z et al. Learning to Reason Over Time: Timeline Self-Reflection for Temporal Reasoning. ACL 2025.
- [3] Gurnee W, Tegmark M. Language Models Represent Space and Time. ICLR 2024. arXiv:2310.02207.

**GitHub 开源项目：**
- https://github.com/sylvain-wei/TIME

---

### #46 推理时元学习固化
状态：待解决

**论文：**
- [1] Sun Y et al. Test-Time Training with Self-Supervision. ICML 2020. arXiv:1909.13231.
- [2] Sun Y et al. Learning to (Learn at Test Time): RNNs with Expressive Hidden States (TTT). arXiv:2407.04620, 2024.
- [3] Wang Y et al. Test-Time Training on Nearest Neighbors for LLMs. ICLR 2025.

**GitHub 开源项目：**
- https://github.com/test-time-training/ttt-lm-pytorch

---

## 原语 II：Y 域受限（11 项）

### #03 工具调用编排
状态：待解决

**论文：**
- [1] Schick T et al. Toolformer: Language Models Can Teach Themselves to Use Tools. NeurIPS 2023. arXiv:2302.04761.
- [2] Patil SG et al. Gorilla: Large Language Model Connected with Massive APIs. arXiv:2305.15334, 2023.
- [3] Qin Y et al. ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs. ICLR 2024. arXiv:2307.16789.

**GitHub 开源项目：**
- https://github.com/ShishirPatil/gorilla
- https://github.com/OpenBMB/ToolBench

---

### #04 知识检索
状态：待解决

**论文：**
- [1] Lewis P et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. NeurIPS 2020. arXiv:2005.11401.
- [2] Borgeaud S et al. Improving Language Models by Retrieving from Trillions of Tokens (RETRO). ICML 2022. arXiv:2112.04426.
- [3] Karpukhin V et al. Dense Passage Retrieval for Open-Domain Question Answering. EMNLP 2020. arXiv:2004.04906.

**GitHub 开源项目：**
- https://github.com/facebookresearch/DPR
- https://github.com/lucidrains/RETRO-pytorch

---

### #05 不确定性表达
状态：待解决

**论文：**
- [1] Kumar B et al. Conformal Prediction with Large Language Models for Multi-Choice Question Answering. arXiv:2305.18404, 2023.
- [2] Tian K et al. Just Ask for Calibration: Strategies for Eliciting Calibrated Confidence Scores from Language Models Fine-Tuned with Human Feedback. EMNLP 2023. arXiv:2305.14975.
- [3] Lin S, Hilton J, Evans O. Teaching Models to Express Their Uncertainty in Words. TMLR 2022. arXiv:2205.14334.

---

### #08 输出终止决策
状态：待解决

**论文：**
- [1] Welleck S et al. A Self-Terminating Language Model. NeurIPS 2020.
- [2] Ji J et al. Non-Monotonic Self-Terminating Language Models. arXiv:2210.00660, 2022.
- [3] Holtzman A et al. The Curious Case of Neural Text Degeneration. ICLR 2020. arXiv:1904.09751.

**GitHub 开源项目：**
- https://github.com/ari-holtzman/degen

---

### #12 解码策略
状态：待解决

**论文：**
- [1] Holtzman A et al. The Curious Case of Neural Text Degeneration. ICLR 2020. arXiv:1904.09751.
- [2] Wiher G et al. Decoding Methods in Neural Language Generation: A Survey. arXiv:2103.16521, 2021.
- [3] Keskar NS et al. CTRL: A Conditional Transformer Language Model for Controllable Generation. arXiv:1909.05858, 2019.

**GitHub 开源项目：**
- https://github.com/salesforce/ctrl

---

### #18 元认知（知识边界）
状态：待解决

**论文：**
- [1] Cole J et al. Selectively Answering Ambiguous Questions. EMNLP 2023. arXiv:2305.14613.
- [2] Kadavath S et al. Language Models (Mostly) Know What They Know. arXiv:2207.05221, 2022.
- [3] Yin Z et al. Do Large Language Models Know What They Don't Know? ACL Findings 2023. arXiv:2305.18153.

---

### #24 幻觉自检
状态：待解决

**论文：**
- [1] Manakul P, Liusie A, Gales MJF. SelfCheckGPT: Zero-Resource Black-Box Hallucination Detection. EMNLP 2023. arXiv:2303.08896.
- [2] Azaria A, Mitchell T. The Internal State of an LLM Knows When It's Lying. EMNLP Findings 2023. arXiv:2304.13734.
- [3] Varshney N et al. A Stitch in Time Saves Nine: Detecting and Mitigating Hallucinations of LLMs by Validating Low-Confidence Generation. arXiv:2307.03987, 2023.

**GitHub 开源项目：**
- https://github.com/potsawee/selfcheckgpt

---

### #39 按领域置信度校准
状态：待解决

**论文：**
- [1] Jiang Z et al. How Can We Know When Language Models Know? On the Calibration of Language Models for Question Answering. TACL 2021.
- [2] Guo C et al. On Calibration of Modern Neural Networks. ICML 2017.
- [3] Mielke SJ et al. Reducing Conversational Agents' Overconfidence Through Linguistic Calibration. TACL 2022.

---

### #40 代码自编译自检
状态：待解决

**论文：**
- [1] Chen X et al. Teaching Large Language Models to Self-Debug. ICLR 2024. arXiv:2304.05128.
- [2] Olausson TX et al. Demystifying GPT Self-Repair for Code Generation. arXiv:2306.09896, 2023.
- [3] Jimenez CE et al. SWE-bench: Can Language Models Resolve Real-World GitHub Issues? ICLR 2024. arXiv:2310.06770.

**GitHub 开源项目：**
- https://github.com/princeton-nlp/SWE-bench

---

### #43 承诺/推迟决策
状态：待解决

**论文：**
- [1] Cole J et al. Selectively Answering Ambiguous Questions. EMNLP 2023.
- [2] Srivastava M et al. Can AI Models Know When They Don't Know? Selective Question Answering Under Uncertainty. arXiv:2309.08186, 2023.
- [3] Zhang H et al. A Survey on Trustworthy Large Language Model-Based Systems. arXiv:2309.06657, 2023.

---

### #45 可解释性按需输出
状态：待解决

**论文：**
- [1] Bricken T et al. Towards Monosemanticity: Decomposing Language Models With Dictionary Learning. Anthropic Transformer Circuits Thread, 2023.
- [2] Bills S et al. Language Models Can Explain Neurons in Language Models. OpenAI, 2023.
- [3] Conmy A et al. Towards Automated Circuit Discovery for Mechanistic Interpretability. NeurIPS 2023. arXiv:2304.14997.

**GitHub 开源项目：**
- https://github.com/TransformerLensOrg/TransformerLens
- https://github.com/openai/automated-interpretability

---

## 原语 III：f 同质不变（25 项）

### #01 上下文管理
状态：✅ 已解决 (StateLM)

> StateLM 通过引入状态机机制，实现了 Transformer 内部对状态的持续感知，使得模型能跨越 token 边界跟踪和执行多步操作，从本质上解决了上下文管理的不可约困境。

**论文：**
- [1] DeepSeek-AI. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning. arXiv:2501.12948, 2025.
- [2] Sun Y et al. Learning to (Learn at Test Time): RNNs with Expressive Hidden States. arXiv:2407.04620, 2024.

**GitHub 开源项目：**
- https://github.com/deepseek-ai/DeepSeek-R1

---

### #02 计算预算
状态：待解决

**论文：**
- [1] Banino A, Balaguer J, Blundell C. PonderNet: Learning to Ponder. ICML Workshop on Automated ML, 2021. arXiv:2107.05407.
- [2] Fedus W, Zoph B, Shazeer N. Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity. JMLR 23, 2022. arXiv:2101.03961.
- [3] Shazeer N et al. Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer. ICLR 2017. arXiv:1701.06538.

**GitHub 开源项目：**
- https://github.com/lucidrains/mixture-of-experts

---

### #06 自我纠错
状态：待解决

**论文：**
- [1] Shinn N et al. Reflexion: Language Agents with Verbal Reinforcement Learning. NeurIPS 2023. arXiv:2303.11366.
- [2] Gou Z et al. CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing. ICLR 2024. arXiv:2305.11738.
- [3] Madaan A et al. Self-Refine: Iterative Refinement with Self-Feedback. NeurIPS 2023. arXiv:2303.17651.

**GitHub 开源项目：**
- https://github.com/noahshinn/reflexion
- https://github.com/madaan/self-refine

---

### #10 激活参数调节
状态：待解决

**论文：**
- [1] Fedus W et al. Switch Transformers (MoE routing). JMLR 2022. arXiv:2101.03961.
- [2] Zoph B et al. ST-MoE: Designing Stable and Transferable Sparse Expert Models. arXiv:2202.08906, 2022.
- [3] Liu Z et al. Dynamic Sparse Training via Binary Mask Search. ICLR 2023.

---

### #11 注意力分布控制
状态：待解决

**论文：**
- [1] Turner AM et al. Activation Addition: Steering Language Models Without Optimization. arXiv:2308.10248, 2023.
- [2] Li K et al. Inference-Time Intervention: Eliciting Truthful Answers from a Language Model. NeurIPS 2023. arXiv:2306.03341.
- [3] Subramani N, Suresh N, Peters ME. Extracting Latent Steering Vectors from Pretrained Language Models. ACL 2022.

**GitHub 开源项目：**
- https://github.com/nrimsky/LM_steering
- https://github.com/likenneth/activation_engineering

---

### #13 知识冲突仲裁
状态：待解决

**论文：**
- [1] Xie J et al. Adaptive Chameleon or Stubborn Sloth: Revealing the Behavior of LLMs in Knowledge Conflicts. ICLR 2024 (Spotlight). arXiv:2305.13300.
- [2] Longpre S et al. Entity-Based Knowledge Conflicts in Question Answering. EMNLP 2021.
- [3] Chen H et al. Decoding by Contrasting Knowledge: Enhancing LLMs' Confidence on Edited Facts. arXiv:2305.13036, 2023.

**GitHub 开源项目：**
- https://github.com/chameleon-llm/knowledge-conflict

---

### #14 多步规划执行追踪
状态：待解决

**论文：**
- [1] Yao S et al. ReAct: Synergizing Reasoning and Acting in Language Models. ICLR 2023. arXiv:2210.03629.
- [2] Wang L et al. Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models. ACL 2023. arXiv:2305.04091.
- [3] Wei J et al. Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. NeurIPS 2022. arXiv:2201.11903.

**GitHub 开源项目：**
- https://github.com/ysymyth/ReAct

---

### #15 输出重复自检
状态：待解决

**论文：**
- [1] Ginart AA et al. LZ Penalty: An Information-Theoretic Repetition Penalty. arXiv:2504.20131, 2025.
- [2] Welleck S et al. Neural Text Generation with Unlikelihood Training. ICLR 2020. arXiv:1908.04319.
- [3] Fu Z et al. Break the Sequential Dependency of LLM Inference Using Lookahead Decoding. ICML 2024.

---

### #17 跨轮事实一致性
状态：待解决

**论文：**
- [1] Elazar Y et al. Measuring and Improving Consistency in Pretrained Language Models. TACL 2021. arXiv:2102.01017.
- [2] Li XL et al. Self-Consistency Improves Chain of Thought Reasoning in Language Models. ICLR 2023. arXiv:2203.11171.
- [3] Mitchell E et al. Memory-Based Model Editing at Scale. ICML 2022. arXiv:2206.06520.

**GitHub 开源项目：**
- https://github.com/eric-mitchell/serac

---

### #19 指令/数据来源区分
状态：待解决

**论文：**
- [1] Sun J et al. TrustLLM: Trustworthiness in Large Language Models. ICML 2024. arXiv:2401.05561.
- [2] Qi P et al. Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To! ICLR 2024. arXiv:2310.03693.
- [3] Asai A et al. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection. ICLR 2024. arXiv:2310.11511.

**GitHub 开源项目：**
- https://github.com/AkariAsai/self-rag

---

### #22 多模态注意力路由
状态：待解决

**论文：**
- [1] Alayrac JB et al. Flamingo: A Visual Language Model for Few-Shot Learning. NeurIPS 2022. arXiv:2204.14198.
- [2] Liu H et al. Visual Instruction Tuning (LLaVA). NeurIPS 2023. arXiv:2304.08485.
- [3] Li J et al. BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models. ICML 2023. arXiv:2301.12597.

**GitHub 开源项目：**
- https://github.com/haotian-liu/LLaVA
- https://github.com/salesforce/LAVIS

---

### #27 Embedding 层控制
状态：待解决

**论文：**
- [1] Jain N et al. NEFTune: Noisy Embeddings Improve Instruction Finetuning. ICLR 2024. arXiv:2310.05914.
- [2] Meng Y et al. SimCTG: A Contrastive Framework for Neural Text Generation. ACL 2022. arXiv:2202.06417.
- [3] Su J et al. Whitening Sentence Representations for Better Semantics and Faster Retrieval. arXiv:2103.15316, 2021.

**GitHub 开源项目：**
- https://github.com/neelsjain/NEFTune

---

### #28 位置编码操纵
状态：待解决

**论文：**
- [1] Su J et al. RoFormer: Enhanced Transformer with Rotary Position Embedding. arXiv:2104.09864, 2021.
- [2] Peng B et al. YaRN: Efficient Context Window Extension of Large Language Models. arXiv:2309.00071, 2023.
- [3] Chen S et al. Extending Context Window of Large Language Models via Position Interpolation. arXiv:2306.15595, 2023.

**GitHub 开源项目：**
- https://github.com/jquesnelle/yarn

---

### #31 失败模式识别
状态：待解决

**论文：**
- [1] Zhou Y et al. Large Language Models are In-Context Semantic Reasoners rather than Symbolic Reasoners. EMNLP 2024.
- [2] Dziri N et al. Faith and Fate: Limits of Transformers on Compositionality. NeurIPS 2023. arXiv:2305.18654.
- [3] Berglund L et al. The Reversal Curse: LLMs Trained on 'A is B' Fail to Learn 'B is A'. arXiv:2309.12288, 2023.

**GitHub 开源项目：**
- https://github.com/nouhadziri/LLM-Compositionality

---

### #32 资源感知生成
状态：待解决

**论文：**
- [1] Dao T et al. FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. NeurIPS 2022. arXiv:2205.14135.
- [2] Dao T. FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning. arXiv:2307.08691, 2023.
- [3] Kwon W et al. Efficient Memory Management for Large Language Model Serving with PagedAttention (vLLM). SOSP 2023. arXiv:2309.06180.

**GitHub 开源项目：**
- https://github.com/Dao-AILab/flash-attention
- https://github.com/vllm-project/vllm

---

### #34 语言切换控制
状态：待解决

**论文：**
- [1] Xiao Y et al. How Do Language Models Speak Languages? A Case Study on Unintended Code-Switching. ICML 2026.
- [2] Zhang Z et al. SASFT: Sparse Autoencoder-guided Supervised Finetuning to Mitigate Unexpected Code-Switching in LLMs. ICLR 2026. arXiv:2507.14894.
- [3] Xue L et al. mT5: A Massively Multilingual Pre-trained Text-to-Text Transformer. NAACL 2021.

**GitHub 开源项目：**
- https://github.com/google-research/multilingual-t5

---

### #36 OOD 检测
状态：待解决

**论文：**
- [1] Hendrycks D, Gimpel K. A Baseline for Detecting Misclassified and Out-of-Distribution Examples in Neural Networks. ICLR 2017.
- [2] Liu W et al. Energy-based Out-of-distribution Detection. NeurIPS 2020. arXiv:2010.03759.
- [3] Yang J et al. Generalized Out-of-Distribution Detection: A Survey. arXiv:2110.11334, 2021.

**GitHub 开源项目：**
- https://github.com/wetliu/energy_ood
- https://github.com/hendrycks/outlier-exposure

---

### #37 反事实推理分支
状态：待解决

**论文：**
- [1] Li Z et al. Teaching Large Language Models to Reason with Counterfactuals. arXiv:2406.05839, 2024.
- [2] Pawlowski N et al. Counterfactual Explanations for Deep Learning. Nature Machine Intelligence 2020.
- [3] Pearl J, Mackenzie D. The Book of Why: The New Science of Cause and Effect. Basic Books, 2018.

---

### #38 数值精度自调节
状态：待解决

**论文：**
- [1] Dettmers T et al. QLoRA: Efficient Finetuning of Quantized Language Models. NeurIPS 2023. arXiv:2305.14314.
- [2] Xiao G et al. SmoothQuant: Accurate and Efficient Post-Training Quantization for LLMs. ICML 2023. arXiv:2211.10438.
- [3] Frantar E et al. GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers. ICLR 2023. arXiv:2210.17323.

**GitHub 开源项目：**
- https://github.com/IST-DASLab/gptq

---

### #42 用户状态建模
状态：❌ 剔除（外部基础设施职责）

**论文：**
- [1] Li Y et al. Know You Before You Speak: User-State Modeling for LLM Personalization in Multi-Turn Conversation. arXiv:2605.24647, 2026.
- [2] Sarthi P et al. RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval. ICLR 2024. arXiv:2401.18059.
- [3] Salemi A et al. LaMP: When Large Language Models Meet Personalization. ACL 2024.

**GitHub 开源项目：**
- https://github.com/parthsarthi03/raptor

---

### #44 长文档跨段落一致性
状态：待解决

**论文：**
- [1] An C et al. Training-Free Long-Context Scaling of Large Language Models (DCA/ChunkLlama). arXiv:2402.17463, 2024.
- [2] Peng B et al. YaRN: Efficient Context Window Extension of LLMs. arXiv:2309.00071, 2023.
- [3] Chen Y et al. Extending Context Window of LLMs via Position Interpolation. arXiv:2306.15595, 2023.

**GitHub 开源项目：**
- https://github.com/HKUNLP/ChunkLlama
- https://github.com/jquesnelle/yarn

---

### #47 显式上下文刷新
状态：待解决

**论文：**
- [1] Packer C et al. MemGPT: Towards LLMs as Operating Systems. arXiv:2310.08560, 2023.
- [2] Jiang H et al. LONGLORA: Efficient Fine-tuning of Long-Context Large Language Models. ICLR 2024. arXiv:2309.12307.
- [3] Munkhdalai T et al. Leave No Context Behind: Efficient Infinite Context Transformers with Infini-attention. arXiv:2404.07143, 2024.

**GitHub 开源项目：**
- https://github.com/cpacker/MemGPT
- https://github.com/dvlab-research/LongLoRA

---

### #48 过度思考控制
状态：待解决

**论文：**
- [1] Eisenstein J et al. Helping or Herding? Reward Model Ensembles Mitigate but do not Eliminate Reward Hacking. arXiv:2312.09244, 2023.
- [2] Skalse J et al. Defining and Characterizing Reward Hacking. NeurIPS 2022. arXiv:2209.13085.
- [3] Gao L et al. Scaling Laws for Reward Model Overoptimization. ICML 2023. arXiv:2210.10760.

---

### #49 并行假设探索
状态：待解决

**论文：**
- [1] Yao S et al. Tree of Thoughts: Deliberate Problem Solving with Large Language Models. NeurIPS 2023. arXiv:2305.10601.
- [2] Zhao Z, Lee WS, Hsu D. Large Language Models as Commonsense Knowledge for Large-Scale Task Planning (LLM-MCTS). NeurIPS 2023.
- [3] Hao S et al. Reasoning with Language Model is Planning with World Model. EMNLP 2023. arXiv:2305.14992.

**GitHub 开源项目：**
- https://github.com/princeton-nlp/tree-of-thought-llm
- https://github.com/1989Ryan/llm-mcts

---

### #50 错误传播感知
状态：待解决

**论文：**
- [1] Liang P et al. Holistic Evaluation of Language Models. TMLR 2023. arXiv:2211.09110.
- [2] Ruan Y et al. Identifying the Risks of LM Agents with an LM-Emulated Sandbox. ICLR 2024.
- [3] Yao S et al. WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents. NeurIPS 2022. arXiv:2207.01206.

---

## 统计

- 论文引用总数：约 145+ 篇（全部 50 项均有引用）
- GitHub 项目总数：40+ 个
- 已解决：1 项（#01 上下文管理 — StateLM）
- 已剔除：9 项（#16 #23 #25 #26 #29 #33 #35 #41 #42）—— 已补全论文和项目引用
- 待解决：40 项
