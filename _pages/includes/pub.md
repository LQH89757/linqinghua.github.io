
# 📝 Publications 
## 🧑‍🎨 Generative Model
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MedIA 2026</div><img src='images/PDSR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Ultrasound Localization Microscopy Learned From Power Doppler by Uncertainty
Frequency Density Estimation and Semantic Consistency Awareness](https://www.sciencedirect.com/science/article/abs/pii/S1361841526001234) \\
**Qinghua Lin†**, Xuan Ren†,  Boqian Zhou, Junyi Wang, Xin Liu

[**Project**](https://github.com/LQH89757/PDSR) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:LkGwnXOMwfcC'></span></strong>
- We design a Patch Consistency Regularization. By simply randomly swapping patches and constraining the consistency of network input and output, achieving cross-region information interaction in source domain PD images.
- We propose a Semantic Consistency Aware module that uses a discriminator to guide the sampling and selection of key position patches, aligning the covariance matrices of both, to maintain semantic content consistency between PD images and ULM images.
- We propose a Density Variation Constraint based on uncertainty frequency domain density estimation. By constraining the mapping of high information density regions in PD images to high information density regions in ULM images, we further enhance the authenticity of the generated images.
- We construct an ultrasound dataset comprising 541 pairs of matched PD and ULM images. Extensive ablation studies and experiments on the constructed rat brain dataset verify the effectiveness of the proposed PDSR.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">PR 2025</div><img src='images/WtNGAN.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[WtNGAN: Unpaired image translation from white light images to narrow-band images](https://arxiv.org/abs/2006.04558) \\
**Qinghua Lin**, Zuoyong Li,  Kun Zeng, Jie Wen, Yuting Zhang, Jian Chen

[**Project**](https://github.com/AlchemyEmperor/WtNGAN) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:LkGwnXOMwfcC'></span></strong>
- We utilize contrastive learning and structural consistency constraints to facilitate detailed translation from white light images to narrow-band light images while preserving the structure of the generated images.
- For the first time, we introduce Vision Mamba to the field of unpaired image translation. The generator based on Vision Mamba enhances the detailed representation of gastroscopic white light images to narrow-band light images by establishing long-range dependencies.
- We conduct extensive experiments on a self-built gastroscopic dataset and the BraTS2021 dataset, and the experimental results demonstrate that the proposed method outperforms the current state-of-the-art unpaired image translation methods.
</div>
</div>

## 🎙 Image Classification

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">arXiv 2025</div>
      <img src='images/MICS1.png' alt="sym1" style="width:100%; display:block; margin-bottom:10px;">
      <img src='images/MICS.png' alt="sym2" style="width:100%; display:block;">
</div>
</div>
<div class='paper-box-text' markdown="1">

[Multimodal Medical Image Classification via Synergistic Learning Pre-training](https://arxiv.org/abs/2509.17492) \\
**Qinghua Lin**, Guang-Hai Liu, Zuoyong Li, Yang Li, Yuting Jiang, Xiang Wu

[**Project**](https://github.com/LQH89757/MICS) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:LkGwnXOMwfcC'></span></strong>
- To the best of our knowledge, we propose the first multimodal-based semi-supervised medical image classification method by rethinking the implementation of
multimodal in semi-supervised learning.
- We propose a synergistic learning pretraining framework that combines consistency, reconstructive, and aligned learning, effectively enhancing the model’s multimodal representation capability in a self-supervised way.
- We propose a multimodal fusion fine-tuning method based on feature distribution shift, effectively alleviating the overfitting risk caused by the lack of labeled samples and mitigating the model’s perceptual differences between the fusion and initial modalities.
- We conduct extensive experiments using two public gastroscopy image datasets, where the paired modality images are generated from WtNGAN to verify the feasibility of using multimodal images as augmented samples. The experimental results show that the proposed method achieves promising results in multimodal medical image classification.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCSVT 2025</div><img src='images/SIAVC.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SIAVC: Semi-Supervised Framework for Industrial Accident Video Classification](https://arxiv.org/abs/2006.04558) \\
Zuoyong Li, **Qinghua Lin**, Haoyi Fan, Tiesong Zhao, David Zhang

[**Project**](https://github.com/AlchemyEmperor/SIAVC) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:LkGwnXOMwfcC'></span></strong>
- We propose a Video Cross-set Augmentation Module (VCAM) by incorporating high-confidence unlabeled samples into the augmentation queue and generating various pseudo-label samples through interpolation, to mitigate the sampling experience mismatch while expanding the training data.
- We propose a Super Augmentation Block (SAB) that adds random mask and Gaussian noise to frames based on historical losses to re-augment high-confidence samples. SAB allows for the re-utilization of these strongly augmented samples for better consistency regularization.
- We propose a multi-class accident video dataset called Express Center Accidents 9 (ECA9). ECA9 comprises nine typical accidents in hub-level express processing centers, and provides video-level labels and frame-level anomaly labels. To the best of our knowledge, ECA9 is the first surveillance video dataset for industrial accident scenes.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ESWA 2024</div><img src='images/FireMatch.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ FireMatch: A semi-supervised video fire detection network based on consistency and distribution alignment](https://arxiv.org/abs/2006.04558) \\
**Qinghua Lin**, Zuoyong Li, Kun Zeng, Haoyi Fan, Wei Li, Xiaoguang Zhou

[**Project**](https://speechresearch.github.io/fastspeech2/) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:LkGwnXOMwfcC'></span></strong>
- To fully leverage unlabeled data, we extend consistency regularization with a self-adaptive pseudo-label to the video classification field. Generating enough high-quality pseudo-label data for training helps the model achieve accurate fire video classification.
- For addressing the problem of imbalanced labeled and unlabeled data leading to mismatched sampling experiences, we propose video cross-set sample augmentation combined with adversarial distribution alignment to generate additional labeled samples and alleviate this bias.
- We conduct extensive experiments and ablation studies on public datasets and compare our method with state-of-the-art semi supervised methods. The experimental results demonstrate the effectiveness of the proposed method.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ESWA 2024</div><img src='images/ReCLR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Leukocyte classification using relative-relationship-guided contrastive learning](https://arxiv.org/abs/2006.04558) \\
Zuoyong Li, **Qinghua Lin**, Jiawei Wu, Taotao Lai, Rongteng Wu, David Zhang

[**Project**](https://github.com/AlchemyEmperor/ReCLR) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:LkGwnXOMwfcC'></span></strong>
- We introduce the heuristic-guided strategy of contrastive learning, which provides positive and negative samples based on relative distance knowledge. This strategy addresses the bottleneck of contrast views in contrast learning resulting from different classes being sensitive to different data expansions.
- We propose a Relative-Relationship-Guided Contrastive Learning Representation (ReCLR) framework for the leukocyte classification, which introduces the prior distance knowledge to mine positive pairs with the adversarial relative relationship and negative pairs with entropy constraint.
- We conduct extensive experiments and compare ReCLR with several state-of-the-art methods on real leukocyte datasets. The results show that our method achieves better classification performance in different evaluation protocols, including linear evaluation, domain transfer, and finetuning, which shows the effectiveness of proposed method.
</div>
</div>

## 🎙 Image Segmentation
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EAAI 2023</div><img src='images/DeepCrackAT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DeepCrackAT: An effective crack segmentation framework based on learning multi-scale crack features](https://papers.nips.cc/paper/DeepCrackAT.pdf) \\
**Qinghua Lin**, Wei Li, Xiangpan Zheng, Haoyi Fan, Zuoyong Li

[**Project**](https://github.com/AlchemyEmperor/DeepCrackAT) <strong><span class='show_paper_citations' data='4FA6C0AAAAAJ:qjMakFHDy7sC'></span></strong>

- We propose a deep crack convolutional network, named DeepCrackAT, which utilizes an Attention mechanism to fuse multi-scale features from convolution and Tokenized MLP for crack segmentation.
- For irregularly distributed cracks, we use the hybrid dilated convolutions to increase the receptive field of convolutional operations and capture more crack features. Additionally, the proposed method employs a tokenized multilayer perceptron to project high-dimensional crack features into a low dimension space, enhancing the network’s ability of noise resistance.
- We introduce the convolutional block attention module to construct an attentional skip-layer fusion block for multi-scale feature fusion. This helps to enhance the network’s perception of the critical crack region and alleviate the problem of information loss in thick crack segmentation.
</div>
</div>


## Others
- `INS 2027` [A Task-Adaptive Framework for Unpaired Echocardiographic View Standardization via Structural Restoration and Domain Alignment](https://www.sciencedirect.com/science/article/abs/pii/S0020025526015732), Guisheng Ding, Songyi Xiao, Zuoyong Li, **Qinghua Lin**, et al.
- `TIM 2025` [KAC-Unet: A Medical Image Segmentation with the Adaptive Group Strategy and Kolmogorov-Arnold Network](https://ieeexplore.ieee.org/abstract/document/10902616), Shiying Lin, Rong Hu, Zuoyong Li, **Qinghua Lin**, et al.
- `ACMM MM 2025` [Gradient-Aware Revitalization of Non-Effective Samples in Medical Image Segmentation](https://openreview.net/forum?id=9i5linCkoY#discussion), Shiying Lin, Rong Hu, Zuoyong Li, **Qinghua Lin**, et al.
-  `计算机工程与应用 2025` [多维层次语义蒸馏引导下的深度学习模型压缩方法](https://ieeexplore.ieee.org/abstract/document/10902616), 陈碧霞, **林清华**, et al.
