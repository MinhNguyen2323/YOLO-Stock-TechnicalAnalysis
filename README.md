# Volume-Integrated Stock Pattern Recognition with YOLO

**Computer Vision · Financial Time Series · Temporal Evaluation**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) 
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Research](https://img.shields.io/badge/Research-ICDAM%202026-238636)

Can object detection identify classical reversal patterns in noisy financial charts? This collaborative research project combines candlestick prices and trading volume in a single image and benchmarks three lightweight YOLO architectures on Vietnamese equities.

[Research paper](Paper-Techinical-Analysis.pdf) · [Experimental notebook](Model-Technical%20Analysis.ipynb) · [Dataset and model weights](https://drive.google.com/drive/folders/1U6CrAU_sJ035r6KuFdDKZ6EI1rWCUYX2?usp=sharing)

## Dataset

| Source | Scope |
|---|---|
| vnstock / VN30 and VN100 equities | 70 stocks; January 2009 to February 2026 |
| Historical OHLCV observations | 171,356 |
| Generated chart images | 15,177 (60-trading-day sliding windows) |
| Manual annotations | More than 600 chart patterns |

| ID | Class | Pattern |
|---|---|---|
| 0 | HSA | Head and Shoulders |
| 1 | RHSA | Inverse Head and Shoulders |
| 2 | DT | Double Top |
| 3 | DB | Double Bottom |

## Research pipeline

```mermaid
flowchart TD
    A[Historical OHLCV data] --> B[60-day candlestick and volume charts]
    B --> C[Manual annotation with LabelImg]
    C --> D[Chronological dataset split]
    D --> E[Training-only appearance augmentation]
    E --> F[YOLOv8n / YOLO11n / YOLO26n]
    D --> G[Held-out temporal test]
    F --> G
    G --> H[Per-class AP, precision, recall and inference latency]
```

The paper reports training the three architectures from scratch using a common experimental configuration. Natural class imbalance is retained; appearance-based augmentation is restricted to training images, without geometric transformations that could distort chart patterns.

| Split | Period | Images |
|---|---|---:|
| Train | 2009–2020 | 274 before augmentation; over 1,325 after |
| Validation | 2021–2022 | 138 |
| Test | 2023–2026 | 126 (127 annotated instances) |

## Published experimental results

**Held-out temporal test (2023–2026).** Values reproduced from Tables 2 and 4 of the paper.

| Model | HSA AP50 | RHSA AP50 | DT AP50 | DB AP50 | mAP50 | Inference (ms/image) | Parameters |
|---|---:|---:|---:|---:|---:|---:|---:|
| YOLOv8n | 71.3% | **60.1%** | 22.5% | 55.8% | 52.4% | 5.03 | 3.01M |
| YOLO11n | **75.9%** | 58.2% | **28.4%** | **62.5%** | **56.3%** | **4.65** | 2.58M |
| YOLO26n | 72.1% | 38.3% | 27.8% | 57.7% | 49.0% | 4.89 | **2.38M** |

YOLO11n provides the best observed accuracy–latency balance. Double Top is the hardest class; its best AP50 is only 28.4%. Fewer parameters do not necessarily translate into faster inference. Figure 2 of the [paper](Paper-Techinical-Analysis.pdf) shows representative detections.

## Repository and usage

- `Model-Technical Analysis.ipynb`: exploratory Colab training workflow, including seed-model training, pseudo-labeling and fine-tuning.
- `Paper-Techinical-Analysis.pdf`: research manuscript.
- [External artifacts](https://drive.google.com/drive/folders/1U6CrAU_sJ035r6KuFdDKZ6EI1rWCUYX2?usp=sharing): dataset, weights and inference examples as listed in the original repository.

Install Ultralytics in a suitable Python/GPU environment:

```bash
pip install ultralytics
```

After obtaining a compatible trained checkpoint and chart image, inference can be performed with:

```python
from ultralytics import YOLO

model = YOLO("path/to/best.pt")
results = model.predict("path/to/chart.png", conf=0.25, save=True)
```

The paths above are placeholders. To explore training, open the notebook in Google Colab and adjust its Drive paths. **Reproducibility note:** the checked-in notebook includes earlier experimental workflows (random splitting and pretrained seed weights); it is not a complete reproduction script for the final temporal benchmark. The paper is the reference for the final protocol and reported metrics.

## Limitations and future work

- Small manually annotated evaluation set and uneven class frequencies.
- No controlled price-only ablation reported; the incremental benefit of adding volume is not independently quantified.
- Latency is benchmark-specific, not a production throughput guarantee.
- Pattern detection is not a trading-return or future-price prediction test. Trading profitability was not established.
- Future work: larger temporal datasets, targeted augmentation and more robust detection of Double Top patterns.

## Publication

*A Comparative Study of Yolo Architectures for Volume-integrated Stock Pattern Recognition: Empirical Evidence from The Vietnamese Market*.

Quoc Hung Nguyen, Do Nhat Minh Nguyen, Gia Hoang Tang, Quang Khai Vo, Doan Gia Khang Truong, and Loi Thanh Dung Nguyen. University of Economics Ho Chi Minh City (UEH), ICDAM 2026. See the [manuscript](Paper-Techinical-Analysis.pdf) for the full methodology and results.
