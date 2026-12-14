<a name="top"></a>
<h1 align="center">🌧️ RainSpike</h1>

<p align="center">
  <strong>Unweaving Rain with Ordered Spikes:<br>
  Vision-Inspired Spiking Neural Networks for Image Deraining</strong>
</p>

<p align="center">
  <a href="https://scholar.google.com/citations?user=wA3Op6cAAAAJ&amp;hl=zh-CN">Tianyu Song</a><sup>1</sup> &ensp;
  <a href="https://cschenxiang.github.io/">Xiang Chen</a><sup>2</sup> &ensp;
  <a href="https://orcid.org/0000-0002-2498-7407">Naiyao Wang</a><sup>1</sup> &ensp;
  <a href="https://orcid.org/0009-0008-5570-3324">Shumin Fan</a><sup>1</sup> &ensp;
  <a href="https://orcid.org/0000-0002-3016-6197">Seán McLoone</a><sup>3</sup> &ensp;
  <a href="https://orcid.org/0000-0001-9296-9975">Hongbo Liu</a><sup>1</sup>
  <br>
  <sub><sup>1</sup> Dalian Maritime University &nbsp; · &nbsp; <sup>2</sup> Nanjing University of Science and Technology &nbsp; · &nbsp; <sup>3</sup> Queen’s University Belfast</sub>
</p>

<p align="center">
  <a href="#method">🧠&nbsp;Method</a> &ensp;
  <a href="#results">📊&nbsp;Results</a> &ensp;
  <a href="#datasets">📦&nbsp;Datasets</a> &ensp;
  <a href="#setup">🛠️&nbsp;Setup</a> &ensp;
  <a href="#inference">⚡&nbsp;Inference</a> &ensp;
  <a href="#evaluation">📐&nbsp;Evaluation</a>
</p>

<p align="center">
  <img src="assets/rainspike/rain200h-input.png" width="49%" alt="Rainy input with heavy streaks across a lakeside building">
  <img src="assets/rainspike/rain200h-output.png" width="49%" alt="RainSpike output showing the window frames, rooflines, and trees">
  <br>
  <sub><strong>Rain200H · Image 102</strong> &nbsp; | &nbsp; Rainy input (left) and RainSpike output (right)</sub>
</p>

**RainSpike** removes rain streaks from a single image by encoding local frequencies as ordered spikes. Two pathways distinguish rain from fine background details such as window frames, roof tiles, and branches.

<details>
<summary><strong>Read the abstract</strong></summary>

Single-image deraining is vital for reliable visual perception in outdoor vision systems, where spiking neural networks (SNNs) have emerged as a promising energy-efficient paradigm for low-power image restoration. However, achieving high restoration fidelity without sacrificing energy efficiency remains challenging for SNNs, as threshold-driven binary firing tends to discard weak structural cues and blurs the distinction between sparse rain streaks and fine background textures within a unified spiking representation.

To overcome these limitations, we propose RainSpike, an efficient SNN designed to preserve continuous information during spike encoding and decouple rain modeling from background reconstruction. Specifically, we introduce a Frequency-Ordered Spiking Unit (FOSU) that transforms local features into zigzag-ordered spectral states and performs progressive membrane integration with residual propagation, mitigating quantization-induced information loss while supporting exact binary-event inference.

Building upon these representations, we design a Cooperative Spike Modulation Block (CSMB) comprising a Rain-Discriminative Pathway and a Context-Preserving Pathway, coordinated by Cross-Pathway Competitive Gating (CPCG) to suppress structurally unsupported rain activations and reinforce coherent textures. Extensive experiments across daytime synthetic, nighttime, and real-world benchmarks demonstrate that RainSpike achieves state-of-the-art performance among SNN-based deraining models and performs favorably against advanced full-precision artificial neural networks (ANNs) while maintaining low computational and energy overhead.

</details>

<a name="updates"></a>
📢 Updates
- Training code: The training code will be released after paper acceptance.
<!--
Maintainer: the submission date in the source draft is in the future as of
14 December 2026. Verify the date and status before enabling this entry.

- **Dec. 24, 2026:** Paper submitted.
--><a name="method"></a>
<!-- Publish this entry only after confirming the submission date.
## News

- **Dec. 24, 2026** — We submitted the paper.
-->

## Method

A faint rain streak and a thin wire can trigger similar spikes. RainSpike accumulates weak signals across frequencies and uses the surrounding features to identify continuous edges.

