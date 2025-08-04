# BEVFormer Tiny Configuration

This repository contains the BEVFormer-tiny configuration for 3D object detection.

## Model Details

- **Model**: BEVFormer-tiny
- **Backbone**: ResNet-50
- **BEV Resolution**: 50×50
- **Input Size**: 800×450
- **Memory Usage**: ~6.7GB GPU

## Usage

```bash
python tools/train.py projects/configs/bevformer/bevformer_tiny.py
```

## Configuration

The configuration file is located at: `projects/configs/bevformer/bevformer_tiny.py`

## Requirements

- PyTorch >= 1.9.0
- MMDetection3D
- nuScenes dataset
