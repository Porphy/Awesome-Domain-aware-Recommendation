<h1 align="center">Awesome Domain-aware Recommendation</h1>

<p align="center">
  A curated collection of papers, datasets, benchmarks, and resources for domain-aware recommendation (DAR).
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
</p>

<p align="center">
  <img src="Overview.jpg" alt="Overview of domain-aware recommendation" width="900">
</p>

## About

Domain-aware recommendation studies how recommendation models discover, represent, adapt, and refine knowledge across heterogeneous domains. This repository accompanies our survey, **A Comprehensive Survey on Domain-aware Recommendation: Taxonomy, Methods, and Emerging Trends**, and organizes representative work using a unified DAR taxonomy.

The taxonomy contains four core components: **Domain Relation Discovery**, **Domain-aware Representation Learning**, **Domain Knowledge Adaptation**, and **Domain-aware Refinement**. Domain Knowledge Adaptation is further organized into two complementary subcategories: **Domain-specific Knowledge Customization** and **Domain-shared Knowledge Transfer**.

## Contents

- [About](#about)
- [Papers](#papers)
  - [Domain Relation Discovery](#domain-relation-discovery)
  - [Domain-aware Representation Learning](#domain-aware-representation-learning)
  - [Domain Knowledge Adaptation](#domain-knowledge-adaptation)
    - [Domain-specific Knowledge Customization](#domain-specific-knowledge-customization)
    - [Domain-shared Knowledge Transfer](#domain-shared-knowledge-transfer)
  - [Domain-aware Refinement](#domain-aware-refinement)
  - [LLM-driven Domain-aware Recommendation](#llm-driven-domain-aware-recommendation)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
  - [Datasets](#datasets)
  - [Benchmarks](#benchmarks)
- [Future Directions and Challenges](#future-directions-and-challenges)
- [Contributing](#contributing)

## Papers

### Domain Relation Discovery

- **HierRec: Scenario-Aware Hierarchical Modeling for Multi-scenario Recommendations.** [CIKM'24] · [Paper](https://dl.acm.org/doi/10.1145/3627673.3679615) · [Code](https://github.com/Gaojingtong/HierRec)

- **ADL: Adaptive Distribution Learning Framework for Multi-Scenario CTR Prediction.** [SIGIR'23] · [Paper](https://dl.acm.org/doi/10.1145/3539618.3591944) · [Code](https://github.com/Xiaopengli1/Scenario-Wise-Rec/)

- **HMDN: Hierarchical Multi-Distribution Network for Click-Through Rate Prediction.** [arXiv'24] · [Paper](https://arxiv.org/abs/2408.01332)

- **MUSENET: Multi-scenario learning for repeat-aware personalized recommendation.** [WSDM'23] · [Paper](https://dl.acm.org/doi/10.1145/3539597.3570414)

- **D3: A methodological exploration of domain division, modeling, and balance in multi-domain recommendations.** [AAAI'24] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/28699)

- **Measure Domain's Gap: A Similar Domain Selection Principle for Multi-Domain Recommendation.** [KDD'25] · [Paper](https://dl.acm.org/doi/10.1145/3711896.3737043) · [Code](https://github.com/Applied-Machine-Learning-Lab/SDSP)

- **CDC: Causal Domain Clustering for Multi-Domain Recommendation.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/10.1145/3726302.3729919) · [Code](https://github.com/Chrissie-Law/Causal-Domain-Clustering-for-Multi-Domain-Recommendation)

- **Scene-wise Adaptive Network for Dynamic Cold-start Scenes Optimization in CTR Prediction.** [RecSys'24] · [Paper](https://doi.org/10.1145/3640457.3688115)

### Domain-aware Representation Learning

- **Low-dimensional alignment for cross-domain recommendation.** [CIKM'21] · [Paper](https://dl.acm.org/doi/abs/10.1145/3459637.3482137)

- **Towards source-aligned variational models for cross-domain recommendation.** [RecSys'21] · [Paper](https://dl.acm.org/doi/abs/10.1145/3460231.3474265)

- **Task-optimized user clustering based on mobile app usage for cold-start recommendations.** [KDD'22] · [Paper](https://dl.acm.org/doi/abs/10.1145/3534678.3539105)

- **Cross-domain recommendation via user interest alignment.** [WWW'23] · [Paper](https://dl.acm.org/doi/abs/10.1145/3543507.3583263) · [Code](https://github.com/Data-Designer/COAST)

- **Multi-domain recommendation with embedding disentangling and domain alignment.** [CIKM'23] · [Paper](https://dl.acm.org/doi/abs/10.1145/3583780.3614977) · [Code](https://github.com/Stevenn9981/EDDA)

- **Multimodal optimal transport knowledge distillation for cross-domain recommendation.** [CIKM'23] · [Paper](https://dl.acm.org/doi/abs/10.1145/3583780.3614983)

- **Dual interests-aligned graph auto-encoders for cross-domain recommendation in wechat.** [CIKM'23] · [Paper](https://dl.acm.org/doi/10.1145/3583780.3614676)

- **Heterogeneous graph contrastive learning for cold start cross-domain recommendation.** [KBS'24] · [Paper](https://dl.acm.org/doi/10.1016/j.knosys.2024.112054)

- **Leveraging Distribution Alignment via Stein Path for Cross-Domain Cold-Start Recommendation.** [NeurIPS'21] · [Paper](https://proceedings.neurips.cc/paper/2021/hash/a0443c8c8c3372d662e9173c18faaa2c-Abstract.html)

- **Contrastive Proxy Kernel Stein Path Alignment for Cross-Domain Cold-Start Recommendation.** [TKDE'23] · [Paper](https://ieeexplore.ieee.org/document/10005854)

- **Knowledge-aware cross-semantic alignment for domain-level zero-shot recommendation.** [CIKM'23] · [Paper](https://dl.acm.org/doi/abs/10.1145/3583780.3614945)

- **Gromov-wasserstein guided representation learning for cross-domain recommendation.** [CIKM'22] · [Paper](https://dl.acm.org/doi/abs/10.1145/3511808.3557338) · [Code](https://github.com/HestiaSky/GWCDR)

- **Joint internal multi-interest exploration and external domain alignment for cross domain sequential recommendation.** [WWW'23] · [Paper](https://dl.acm.org/doi/10.1145/3543507.3583366)

- **User distribution mapping modelling with collaborative filtering for cross domain recommendation.** [WWW'24] · [Paper](https://dl.acm.org/doi/abs/10.1145/3589334.3645331)

- **DisenCDR: Learning Disentangled Representations for Cross-Domain Recommendation.** [SIGIR'22] · [Paper](https://dl.acm.org/doi/10.1145/3477495.3531967) · [Code](https://github.com/cjx96/DisenCDR)

- **Hierarchical Invariant Learning for Domain Generalization Recommendation.** [KDD'23] · [Paper](https://dl.acm.org/doi/10.1145/3580305.3599377)

- **DREAM: Decoupled Representation via Extraction Attention Module and Supervised Contrastive Learning for Cross-Domain Sequential Recommender.** [RecSys'23] · [Paper](https://dl.acm.org/doi/10.1145/3604915.3608780)

- **Mutual Information-Based Preference Disentangling and Transferring for Non-Overlapped Multi-Target Cross-Domain Recommendations.** [SIGIR'24] · [Paper](https://dl.acm.org/doi/abs/10.1145/3626772.3657780) · [Code](https://github.com/ZL6298/MITrans)

- **Discerning Canonical User Representation for Cross-Domain Recommendation.** [RecSys'24] · [Paper](https://dl.acm.org/doi/abs/10.1145/3640457.3688114) · [Code](https://github.com/persai-lab/2024-RecSys-DiCUR-CDR)

- **Graph Disentangled Contrastive Learning with Personalized Transfer for Cross-Domain Recommendation.** [AAAI'24] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/28723) · [Code](https://github.com/lelele2001/GDCCDR)

- **Domain Disentanglement with Interpolative Data Augmentation for Dual-Target Cross-Domain Recommendation.** [RecSys'23] · [Paper](https://dl.acm.org/doi/10.1145/3604915.3608802)

- **Sequential Recommendation via an Adaptive Cross-Domain Knowledge Decomposition.** [CIKM'23] · [Paper](https://dl.acm.org/doi/10.1145/3583780.3615058) · [Code](https://github.com/LxytIUON/ARISEN)

- **C$^2$DR: Robust Cross-Domain Recommendation based on Causal Disentanglement.** [WSDM'24] · [Paper](https://dl.acm.org/doi/10.1145/3616855.3635809) · [Code](https://github.com/KongMLin/C2DR)

- **Identifiability of Cross-Domain Recommendation via Causal Subspace Disentanglement.** [SIGIR'24] · [Paper](https://dl.acm.org/doi/10.1145/3626772.3657758)

- **CausalCDR: Causal Embedding Learning for Cross-Domain Recommendation.** [SDM'24] · [Paper](https://epubs.siam.org/doi/abs/10.1137/1.9781611978032.64)

- **Causal Deconfounding via Confounder Disentanglement for Dual-Target Cross-Domain Recommendation.** [TOIS'25] · [Paper](https://dl.acm.org/doi/10.1145/3737457)

- **Coherence-Guided Preference Disentanglement for Cross-Domain Recommendations.** [TOIS'25] · [Paper](https://dl.acm.org/doi/10.1145/3742855) · [Code](https://github.com/XiangZongyi/CoPD)

- **DDIREC: Domain-Disentanglement on Item Representations for Cross-Domain Recommendation.** [WSDM'26] · [Paper](https://dl.acm.org/doi/10.1145/3773966.3779400)

- **D2TCDR: Disentangled Diffusion-Based Transfer for Cross-Domain Recommendation.** [TOIS'26] · [Paper](https://doi.org/10.1145/3795793)

- **IFCDR: A Cross-Domain Information Fusion-based Architecture for Cross Domain Recommendation.** [TKDE'26] · [Paper](https://doi.org/10.1109/TKDE.2026.3708751)

### Domain Knowledge Adaptation

#### Domain-specific Knowledge Customization

- **STAR: One Model to Serve All: Star Topology Adaptive Recommender for Multi-Domain CTR Prediction.** [CIKM'21] · [Paper](https://dl.acm.org/doi/10.1145/3459637.3481941) · [Code](https://github.com/Xiaopengli1/Scenario-Wise-Rec/)

- **ADIN: Adaptive Domain Interest Network for Multi-domain Recommendation.** [CIKM'22] · [Paper](https://dl.acm.org/doi/abs/10.1145/3511808.3557137)

- **AdaSparse: Learning Adaptively Sparse Structures for Multi-Domain Click-Through Rate Prediction.** [CIKM'22] · [Paper](https://arxiv.org/abs/2206.13108) · [Code](https://github.com/Xiaopengli1/Scenario-Wise-Rec/)

- **Decoupled Training: Return of Frustratingly Easy Multi-Domain Learning.** [AAAI'24] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/29492)

- **AREAD: One for Dozens: Adaptive REcommendation for All Domains with Counterfactual Augmentation.** [AAAI'25] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/33340) · [Code](https://github.com/Chrissie-Law/AREAD-Multi-Domain-Recommendation)

- **SAR-Net: Sar-net: a scenario-aware ranking network for personalized fair recommendation in hundreds of travel scenarios.** [CIKM'21] · [Paper](https://dl.acm.org/doi/abs/10.1145/3459637.3481948) · [Code](https://github.com/EzailShen/CIKM-21-SAR-Net)

- **AESM²: Automatic Expert Selection for Multi-Scenario and Multi-Task Search.** [SIGIR'22] · [Paper](https://dl.acm.org/doi/10.1145/3477495.3531942) · [Code](https://github.com/alipay/aes_msl_mtl)

- **MARIA: Multi-Scenario Ranking with Adaptive Feature Learning.** [SIGIR'23] · [Paper](https://dl.acm.org/doi/10.1145/3539618.3591736)

- **HiNet: Novel Multi-Scenario & Multi-Task Learning with Hierarchical Information Extraction.** [ICDE'23] · [Paper](https://arxiv.org/abs/2303.06095) · [Code](https://github.com/mrchor/HiNet)

- **M³oE: Multi-Domain Multi-Task Mixture-of Experts Recommendation Framework.** [SIGIR'24] · [Paper](https://dl.acm.org/doi/10.1145/3626772.3657686) · [Code](https://github.com/Applied-Machine-Learning-Lab/M3oE)

- **Crocodile: Cross Experts Covariance for Disentangled Learning in Multi-Domain Recommendation.** [CIKM'25] · [Paper](https://arxiv.org/abs/2405.12706)

- **HyperGate: Hierarchical Perceptive Gating Network for Multi-domain Multi-task Recommendation.** [WWW'25] · [Paper](https://dl.acm.org/doi/10.1145/3701716.3715236) · [Code](https://github.com/XuHwang/HyperGate)

- **MLoRA: Multi-Domain Low-Rank Adaptive Network for CTR Prediction.** [RecSys'24] · [Paper](https://dl.acm.org/doi/10.1145/3640457.3688134) · [Code](https://github.com/gaohaining/MLoRA)

- **MultiLoRA: Multi-Directional Low-Rank Adaptation for Multi-Domain Recommendation.** [CIKM'24] · [Paper](https://dl.acm.org/doi/10.1145/3627673.3679549)

- **PLATE: A Prompt-Enhanced Paradigm for Multi-Scenario Recommendations.** [SIGIR'23] · [Paper](https://dl.acm.org/doi/10.1145/3539618.3591750) · [Code](https://github.com/Applied-Machine-Learning-Lab/PLATE)

- **PEPNet: Parameter and Embedding Personalized Network for Infusing with Personalized Prior Information.** [KDD'23] · [Paper](https://dl.acm.org/doi/10.1145/3580305.3599884) · [Code](https://github.com/Xiaopengli1/Scenario-Wise-Rec/)

- **M2M: Leaving no one behind: A multi-scenario multi-task meta learning approach for advertiser modeling.** [WSDM'22] · [Paper](https://dl.acm.org/doi/10.1145/3488560.3498479) · [Code](https://github.com/Xiaopengli1/Scenario-Wise-Rec/)

- **3MN: Three Meta Networks for Multi-Scenario and Multi-Task Learning in Online Advertising Recommender Systems.** [CIKM'23] · [Paper](https://dl.acm.org/doi/abs/10.1145/3583780.3614651)

- **SATrans: Scenario-Adaptive Feature Interaction for Click-Through Rate Prediction.** [KDD'23] · [Paper](https://dl.acm.org/doi/10.1145/3580305.3599936) · [Code](https://github.com/qwerfdsaplking/SATrans)

- **M3REC: A Meta-based Multi-scenario Multi-task Recommendation Framework.** [RecSys'23] · [Paper](https://dl.acm.org/doi/pdf/10.1145/3604915.3608828)

- **HAMUR: Hyper Adapter for Multi-Domain Recommendation.** [CIKM'23] · [Paper](https://dl.acm.org/doi/abs/10.1145/3583780.3615137) · [Code](https://github.com/Applied-Machine-Learning-Lab/HAMUR)

- **DFFM: Domain Facilitated Feature Modeling for CTR Prediction.** [CIKM'23] · [Paper](https://dl.acm.org/doi/pdf/10.1145/3583780.3615469)

- **APG: Adaptive Parameter Generation Network for Click-Through Rate Prediction.** [NeurIPS'22] · [Paper](https://papers.nips.cc/paper_files/paper/2022/hash/9cd0c57170f48520749d5ae62838241f-Abstract-Conference.html) · [Code](https://github.com/alipay/MMLRec-A-Unified-Multi-Task-and-Multi-Scenario-Learning-Benchmark-for-Recommendation)

- **MI-DPG: Decomposable Parameter Generation Network Based on Mutual Information for Multi-Scenario Recommendation.** [CIKM'23] · [Paper](https://dl.acm.org/doi/10.1145/3583780.3615223)

- **OptMSM: Optimizing Multi-Scenario Modeling for Click-Through Rate Prediction.** [ECML-PKDD'23] · [Paper](https://arxiv.org/abs/2306.13382)

- **MultiFS: Automated Multi-Scenario Feature Selection in Deep Recommender Systems.** [WSDM'24] · [Paper](https://dl.acm.org/doi/10.1145/3616855.3635859) · [Code](https://github.com/ChaohuaYang/MultiFS)

- **SSIM: Scenario Shared Instance Modeling for Click-through Rate Prediction.** [KDD'25] · [Paper](https://dl.acm.org/doi/10.1145/3690624.3709390) · [Code](https://github.com/dgliu/KDD25_SSIM)

- **MultiEmb: Multi-scenario Instance Embedding Learning for Deep Recommender Systems.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/pdf/10.1145/3726302.3730045)

- **Stable and Adaptive Fusion for Multi-domain Multi-task Recommendation.** [AAAI'26] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/38491) · [Code](https://github.com/q1179897215/SAF)

- **MM4Rec: Multi-Source and Multi-Scenario Recommender for Unified User Preference.** [AAAI'26] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/38655) · [Code](https://github.com/idssplab/MM4Rec)

- **CD-CDR: Conditional Diffusion-based Item Generation for Cross-Domain Recommendation.** [SIGIR'25] · [Paper](https://doi.org/10.1145/3726302.3729918) · [Code](https://github.com/Adamli12/CD-CDR)

- **ABXI: Invariant Interest Adaptation for Task-Guided Cross-Domain Sequential Recommendation.** [WWW'25] · [Paper](https://doi.org/10.1145/3696410.3714819) · [Code](https://github.com/DiMarzioBian/ABXI)

#### Domain-shared Knowledge Transfer

- **Cross-domain recommendation: An embedding and mapping approach.** [IJCAI'17] · [Paper](https://www.ijcai.org/Proceedings/2017/0343.pdf) · [Code](https://github.com/MaJining92/EMCDR)

- **Semi-supervised learning for cross-domain recommendation to cold-start users.** [CIKM'19] · [Paper](https://dl.acm.org/doi/10.1145/3357384.3357914)

- **Transfer-meta framework for cross-domain recommendation to cold-start users.** [SIGIR'21] · [Paper](https://dl.acm.org/doi/abs/10.1145/3404835.3463010)

- **Dual metric learning for effective and efficient cross-domain recommendations.** [TKDE'21] · [Paper](https://ieeexplore.ieee.org/document/9409658)

- **Personalized Transfer of User Preferences for Cross-domain Recommendation.** [WSDM'22] · [Paper](https://dl.acm.org/doi/10.1145/3488560.3498392) · [Code](https://github.com/easezyc/WSDM2022-PTUPCDR)

- **Can movies and books collaborate? cross-domain collaborative filtering for sparsity reduction.** [IJCAI'09] · [Paper](https://www.ijcai.org/Proceedings/09/Papers/338.pdf)

- **Talmud: transfer learning for multiple domains.** [CIKM'12] · [Paper](https://dl.acm.org/doi/10.1145/2396761.2396817)

- **Cross-domain recommendation via cluster-level latent factor model.** [PKDD'13] · [Paper](https://dl.acm.org/doi/10.5555/3120137.3120151)

- **Making recommendations from multiple domains.** [KDD'13] · [Paper](https://dl.acm.org/doi/10.1145/2487575.2487638)

- **Improving cross-domain recommendation through probabilistic cluster-level latent factor model.** [AAAI'15] · [Paper](https://cdn.aaai.org/ojs/9706/9706-13-13234-1-2-20201228.pdf)

- **Robust transfer learning for cross-domain collaborative filtering using multiple rating patterns approximation.** [WSDM'18] · [Paper](https://dl.acm.org/doi/10.1145/3159652.3159675)

- **Conet: Collaborative cross networks for cross-domain recommendation.** [CIKM'18] · [Paper](https://dl.acm.org/doi/10.1145/3269206.3271684)

- **π-net: A parallel information-sharing network for shared-account cross-domain sequential recommendations.** [SIGIR'19] · [Paper](https://dl.acm.org/doi/10.1145/3331184.3331200)

- **DTCDR: A Framework for Dual-Target Cross-Domain Recommendation.** [CIKM'19] · [Paper](https://dl.acm.org/doi/10.1145/3357384.3357992)

- **Cross domain recommendation via bi-directional transfer graph collaborative filtering networks.** [CIKM'20] · [Paper](https://dl.acm.org/doi/10.1145/3340531.3412012)

- **Exploiting aesthetic preference in deep cross networks for cross-domain recommendation.** [WWW'20] · [Paper](https://dl.acm.org/doi/10.1145/3366423.3380036)

- **A graphical and attentional framework for dual-target cross-domain recommendation.** [IJCAI'20] · [Paper](https://www.ijcai.org/proceedings/2020/0415.pdf)

- **HeroGRAPH: A Heterogeneous Graph Framework for Multi-Target Cross-Domain Recommendation.** [RecSys'20] · [Paper](https://dl.acm.org/doi/10.1145/3523227.3547426)

- **Heterogeneous graph augmented multi-scenario sharing recommendation with tree-guided expert networks.** [WSDM'21] · [Paper](https://dl.acm.org/doi/10.1145/3437963.3441729)

- **Parallel split-join networks for shared account cross-domain sequential recommendations.** [TKDE'21] · [Paper](https://ieeexplore.ieee.org/document/9647967)

- **Dual attentive sequential learning for cross-domain click-through rate prediction.** [KDD'21] · [Paper](https://dl.acm.org/doi/10.1145/3447548.3467140)

- **Multi-graph based multi-scenario recommendation in large-scale online video services.** [WWW'22] · [Paper](https://dl.acm.org/doi/10.1145/3487553.3524729)

- **Preference-aware graph attention networks for cross-domain recommendations with collaborative knowledge graph.** [TOIS'23] · [Paper](https://dl.acm.org/doi/10.1145/3576921)

- **Intra and Inter Domain HyperGraph Convolutional Network for Cross-Domain Recommendation.** [WWW'23] · [Paper](https://dl.acm.org/doi/10.1145/3543507.3583402)

- **Correlative preference transfer with hierarchical hypergraph network for multi-domain recommendation.** [WWW'23] · [Paper](https://dl.acm.org/doi/10.1145/3543507.3583331)

- **Domain-oriented knowledge transfer for cross-domain recommendation.** [TMM'24] · [Paper](https://ieeexplore.ieee.org/abstract/document/10509785) · [Code](https://github.com/zxxxl123/DKTCDR)

- **Meta-Learning Driven Few-Shot Knowledge Transfer with Dual-Stage Adaptive Data Replay for Cross-Domain Recommendation.** [WWW'26] · [Paper](https://doi.org/10.1145/3774904.3792443)

- **Heterogeneous Graph Transfer Learning for Category-aware Cross-Domain Sequential Recommendation.** [WWW'25] · [Paper](https://doi.org/10.1145/3696410.3714885) · [Code](https://github.com/zitaozz/HGTL)

- **SimCDR: Preserving Intra-Domain Similarities of Users for Cross-Domain Recommendation.** [TOIS'26] · [Paper](https://doi.org/10.1145/3774907)

- **Exploring Preference-Guided Diffusion Model for Cross-Domain Recommendation.** [KDD'25] · [Paper](https://doi.org/10.1145/3690624.3709220) · [Code](https://github.com/lxd0622/DMCDR)

- **Triple Sequence Learning for Cross-Domain Recommendation.** [TOIS'24] · [Paper](https://doi.org/10.1145/3638351) · [Code](https://github.com/hulkima/Tri-CDR)

- **Multi-Domain Enhancement via Residual Interwoven Transfer in Cross-Domain Sequential Recommendation.** [MM'25] · [Paper](https://doi.org/10.1145/3746027.3754589) · [Code](https://github.com/DiMarzioBian/MERIT)

### Domain-aware Refinement

- **Loss harmonizing for multi-scenario CTR prediction.** [RecSys'23] · [Paper](https://dl.acm.org/doi/10.1145/3604915.3608865)

- **MAMDR: A model agnostic learning framework for multi-domain recommendation.** [ICDE'23] · [Paper](https://ieeexplore.ieee.org/document/10184887) · [Code](https://github.com/RManLuo/MAMDR)

- **Revisiting Self-attention for Cross-domain Sequential Recommendation.** [KDD'25] · [Paper](https://doi.org/10.1145/3711896.3737108) · [Code](https://github.com/snap-research/AutoCDSR)

- **Distributionally robust graph-based recommendation system.** [WWW'24] · [Paper](https://dl.acm.org/doi/abs/10.1145/3589334.3645598) · [Code](https://github.com/WANGBohaO-jpg/DR-GNN)

- **Topology-Aware Dynamic Reweighting for Distribution Shifts on Graph.** [arXiv'24] · [Paper](https://arxiv.org/abs/2406.01066)

- **Distributionally Robust Graph Out-of-Distribution Recommendation via Diffusion Model.** [WWW'25] · [Paper](https://arxiv.org/abs/2501.15555) · [Code](https://github.com/user683/DRGO)

- **Advancing loss functions in recommender systems: a comparative study with a Rényi divergence-based solution.** [AAAI'25] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/33450) · [Code](https://github.com/cynthia-shengjia/AAAI-2025-DrRL)

- **Distributionally Robust Optimization for Unbiased Learning to Rank.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/10.1145/3726302.3729954) · [Code](https://github.com/Diligentspring/DRO-for-ULTR)

- **Pareto Invariant Representation Learning for Multimedia Recommendation.** [MM'23] · [Paper](https://dlnext.acm.org/doi/10.1145/3581783.3612591)

- **Cross-domain recommendation without sharing user-relevant data.** [WWW'19] · [Paper](https://dl.acm.org/doi/10.1145/3308558.3313538)

- **Differential private knowledge transfer for privacy-preserving cross-domain recommendation.** [WWW'22] · [Paper](https://dl.acm.org/doi/10.1145/3485447.3512192) · [Code](https://github.com/TiliaceaeSU/PriCDR)

- **Privacy-preserving cross-domain sequential recommendation.** [ICDM'23] · [Paper](https://ieeexplore.ieee.org/abstract/document/10415824) · [Code](https://github.com/LachlanLin/PriCDSR)

- **Privacy-Friendly Cross-Domain Recommendation via Distilling User-irrelevant Information.** [WWW'25] · [Paper](https://dl.acm.org/doi/10.1145/3696410.3714580) · [Code](https://github.com/walcheng/PFCDR)

- **FedCT: Federated collaborative transfer for recommendation.** [SIGIR'21] · [Paper](https://dl.acm.org/doi/10.1145/3404835.3462825)

- **Federated Probabilistic Preference Distribution Modelling with Compactness Co-Clustering for Privacy-Preserving Multi-Domain Recommendation.** [IJCAI'23] · [Paper](https://www.ijcai.org/proceedings/2023/0245.pdf)

- **Win-win: a privacy-preserving federated framework for dual-target cross-domain recommendation.** [AAAI'23] · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/25531)

- **Prompt-enhanced Federated Content Representation Learning for Cross-domain Recommendation.** [WWW'24] · [Paper](https://dl.acm.org/doi/10.1145/3589334.3645337) · [Code](https://github.com/Sapphire-star/PFCR)

- **Enhancing Dual-Target Cross-Domain Recommendation with Federated Privacy-Preserving Learning.** [IJCAI'24] · [Paper](https://www.ijcai.org/proceedings/2024/0238.pdf)

- **Privacy-preserving cross-domain recommendation with federated graph learning.** [TOIS'24] · [Paper](https://dl.acm.org/doi/10.1145/3653448)

- **Federated Contrastive Learning for Cross-Domain Recommendation.** [TSC'25] · [Paper](https://ieeexplore.ieee.org/document/10842506)

- **FedMM: Federated Collaborative Signal Quantization for Multi-Market CTR Prediction.** [SIGIR'26] · [Paper](https://doi.org/10.1145/3805712.3809654)

### LLM-driven Domain-aware Recommendation

- **Towards Universal Sequence Representation Learning for Recommender Systems.** [KDD'22] · [Paper](https://dl.acm.org/doi/10.1145/3534678.3539381) · [Code](https://github.com/RUCAIBox/UniSRec)

- **Universal Multi-modal Multi-domain Pre-trained Recommendation.** [arXiv'23] · [Paper](https://arxiv.org/abs/2311.01831)

- **Learning Vector-Quantized Item Representation for Transferable Sequential Recommenders.** [WWW'23] · [Paper](https://dl.acm.org/doi/epdf/10.1145/3543507.3583434) · [Code](https://github.com/RUCAIBox/VQ-Rec)

- **Contrastive Text-enhanced Transformer for Cross-Domain Sequential Recommendation.** [KDD'25] · [Paper](https://dl.acm.org/doi/10.1145/3711896.3736893) · [Code](https://github.com/XinbeiCai/CTT)

- **A Unified Framework for Multi-Domain CTR Prediction via Large Language Models.** [TOIS'25] · [Paper](https://dl.acm.org/doi/full/10.1145/3698878) · [Code](https://github.com/archersama/Uni-CTR)

- **Heterogeneous User Modeling for LLM-based Recommendation.** [RecSys'25] · [Paper](https://dl.acm.org/doi/10.1145/3705328.3748085) · [Code](https://github.com/HonghuiBao2000/HUM)

- **A Pre-trained Plug-in Mixture-of-LoRAs Model for Transferable Sequential Recommendation.** [ICASSP'25] · [Paper](https://ieeexplore.ieee.org/abstract/document/10890119/) · [Code](https://github.com/RUCAIBox/MoL-TSR)

- **RecGPT: A Foundation Model for Sequential Recommendation.** [EMNLP'25] · [Paper](https://arxiv.org/abs/2506.06270) · [Code](https://github.com/HKUDS/RecGPT)

- **LeCDSR: Large language model enhanced cross-domain sequential recommendation.** [IF'26] · [Paper](https://doi.org/10.1016/j.inffus.2025.103762) · [Code](https://github.com/solozhu/LeCDSR)

- **LLM4MSR: An LLM-Enhanced Paradigm for Multi-Scenario Recommendation.** [CIKM'24] · [Paper](https://dl.acm.org/doi/abs/10.1145/3627673.3679743) · [Code](https://github.com/Applied-Machine-Learning-Lab/LLM4MSR)

- **Bridge the Domains: Large Language Models Enhanced Cross-domain Sequential Recommendation.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/abs/10.1145/3726302.3729911) · [Code](https://github.com/Applied-Machine-Learning-Lab/LLM4CDSR-pytorch)

- **Enhancing Cross-Domain Recommendation with Plug-In Contrastive Representations from Large Language Models.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/10.1145/3726302.3729967)

- **LLM-Grounded Diffusion for Cross-Domain Recommendation.** [MM'25] · [Paper](https://dl.acm.org/doi/abs/10.1145/3746027.3755347)

- **Enhancing Dual-Target Cross-Domain Recommendation via Similar User Bridging.** [CIKM'25] · [Paper](https://dl.acm.org/doi/abs/10.1145/3746252.3761356) · [Code](https://github.com/97z/SUBCDR)

- **Tag-augmented Dual-target Cross-domain Recommendation.** [RecSys'25] · [Paper](https://dl.acm.org/doi/full/10.1145/3705328.3748067)

- **Lasso: Large Language Model-based User Simulator for Cross-Domain Recommendation.** [RecSys'25] · [Paper](https://dl.acm.org/doi/10.1145/3705328.3748048)

- **ID-centric Pre-training for Recommendation.** [TOIS'25] · [Paper](https://dl.acm.org/doi/10.1145/3735128)

- **Causal-Invariant Cross-Domain Out-of-Distribution Recommendation.** [arXiv'25] · [Paper](https://arxiv.org/abs/2505.16532)

- **Large Language Model Enhanced Graph Invariant Contrastive Learning for Out-of-Distribution Recommendation.** [arXiv'25] · [Paper](https://arxiv.org/pdf/2511.18282v1)

- **LLM-EDT: Large Language Models Enhanced Cross-domain Sequential Recommendation with Dual-phase Training.** [SIGIR'26] · [Paper](https://arxiv.org/abs/2511.19931) · [Code](https://github.com/Applied-Machine-Learning-Lab/SIGIR-26-LLM-EDT)

- **Knowledge Plugins: Enhancing Large Language Models for Domain-Specific Recommendations.** [arXiv'23] · [Paper](https://arxiv.org/abs/2311.10779) · [Code](https://github.com/microsoft/RecAI/tree/main/Knowledge_Plugin)

- **Exploring User Retrieval Integration towards Large Language Models for Cross-Domain Sequential Recommendation.** [arXiv'24] · [Paper](https://arxiv.org/abs/2406.03085) · [Code](https://github.com/TingJShen/URLLM)

- **Thoroughly Modeling Multi-domain Pre-trained Recommendation as Language.** [TOIS'24] · [Paper](https://dl.acm.org/doi/full/10.1145/3708883)

- **X-Cross: Dynamic Integration of Language Models for Cross-Domain Sequential Recommendation.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/10.1145/3726302.3730117)

- **ROMA: Recommendation-Oriented Language Model Adaptation Using Multi-Modal Multi-Domain Item Sequences.** [KDD'25] · [Paper](https://dl.acm.org/doi/10.1145/3711896.3737262) · [Code](https://github.com/XingyuLu206/ROMA)

- **Large Language Model Empowered Recommendation Meets All-domain Continual Pre-Training.** [arXiv'25] · [Paper](https://arxiv.org/abs/2504.08949)

- **WeaveRec: LLM-Based Cross-Domain Sequential Recommendation with Negative Transfer Mitigation.** [WWW'26] · [Paper](https://dl.acm.org/doi/abs/10.1145/3774904.3792365) · [Code](https://github.com/mertell/WeaveRec)

- **Bridging Behavior and Semantics for Time-aware Cross-Domain Sequential Recommendation.** [SIGIR'26] · [Paper](https://doi.org/10.1145/3805712.3809733) · [Code](https://github.com/Qin-lab-code/BST-CDSR)

- **From Clues to Generation: Language-Guided Conditional Diffusion for Cross-Domain Recommendation.** [SIGIR'26] · [Paper](https://doi.org/10.1145/3805712.3809563)

- **Atomic Intent Reasoning: Bringing LLM Semantics to Industrial Cross-Domain Recommendations.** [KDD'26] · [Paper](https://arxiv.org/abs/2606.10357)

- **Multi-TAP: Multi-criteria Target Adaptive Persona Modeling for Cross-domain Recommendation.** [KDD'26] · [Paper](https://doi.org/10.1145/3770855.3818138) · [Code](https://github.com/archivehee/Multi-TAP)

## Datasets and Benchmarks

### Datasets

| Dataset | Year | Type | Scale | Domain | Auxiliary Modality |
|:--------|:----:|:-----|------:|:-------|:-------------------|
| [MovieLens](https://grouplens.org/datasets/movielens/) | 2003 | Movie | 1M+ | Attributes (age, genre) | Text |
| [Amazon](https://jmcauley.ucsd.edu/data/amazon/) | 2014 | E-commerce | 142M+ | Product categories (Book, Electronics, …) | Text, Image |
| [Ali-CCP](https://tianchi.aliyun.com/dataset/408) | 2018 | Advertising | 85M+ | Position ID | – |
| [AliAd](https://tianchi.aliyun.com/dataset/56) | 2018 | Advertising | 26M+ | Position ID | – |
| [Douban](https://www.kaggle.com/datasets/fengzhujoey/douban-datasetratingreviewside-information) | 2019 | Content / Social | 14M+ | Book, Movie, Music | Text |
| [HVIDEO](https://bitbucket.org/Catherine_Ma/pinet_sigir2019/src/master/HVIDEO/) | 2019 | Smart TV | 0.45M+ | V-domain, E-domain | – |
| [Taobao](https://tianchi.aliyun.com/dataset/9716) | 2019 | E-commerce | 1.4M+ | Theme (travel, party, baby care, …) | – |
| [MIND](https://msnews.github.io/) | 2020 | News | 15M+ | Genres (news, lifestyle, …) | Text |
| [AliExpress](https://tianchi.aliyun.com/dataset/74690) | 2020 | Searching | 2.3B+ | Countries (RU, ES, FR, NL, US) | – |
| [KuaiRand](https://kuairand.com/) | 2022 | Short-video | 322M+ | Position ID | Text |
| [Tenrec](https://static.qblv.qq.com/qblv/h5/algo-frontend/tenrec_dataset.html) | 2022 | Content | 190M+ | QK‑article, QK‑video, QB‑article, QB‑video | – |
| [AntM2C](https://www.atecup.com/dataSetDetailOpen/1) | 2024 | E-commerce | 110M+ | Service, voucher, video, ad | Text, Image |
| [T-ECD](https://huggingface.co/datasets/t-tech/T-ECD) | 2026 | E-commerce | 135B+ | Marketplace, Retail, Payments, Offers, Reviews | Text embeddings |

### Benchmarks

- **[RecBole‑CDR](https://github.com/RUCAIBox/RecBole-CDR)** – Unified framework for cross‑domain recommendation (based on RecBole)  
- **[Scenario‑Wise Rec](https://github.com/Xiaopengli1/Scenario-Wise-Rec)** – First benchmark dedicated to multi‑domain recommendation, with pipelines and models  
- **[MMLRec](https://github.com/alipay/MMLRec-A-Unified-Multi-Task-and-Multi-Scenario-Learning-Benchmark-for-Recommendation)** – Unified benchmark for multi‑task & multi‑domain recommendation

## Future Directions and Challenges

- **Generative Multi-Target Cross-Domain Recommendation.** [arXiv'25] · [Paper](https://arxiv.org/abs/2507.12871)

- **From ids to semantics: A generative framework for cross-domain recommendation with adaptive semantic tokenization.** [AAAI'26] · [Paper](https://arxiv.org/abs/2511.08006) · [Code](https://github.com/hupeiyu21/GenCDR)

- **AgentCF++: Memory-enhanced LLM-based Agents for Popularity-aware Cross-domain Recommendations.** [SIGIR'25] · [Paper](https://dl.acm.org/doi/epdf/10.1145/3726302.3730161) · [Code](https://github.com/jhliu0807/AgentCF-plus)

- **External Large Foundation Model: How to Efficiently Serve Trillions of Parameters for Online Ads Recommendation.** [WWW Companion'25] · [Paper](https://doi.org/10.1145/3701716.3715223)

- **Realizing Scaling Laws in Recommender Systems: A Foundation-Expert Paradigm for Hyperscale Model Deployment.** [arXiv'25] · [Paper](https://arxiv.org/abs/2508.02929)

- **Large Foundation Model for Ads Recommendation.** [arXiv'25] · [Paper](https://arxiv.org/abs/2508.14948)

- **Unlocking Scaling Law in Industrial Recommendation Systems with a Three-step Paradigm based Large User Model.** [WSDM'26] · [Paper](https://arxiv.org/abs/2502.08309)

- **MTFM: A Scalable and Alignment-free Foundation Model for Industrial Recommendation in Meituan.** [arXiv'26] · [Paper](https://arxiv.org/abs/2602.11235)

- **Meta Lattice: Model Space Redesign for Cost-Effective Industry-Scale Ads Recommendations.** [KDD'26] · [Paper](https://arxiv.org/abs/2512.09200)

- **Instructing and prompting large language models for explainable cross-domain recommendations.** [RecSys'24] · [Paper](https://dl.acm.org/doi/10.1145/3640457.3688137)

- **Improved Accuracy, Declining Orders: Uncovering the Vicious Competition Trap in Multi-Domain Recommendation.** [KDD'25] · [Paper](https://dl.acm.org/doi/epdf/10.1145/3711896.3737235)

- **The Double-Edged Sword of Knowledge Transfer: Diagnosing and Curing Fairness Pathologies in Cross-Domain Recommendation.** [WWW'26] · [Paper](https://doi.org/10.1145/3774904.3792703) · [Code](https://github.com/weixinchen98/CDFA)

## Contributing

Contributions are welcome. Please open an issue or pull request when adding a paper, dataset, benchmark, or implementation. For paper entries, include the title, venue and year, paper link, optional official code link, and the most appropriate DAR category. Please avoid duplicate entries and use the existing formatting style.
