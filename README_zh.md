# 🎨 StyleVal

[English](README.md) | **简体中文**

## 📖 1. 简介

用于图像风格迁移验证的图像集合，共 **122 张图片**，分辨率均为 **512×512**，格式为 JPG 和 PNG，总大小约 **14.55 MiB**。

相关模型和论文见 [SaMam](https://github.com/Chernobyllight/SaMam)。

## 📂 2. 数据结构

```text
styleval/
├── README.md
├── README_zh.md
├── content/              # 50 张图片
├── style/                # 57 张图片
├── content_real_world/   # 7 张图片
└── style_real_world/     # 8 张图片
```

### 🖼️ 2.1 内容图与风格图

`content/` 存放内容图，`style/` 存放风格参考图。四个目录中的文件名统一为三位数字，例如 `001.jpg`、`011.jpg` 和 `005.png`，原有编号与扩展名保持不变。

### 🌍 2.2 Real-world 子集

额外的 Real-world 子集分别位于 `content_real_world/` 和 `style_real_world/`，对应内容图与风格参考图。

## 🚀 3. 使用方法

点击 **Code → Download ZIP** 下载，或克隆仓库：

```bash
git clone https://github.com/Chernobyllight/styleval.git
```

将风格迁移程序的内容图路径和风格图路径指向所需目录。仓库提供输入图片，风格化结果由你使用的方法生成。

仓库未提供配对清单。请自行明确内容图与风格图的配对，并在比较不同方法时使用相同的配对。文件编号本身不构成配对规则。

## 📚 4. 引用

如果在研究中使用本图像集合，请引用 [SaMam（CVPR 2025）](https://openaccess.thecvf.com/content/CVPR2025/papers/Liu_SaMam_Style-aware_State_Space_Model_for_Arbitrary_Image_Style_Transfer_CVPR_2025_paper.pdf)：

```bibtex
@inproceedings{liu2025samam,
  title={SaMam: Style-aware State Space Model for Arbitrary Image Style Transfer},
  author={Liu, Hongda and Wang, Longguang and Zhang, Ye and Yu, Ziru and Guo, Yulan},
  booktitle={Proceedings of the Computer Vision and Pattern Recognition Conference},
  pages={28468--28478},
  year={2025}
}
```