<p align="center">
  <a href="assets/rainspike/architecture.png"><img src="assets/rainspike/architecture.png" width="100%" alt="RainSpike architecture showing the encoder–decoder operating over four time steps, the two pathways in each CSMB, and the FOSU frequency scan"></a>
</p>

- **Frequency-Ordered Spiking Unit (FOSU)** processes local discrete cosine transform (DCT) coefficients in zigzag order. It carries the residual membrane potential from one step to the next so that weak responses can accumulate before firing.
- **Cooperative Spike Modulation Block (CSMB)** separates rain detection from background reconstruction. The Rain-Discriminative Pathway responds to streaks, while the Context-Preserving Pathway tracks continuous edges and textures.
- **Cross-Pathway Competitive Gating (CPCG)** compares the two responses within each block. It suppresses isolated rain responses and retains details supported by the surrounding structure.

## Results

<details>
<summary><strong>View nighttime and real-world examples</strong></summary>

<p align="center">
  <img src="assets/rainspike/night-input.jpg" width="49%" alt="Nighttime road seen through a windshield covered with rain streaks and drops">
  <img src="assets/rainspike/night-output.jpg" width="49%" alt="RainSpike output with clearer vehicles and road markings">
  <br>
  <sub><strong>HQ-NightRain · SD</strong> &nbsp; | &nbsp; Rainy input (left) and RainSpike output (right)</sub>
</p>

<p align="center">
  <img src="assets/rainspike/real-input.png" width="49%" alt="Yellow flowers partially obscured by bright rain streaks">
  <img src="assets/rainspike/real-output.png" width="49%" alt="RainSpike output showing the edges of the petals and leaves">
  <br>
  <sub><strong>RealRain1k-H · Image 56</strong> &nbsp; | &nbsp; Rainy input (left) and RainSpike output (right)</sub>
</p>

</details>

Tables I–III of the paper report these scores for RainSpike. PSNR and SSIM are measured on the luminance channel (Y) of YCbCr images.

| Setting | Benchmark | PSNR (dB) ↑ | SSIM ↑ | LPIPS ↓ |
|:---|:---|---:|---:|---:|
| Daytime | Rain12 | 37.95 | 0.9715 | 0.0258 |
| Daytime | Rain200L | 40.25 | 0.9875 | 0.0092 |
| Daytime | Rain200H | 30.84 | 0.9179 | 0.0861 |
| Daytime | Rain1200 | 35.04 | 0.9417 | 0.0650 |
| Nighttime | HQ-NightRain · RS | 43.14 | 0.9925 | 0.0102 |
| Nighttime | HQ-NightRain · RD | 34.25 | 0.9525 | 0.1238 |
| Nighttime | HQ-NightRain · SD | 40.55 | 0.9885 | 0.0241 |
| Nighttime | GTAV-NightRain | 39.26 | 0.9796 | 0.0327 |
| Real-world | RealRain1k-L | 38.73 | 0.9822 | 0.0478 |
| Real-world | RealRain1k-H | 37.27 | 0.9780 | 0.0601 |

**HQ-NightRain** covers rain streaks (RS), raindrops (RD), and combined streaks and drops (SD).

## Datasets

Each Baidu Netdisk link includes the access code. If prompted, enter the code in the last column.

