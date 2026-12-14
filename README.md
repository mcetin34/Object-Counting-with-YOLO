# Object Counting with YOLO | Computer Vision

## Project Overview

This project demonstrates object detection, classification and counting in images using a pretrained YOLO11n model. It explores potential applications in logistics, traffic analysis, manufacturing and inventory tracking.

## Methodology

- Load pretrained YOLO11n weights.
- Read the sample image using OpenCV.
- Detect objects and visualize bounding boxes.
- Convert class IDs into object names.
- Count objects using Pandas and visualize counts with Seaborn.
- Examine individual confidence scores.

## Sample Results

| Object | Count |
|---|---:|
| Person | 4 |
| Bus | 1 |
| Total | 5 |

The recorded confidence scores range from 62.19% to 94.02%. The model supports 80 object classes. These results describe a single sample image; confidence scores are not accuracy measurements.

## Setup and Usage

```bash
pip install -r requirements.txt
```

1. Download [bus.jpg](https://ultralytics.com/images/bus.jpg) and place it next to the notebook (or upload it to the Colab working directory).
2. Open `Object_Counting_EN.ipynb` in Jupyter or Google Colab.
3. Run the notebook cells. The pretrained `yolo11n.pt` weights are downloaded automatically on first use when internet access is available.

The notebook contains an optional Colab installation cell. If dependencies are already installed, skip that cell. The original run used Ultralytics 8.4.237.

## Technologies

Python, Ultralytics YOLO, OpenCV, Pandas, NumPy, Matplotlib and Seaborn.

## Limitations

No model training or independent benchmark evaluation was performed. Detection performance depends on lighting, image quality, occlusion and the pretrained model's supported classes. This is still-image counting, not tracking unique objects across video frames.

## References

- [Ultralytics](https://github.com/ultralytics/ultralytics)
- [Sample image](https://ultralytics.com/images/bus.jpg)

The sample image and model weights are not redistributed in this repository. Refer to the upstream project for applicable license terms.

## Author

Murat Çetin
