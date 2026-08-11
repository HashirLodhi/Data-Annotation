# Broad-Leaved Dock Detection Dataset

An object-detection dataset for identifying broad-leaved dock (*Rumex obtusifolius*), also known as `ridderzuring`, in grassland imagery. The dataset contains 1,906 annotated images exported in COCO JSON format and is already divided into training and test sets.

## Dataset summary

| Split | Images | Bounding boxes | Approx. size |
| --- | ---: | ---: | ---: |
| Train | 1,661 | 4,199 | 137 MB |
| Test | 245 | 662 | 20.7 MB |
| **Total** | **1,906** | **4,861** | **157.7 MB** |

- Image format: JPEG
- Image resolution: 640 × 640 pixels
- Annotation format: COCO JSON
- Task: object detection (bounding boxes)
- Annotated class: `0 ridderzuring` (category ID `1`)
- Parent/category placeholder: `grass-weeds` (category ID `0`; no object annotations use this ID)

## Repository structure

```text
Data-Annotation/
├── train/
│   ├── _annotations.coco.json
│   └── *.jpg
├── test/
│   ├── _annotations.coco.json
│   └── *.jpg
└── README.md
```

Each annotation file follows the standard COCO structure:

```json
{
  "images": [...],
  "annotations": [...],
  "categories": [...]
}
```

Bounding boxes use COCO's `[x, y, width, height]` representation in pixels.

## Getting started

Clone the repository:

```bash
git clone https://github.com/HashirLodhi/Data-Annotation.git
cd Data-Annotation
```

Load the annotations with Python:

```python
import json
from pathlib import Path

annotation_path = Path("train/_annotations.coco.json")

with annotation_path.open(encoding="utf-8") as file:
    coco = json.load(file)

print(f"Images: {len(coco['images'])}")
print(f"Annotations: {len(coco['annotations'])}")
print("Categories:", coco["categories"])
```

For libraries that support COCO datasets, point the image directory and annotation file to the same split. For example, the training paths are:

```text
Images:      train/
Annotations: train/_annotations.coco.json
```

## Notes

- The repository contains dataset assets and annotations only; it does not include training code or pretrained model weights.
- Filenames may include Roboflow-generated hashes because the dataset was exported from Roboflow.
- Review the class mapping before training: the actual object annotations use category ID `1`.
- A validation split is not included. Create one from the training set if your workflow requires separate train, validation, and test partitions.

## License

The COCO metadata identifies the dataset license as [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). When redistributing or using the dataset, retain appropriate attribution and verify that your intended use complies with the license terms.
