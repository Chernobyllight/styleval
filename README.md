# 🎨 StyleVal

**English** | [简体中文](README_zh.md)

## 📖 1. Overview

A collection of images for image style transfer validation. It contains **122 images**, all at **512×512** resolution, in JPG and PNG formats (approximately **14.55 MiB** in total).

For the related model and paper, see [SaMam](https://github.com/Chernobyllight/SaMam).

## 📂 2. Data structure

```text
styleval/
├── README.md
├── README_zh.md
├── content/              # 50 images
├── style/                # 57 images
├── content_real_world/   # 7 images
└── style_real_world/     # 8 images
```

### 🖼️ 2.1 Content and style images

Use `content/` for content images and `style/` for style references. Filenames in all four folders use three-digit numbers, such as `001.jpg`, `011.jpg`, and `005.png`. Numeric IDs and file extensions are preserved.

### 🌍 2.2 Real-world subset

The additional subset is stored in `content_real_world/` and `style_real_world/`, with content images and style references, respectively.

## 🚀 3. Usage

Download the repository using **Code → Download ZIP**, or clone it:

```bash
git clone https://github.com/Chernobyllight/styleval.git
```

Point your style transfer program to the content and style directories you want to use. The repository contains input images; stylized outputs should be generated with your own method.

No pairing manifest is included. Choose content–style pairs explicitly and keep the same pairs across methods when comparing results. Folder numbering alone is not a pairing specification.

## 📚 4. Citation

If you use this image collection in your research, please cite [SaMam (CVPR 2025)](https://openaccess.thecvf.com/content/CVPR2025/papers/Liu_SaMam_Style-aware_State_Space_Model_for_Arbitrary_Image_Style_Transfer_CVPR_2025_paper.pdf):

```bibtex
@inproceedings{liu2025samam,
  title={SaMam: Style-aware State Space Model for Arbitrary Image Style Transfer},
  author={Liu, Hongda and Wang, Longguang and Zhang, Ye and Yu, Ziru and Guo, Yulan},
  booktitle={Proceedings of the Computer Vision and Pattern Recognition Conference},
  pages={28468--28478},
  year={2025}
}
```
