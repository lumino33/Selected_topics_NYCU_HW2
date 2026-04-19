# NYCU Selected Topics in Visual Recognition using Deep Learning 2026 HW2

- Student ID: 314540017
- Name: Dinh-Hung Le

## Introduction
This repository contains the full training and inference pipeline for HW2.

This repository is based on https://github.com/open-mmlab/mmdetection. If you have any issue with this repo, you can also find solutions in the original one.

## Enviroment setup

Follow https://mmdetection.readthedocs.io/en/latest/get_started.html to set up the environment

## Usage

1. Download the dataset, extract it, and place it in the `dataset` folder.
2. Run `train.sh` to train the Deformable DETR model
3. After training, replace the path to log file in `get_learning_curve.sh` and run it to check the best epoch
4. Replace best_epoch variable in `tools/test_digit.ipynb` with that best epoch and run
5. The final result is saved at `outputs/final/final.zip`.


## Performance Snapshot

![alt text](assets/image.png)