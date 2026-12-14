<!---
# Unweaving Rain with Ordered Spikes: Vision-Inspired Spiking Neural Networks for Image Deraining
--->
<div align="center">

# 【🔥】Unweaving Rain with Ordered Spikes: Vision-Inspired Spiking Neural Networks for Image Deraining
</div>

> <!--Unweaving Rain with Ordered Spikes: Vision-Inspired Spiking Neural Networks for Image Deraining-->
> 
>  [Tianyu Song](https://scholar.google.com/citations?user=wA3Op6cAAAAJ&hl=zh-CN), [Xiang Chen](https://cschenxiang.github.io/), Naiyao Wang, Shumin Fan, Seán McLoone, Hongbo Liu,
>
> <!--- Dalian Maritime University, Queen’s University Belfast and Nanjing University of Science and Technology -->
>
> <!--Primary contact: Tianyu Song(songtianyu@dlmu.edu.cn)-->
>
> Welcome to visit our website(专注底层视觉领域的信息服务平台) for low-level vision: https://www.lowlevelcv.com
> 
> **Abstract:** 
Single-image deraining is vital for reliable visual perception in outdoor vision systems, where spiking neural networks (SNNs) have emerged as a promising energy-efficient paradigm for low-power image restoration. However, achieving high restoration fidelity without sacrificing energy efficiency remains challenging for SNNs, as threshold-driven binary firing tends to discard weak structural cues and blurs the distinction between sparse rain streaks and fine background textures within a unified spiking representation. To overcome these limitations, we propose RainSpike, an efficient SNN designed to preserve continuous information during spike encoding and decouple rain modeling from background reconstruction. Specifically, we introduce a Frequency-Ordered Spiking Unit (FOSU) that transforms local features into zigzag-ordered spectral states and performs progressive membrane integration with residual propagation, mitigating quantization-induced information loss while supporting exact binary-event inference. Building upon these representations, we design a Cooperative Spike Modulation Block (CSMB) comprising a Rain-Discriminative Pathway and a Context-Preserving Pathway, coordinated by Cross-Pathway Competitive Gating (CPCG) to suppress structurally unsupported rain activations and reinforce coherent textures. Extensive experiments across daytime synthetic, nighttime, and real-world benchmarks demonstrate that RainSpike achieves state-of-the-art performance among SNN-based deraining models and performs favorably against advanced full-precision artificial neural networks (ANNs) while maintaining low computational and energy overhead.


<!---
## News

- **Dec. 24, 2026:** Paper submitted. 

## Preparation

## Datasets
<table>
<thead>
  <tr>
    <th>Dataset</th>
    <th>Rain12</th>
    <th>Rain200L</th>
    <th>Rain200H</th>
    <th>Rain1200</th>
    <th>RW_Rain</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Baidu Cloud</td>
    <td> <a href="https://pan.baidu.com/s/1mrXshB3Y0qO205aRR_lZaw?pwd=9ojl 提取码：9ojl">Download</a> </td>
    <td align="center"> <a href="https://pan.baidu.com/s/1wzvNW7UgLsSZbLd_lFfpyA?pwd=s6v0 提取码：s6v0 ">Download</a> </td>
    <td> <a href="https://pan.baidu.com/s/1pPF4CL7rvKRVvkVkJ0C8RA?pwd=k2iv 提取码：k2iv">Download</a> </td>
    <td> <a href="https://pan.baidu.com/s/1RlzbJa8XtCBUHXrJfxqiIQ?pwd=ajnz 提取码：ajnz">Download</a> </td>
    <td> <a href="https://pan.baidu.com/s/1GM85dkgxf8CyuwlhOV4e8Q?pwd=23vf 提取码：23vf">Download</a> </td>
  </tr>
</tbody>
</table>

## 🤖 Pre-trained Models


### Install

We test the code on PyTorch 1.9.1 + CUDA 11.1 + cuDNN 8.0.5.

1. Create a new conda environment
```
conda create -n RainSpike python=3.8
conda activate RainSpike 
```

2. Install dependencies
```
pip install torch==1.9.1+cu111 torchvision==0.10.1+cu111 torchaudio==0.9.1 -f https://download.pytorch.org/whl/torch_stable.html

pip install matplotlib scikit-image opencv-python numpy einops math natsort tqdm lpips time tensorboardX
```

### Download

You can download the pre-trained models and datasets on BaiduPan.

The final file path should be the same as the following:

```
┬─ pretrained_models
│   ├─ Rain12.pth
│   ├─ Rain200H.pth
│   ├─ ... (model name)
│   └─ ... (exp name)
└─ data
    ├─ Rain200L
    ├─ Rain200H
    │├─ train
    ││  ├─ input
    ││  │  └─ ... (image filename)
    ││  │  └─ target
    ││  │  └─ ... (corresponds to the former)
    │└─ test
    │    └─ ...
    └─ ... (dataset name)

```
### 🛠️ Training, Testing and Evaluation

### Train
The training code will be released after the paper is accepted.
You should change the path to yours in the `Train.py` file.  Then run the following script to test the trained model:

```sh
python train.py
```

### Test
You should change the path to yours in the `Test.py` file.  Then run the following script to test the trained model:

```sh
python test.py
```


### Evaluation
You should change the path to yours in the `dataset_load.py` file.  Then run the following script to test the trained model:

```sh
python evaluation.py
```
It is recommended that you can download the visual deraining results and retest the quantitative results on your own device and environment.


### 🚀 Visual Results



## 🚨 Notes

1. Send e-mail to songtianyu@dlmu.edu.cn if you have critical issues to be addressed.
2. Please note that there exists the slight gap in the final version due to errors caused by different testing devices and environments. 
3. Because the synthetic dataset is not realistic enough, the trained models may not work well on real world datasets.


## 👍 Acknowledgment

This code is based on the [Restormer](https://github.com/swz30/Restormer), [spikingjelly](https://github.com/fangwei123456/spikingjelly) and [ESDNet](https://github.com/MingTian99/ESDNet-IJCAI2024). Thanks for their awesome work.
