<div align="center">

# Road Segmentation Dataset

### 26,764 image and mask pairs for lane and drivable-area segmentation

**Phan Van Hoang Anh**<br><sub>Ho Chi Minh City University of Technology and Education (HCMUTE)</sub>

<p>
<img src="https://img.shields.io/badge/Images-26,764%20pairs-2C5364?style=flat-square" alt="Images: 26,764 pairs">
<img src="https://img.shields.io/badge/Task-segmentation-1F78B4?style=flat-square" alt="Task: segmentation">
<img src="https://img.shields.io/badge/Domain-simulation-4C9A2A?style=flat-square" alt="Domain: simulation">
</p>

</div>

---

<p align="center"><img src="Train/images/data1000.png" width="320" alt="Example training image"></p>

## TL;DR

Low-resolution road scenes with pixel-level labels, prepared for training small, fast segmentation networks. It accompanies [Self-Driving-Car-Simulation](https://github.com/hoanganhidi0822/Self-Driving-Car-Simulation).

## Contents

| Split | Images | Masks |
|---|---|---|
| Train | 21,648 | 21,648 |
| Validation | 5,116 | 5,116 |
| **Total** | **26,764** | **26,764** |

```
├── Train/
│   ├── images/   data1.png, data2.png, ...
│   └── labels/   same file names
└── Val/
    ├── images/   Town*, map*, car_map*, tuyet_* (snow), ...
    └── labels/   same file names
```

An image and its mask share the same file name. The sample inspected for this page is 160 × 80 pixels.

> [!NOTE]
> Masks store small class indices, so they look black in an image viewer. Read them unchanged and scale the values only for display.

## Usage

```bash
git clone --depth 1 https://github.com/hoanganhidi0822/Road-Segmentation-Dataset.git
```

```python
from pathlib import Path
import cv2
from torch.utils.data import Dataset

class RoadDataset(Dataset):
    def __init__(self, root, split="Train"):
        self.images = sorted((Path(root) / split / "images").iterdir())
        self.labels = Path(root) / split / "labels"

    def __len__(self):
        return len(self.images)

    def __getitem__(self, i):
        path = self.images[i]
        image = cv2.cvtColor(cv2.imread(str(path)), cv2.COLOR_BGR2RGB)
        mask = cv2.imread(str(self.labels / path.name), cv2.IMREAD_UNCHANGED)
        return image, mask
```

## Notes

- A few validation file names contain extra text around the extension. Match images and masks by full name, not by number.
- Training and validation files follow different naming schemes. Check scene overlap yourself before reporting benchmark scores.
- Class definitions and a license are not published yet. Please open an issue before redistributing the data.

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
