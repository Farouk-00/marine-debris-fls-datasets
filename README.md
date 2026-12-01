# Marine Debris FLS — Watertank Segmentation (annotated)

Annotated forward-looking sonar (FLS) images of marine debris in a water tank, captured with an ARIS Explorer 3000. This is the annotated subset described in the paper below: **1868 sonar images**, each with a semantic segmentation mask and bounding-box annotations.

> This repository is a copy of the `watertank-segmentation` folder of the original dataset by M. Valdenegro-Toro et al.:
> https://github.com/mvaldenegro/marine-debris-fls-datasets (commit `4a77998`).
> All credit goes to the original authors. The original repository has no license file; please cite their paper if you use the data.

## Contents

| Folder | Files | Format |
|---|---|---|
| `Images/` | 1868 | sonar images, PNG |
| `Masks/` | 1868 | segmentation masks, PNG, pixel value = class id |
| `BoxAnnotations/` | 1868 | bounding boxes, Pascal VOC XML |

Files share the same base name across folders, e.g. `Images/marine-debris-aris3k-0.png`, `Masks/marine-debris-aris3k-0.png`, `BoxAnnotations/marine-debris-aris3k-0.xml`.

## Classes

| Pixel value | Class |
|---|---|
| 0 | Background |
| 1 | Bottle |
| 2 | Can |
| 3 | Chain |
| 4 | Drink-carton |
| 5 | Hook |
| 6 | Propeller |
| 7 | Shampoo-bottle |
| 8 | Standing-bottle |
| 9 | Tire |
| 10 | Valve |
| 11 | Wall |

Labels were made with LabelMe by Deepak Singh (Netaji Subhas Institute of Technology). Sample image with labels:

![](img.png)

## Citation

> M. Valdenegro-Toro, D. C. Padmanabhan, D. Singh, B. Wehbe and Y. Petillot, "The Marine Debris Forward-Looking Sonar Datasets," OCEANS 2025 Brest, Brest, France, 2025, pp. 1-10, doi: 10.1109/OCEANS58557.2025.11104623.

arXiv: https://arxiv.org/abs/2503.22880
