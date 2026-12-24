## SLIC-Based Local Contrast Saliency Detection with Center Prior

基于 SLIC 超像素分割的局部对比度显著性检测算法，融合中心先验。  
A traditional bottom-up unsupervised saliency detection method using superpixel local contrast and center prior.

---

## 1. 简介 / Introduction

本项目对输入图像进行显著性检测：  
1. 使用 **SLIC** 将图像分割为超像素块；  
2. 在 **Lab** 色彩空间计算每个超像素与其局部邻域的颜色对比度；  
3. 融合 **中心先验**（边缘惩罚），压制背景干扰；  
4. 归一化后使用 `jet` 色带生成冷暖显著热力图。

This project implements unsupervised saliency detection based on superpixel segmentation and local contrast, with a center prior to suppress boundary background.

---

## 2. 环境依赖 / Requirements

- Python 3.10+
- numpy
- scikit-image
- matplotlib
- opencv-python (仅旧版保存用到，当前主流程可不依赖)
- pillow（读取 `.webp` 等格式）

安装命令：

```bash
pip install numpy scikit-image matplotlib opencv-python pillow -i https://pypi.tuna.tsinghua.edu.cn/simple
```

---

## 3. 算法流程 / Pipeline

```text
Input image
   │
   ▼
SLIC superpixel segmentation
   │
   ▼
Lab color feature extraction
   │
   ▼
Adjacency graph + BFS local neighborhood
   │
   ▼
Local color contrast score
   │
   ▼
Center prior weighting (edge suppression)
   │
   ▼
Min-max normalization
   │
   ▼
Jet colormap heatmap output
```

伪代码简版：

```text
1. Read image I, convert to Lab
2. SLIC: L ← slic(I, n_segments)
3. For each superpixel i: Lab mean color, center coordinate
4. Build superpixel adjacency graph
5. For each i:
       Neigh ← BFS(i, neighbor_radius)
       contrast ← mean(||color_i - color_j||), j ∈ Neigh
       spatial_weight ← 1 - 0.8 × dist_to_center / max_dist
       S[i] ← contrast × spatial_weight
6. Normalize S → [0,1]
7. Map S back to pixels
8. Save heatmap with jet colormap
```

---

## 4. 主要参数 / Key Parameters

| 参数 | 默认值 | 说明 |
|---|---:|---|
| `n_segments` | 150 | 超像素数量，越大块越细碎 |
| `compactness` | 10 | SLIC 块紧凑度，越大形状越规则 |
| `neighbor_radius` | 2 | BFS 局部对比邻域跳数 |
| `spatial_weight` 系数 | 0.8 | 中心先验边缘惩罚强度 |
| `cmap` | `jet` | 热力图色带，低值冷蓝高值暖红 |

---

## 5. 输入输出 / Input & Output

- 输入：图片文件夹，例如 `C:\Users\lenovo\Desktop\显著性检测预备集`
- 支持格式：`.webp`（可改 `ext` 支持 `.jpg/.png`）
- 命名约定：`1.webp` ~ `20.webp`
- 输出目录：`output/`
- 输出文件：
  - `{name}_原图.jpg`
  - `{name}_冷暖热力图.jpg`

---

## 6. 运行 / Run

```bash
python main.py
```

核心调用：

```python
img, sal_map, sal_norm = local_contrast_saliency(
    image_path,
    n_segments=150,
    neighbor_radius=2
)
```

---

## 7. 注意事项 / Notes

- OpenCV 的 `cv2.imwrite` 在中文路径下可能静默失败，建议使用 `matplotlib.pyplot.imsave` 保存图片。
- `.webp` 图片可能带透明通道，代码会自动只保留前三个 RGB 通道。
- `neighbor_radius` 过大（如 50）会导致背景泛红；过大 `n_segments`（如 1000）会导致碎斑噪点。
- 中心先验对非居中主体可能过度压制；后续可改用边缘背景先验。

---

## 8. 算法特点 / Characteristics

**优点**
- 无需训练，无监督，计算简单
- 对背景简单、主体居中、颜色突出的图像效果较好
- 热力图直观，冷暖对比明显

**局限**
- 只依赖 Lab 颜色对比，缺乏语义理解
- 复杂纹理背景（草丛、花丛、斑纹）易误检
- 中心先验会误杀非居中主体
- 超像素块状边界明显

---

## 9. 可拓展优化 / Possible Improvements

- 用边缘背景建模替代纯中心先验
- 引入纹理/边缘特征（Sobel）低权重辅助
- 超像素级轻平滑或后处理滤波
- 参数自适应（按图像分辨率调整 `n_segments`）
- 替换为深度学习显著性模型（如 U2Net、BASNet）

---

## 10. Citation / 参考描述

如果需要在报告或 PPT 中描述：

> **SLIC-Based Local Contrast Saliency with Center Prior**  
> A bottom-up unsupervised saliency detection method using SLIC superpixels, Lab color local contrast, and center prior edge suppression, visualized with a jet colormap heatmap.
