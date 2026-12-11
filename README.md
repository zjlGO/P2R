<h1 align="center">Patches to Regions (P2R)</h1>

<p align="center"><strong>Spatially Coherent Diagnostic Region Modeling for Few-Shot Whole Slide Image Classification</strong></p>

<p align="center">
  Jialong Zhong, Miao Zhang, Tingwei Liu, Kai Peng, Baokun Yue, Leiye Liu,<br>
  Jiahong Jiang, Wei Ji, Jingjing Li, Rui Xu, and Yongri Piao
</p>

<p align="center">
  <a href="https://aaai.org/conference/aaai/aaai-27/"><img alt="AAAI 2027" src="https://img.shields.io/badge/AAAI-2027-54446f?style=flat-square"></a>
  <img alt="Open-source code coming soon" src="https://img.shields.io/badge/Code-coming%20soon-286f68?style=flat-square">
</p>

<p align="center">
  <img src="assets/patches-to-regions.png" width="100%" alt="Schematic of the same tissue grid before and after region identification. Scattered patches respond to diagnostic text on the left. Two connected candidate regions are outlined on the right.">
</p>

## Overview

A tumor cell cluster or an abnormal gland can span several patches in a whole slide image. P2R uses pathology descriptions to identify connected regions, then combines regional and patch-level predictions for classification with few labeled slides.

- **Text-Guided Adaptive Region Identification (TARI)** uses strong local responses to diagnostic text as seeds. Neighboring patches with supporting evidence determine the extent of each candidate region.
- **Region-Level Diagnostic Cue Modeling (RDCM)** builds one textual cue per region. The cue guides Mamba as it scans the slide, giving each region a visual representation informed by the surrounding tissue.

The open-source implementation will be released in this repository.

<details>
<summary><strong>Cite this paper</strong></summary>

```bibtex
@inproceedings{zhong2027p2r,
  title = {Patches to Regions: Spatially Coherent Diagnostic Region Modeling for Few-Shot Whole Slide Image Classification},
  author = {Zhong, Jialong and Zhang, Miao and Liu, Tingwei and
          Peng, Kai and Yue, Baokun and Liu, Leiye and
          Jiang, Jiahong and Ji, Wei and Li, Jingjing and
          Xu, Rui and Piao, Yongri},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year = {2027}
}
```

</details>
