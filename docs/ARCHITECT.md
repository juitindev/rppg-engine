# rppg-engine — Architecture

## Project tree

```
rppg-engine/
│
├── README.md
├── pyproject.toml
├── requirements.txt
├── .gitignore
├── Makefile
├── LICENSE
│
├── configs/
│   ├── physnet_ubfc.yaml
│   └── baseline_pos.yaml
│
├── data/
│   ├── README.md
│   ├── raw/
│   │   ├── UBFC-rPPG/
│   │   │   ├── subject1/
│   │   │   │   ├── vid.avi
│   │   │   │   └── ground_truth.txt
│   │   │   └── subject2/
│   │   └── PURE/
│   ├── processed/
│   │   ├── UBFC-rPPG/
│   │   │   ├── subject1.npz
│   │   │   └── ...
│   │   └── splits/
│   │       ├── train.txt
│   │       ├── val.txt
│   │       └── test.txt
│   └── samples/
│
├── src/rppg/
│   ├── __init__.py
│   ├── datasets/
│   │   ├── base.py
│   │   └── ubfc.py
│   ├── preprocessing/
│   │   ├── face.py
│   │   └── signals.py
│   ├── baseline/
│   │   └── pos.py
│   ├── models/
│   │   ├── physnet.py
│   │   └── losses.py
│   ├── signal/
│   │   └── hr.py
│   ├── train.py
│   └── evaluate.py
│
├── scripts/
│   ├── download_data.py
│   ├── preprocess.py
│   ├── run_baseline.py
│   ├── train.py
│   ├── evaluate.py
│   └── webcam_demo.py
│
├── notebooks/
│   └── 01_explore_ubfc.ipynb
│
├── experiments/
│   ├── checkpoints/
│   ├── logs/
│   └── figures/
│
├── tests/
│   ├── test_signal.py
│   ├── test_pos.py
│   └── test_dataset.py
│
└── docs/
    ├── datasets.md
    ├── method.md
    └── results.md
```