| Dataset | Baidu Netdisk | Access code |
|:---|:---:|:---:|
| Rain12 | [Download](https://pan.baidu.com/s/1mrXshB3Y0qO205aRR_lZaw?pwd=9ojl) | `9ojl` |
| Rain200L | [Download](https://pan.baidu.com/s/1wzvNW7UgLsSZbLd_lFfpyA?pwd=s6v0) | `s6v0` |
| Rain200H | [Download](https://pan.baidu.com/s/1pPF4CL7rvKRVvkVkJ0C8RA?pwd=k2iv) | `k2iv` |
| Rain1200 | [Download](https://pan.baidu.com/s/1RlzbJa8XtCBUHXrJfxqiIQ?pwd=ajnz) | `ajnz` |
| RW_Rain | [Download](https://pan.baidu.com/s/1GM85dkgxf8CyuwlhOV4e8Q?pwd=23vf) | `23vf` |
| HQ-NightRain | [Download](https://pan.baidu.com/s/1IO1VTFXT3g9AM5bLgBGLnA?pwd=y888) | `y888` |
| GTAV-NightRain | [Download](https://pan.baidu.com/s/1IboqmwDTDsYUM7BslamYDA?pwd=44ur) | `44ur` |
| RealRain1k_L | [Download](https://pan.baidu.com/s/1HX0o_EBWT2b2wGHRUaxygA?pwd=b7mk) | `b7mk` |
| RealRain1k_H | [Download](https://pan.baidu.com/s/1CYuVTbF50ODemN3A5hUG0g?pwd=pwcu) | `pwcu` |

### Data and checkpoints

The commands below use Rain200H as an example. Inference requires the rainy images and a matching checkpoint. Evaluation also requires the clean targets.

| Path | Contents |
|:---|:---|
| `data/Rain200H/test/input/` | Rainy images |
| `data/Rain200H/test/target/` | Clean reference images with matching filenames |
| `pretrained_models/Rain200H.pth` | Rain200H checkpoint |
| `results/Rain200H/` | Restored images written by the inference script |

**Pretrained models.** No checkpoint download is linked here yet. If you already have the weights, place them at the path above or pass their location with `--weights`.

<!-- Add verified checkpoint links here when available. -->

## Setup

`Python 3.8` &nbsp; `PyTorch 1.9.1` &nbsp; `CUDA 11.1` &nbsp; `cuDNN 8.0.5`

Run the commands from the repository root in a Bash shell.

```bash
conda create -n RainSpike python=3.8 -y
conda activate RainSpike

python -m pip install torch==1.9.1+cu111 torchvision==0.10.1+cu111 \
  -f https://download.pytorch.org/whl/torch_stable.html
python -m pip install numpy==1.24.4 opencv-python Pillow PyYAML tqdm \
  spikingjelly lpips==0.1.4
```

Use a [SpikingJelly release](https://pypi.org/project/spikingjelly/0.0.0.0.14/) that provides `spikingjelly.activation_based`. For the accelerated CuPy backend, install the [CuPy wheel](https://docs.cupy.dev/en/stable/install.html) that matches your local CUDA toolkit.

<details>
<summary><strong>Check the installation</strong></summary>

```bash
python -c "import cv2, yaml, lpips; from spikingjelly.activation_based import functional"
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())"
```

The last value should be `True` for GPU inference. If you use a different CUDA version, select a matching build from the [PyTorch installation archive](https://pytorch.org/get-started/previous-versions/).

</details>

## Inference

Run RainSpike on all images in the input directory. The script keeps the original filenames and creates the output directory if needed.

```bash
python test_new.py \
  --config config.yaml \
  --weights pretrained_models/Rain200H.pth \
  --input_dir data/Rain200H/test/input \
  --result_dir results/Rain200H
```

The default patch size is 96 × 96 pixels. If GPU memory is limited, add `--batch_size 8` to process fewer patches at a time.

## Evaluation

Compare the restored images with the clean targets. You can skip inference if you already have the restored images.

```bash
python evaluation.py \
  --generated_images_path results/Rain200H \
  --target_path data/Rain200H/test/target \
  --crop_border 4
```

The script reports per-image scores and dataset means. It excludes a four-pixel border for PSNR and SSIM and computes LPIPS on full-color images using AlexNet. Keep the filenames and image dimensions consistent across both directories.

<details>
<summary><strong>Reproducing the results</strong></summary>

- Use the checkpoint for the corresponding benchmark. A model trained on synthetic rain may leave residual streaks in real photographs.
- Keep the crop border, color space, and LPIPS backbone fixed when comparing methods. Hardware and software differences can cause small numerical variations.

</details>

## Training

We plan to release the training code after the paper is accepted. For paired training data, place rainy images in `data/Rain200H/train/input/` and the matching clean images in `data/Rain200H/train/target/`.

<!-- Training release: set train_dir and val_dir in config.yaml, then run python main.py --config config.yaml. -->

## Acknowledgments

RainSpike builds on [Restormer](https://github.com/swz30/Restormer), [SpikingJelly](https://github.com/fangwei123456/spikingjelly), and [ESDNet](https://github.com/MingTian99/ESDNet-IJCAI2024). We thank the authors for sharing their code.

## Contact

For questions about the code or results, contact [Tianyu Song](mailto:songtianyu@dlmu.edu.cn). For implementation issues, please include your command, environment, and error message.

Visit [LowLevelCV](https://www.lowlevelcv.com) for more low-level vision research and resources.

<p align="right"><a href="#top">↑ Back to top</a></p>
