# RTK-IMU Chest-Mount Pedestrian Navigation Dataset

A RoNIN-style pedestrian inertial navigation dataset using **RTK GNSS** as ground truth (instead of visual SLAM), collected entirely from a single chest-mounted IoT device.

## Overview

| Property | Value |
|---|---|
| Ground truth source | GNSS-RTK fused with PDR via an EKF + RTS smoother, chest-mounted |
| Input source | Chest device 9-axis IMU (accelerometer + gyroscope + magnetometer) |
| File format | HDF5 (`.hdf5`) per session + JSON metadata |
| Coordinate frame | Local ENU (East-North-Up), per-session origin |
| Sessions | 113 (80 train / 17 val / 16 test) |

## Hardware Setup

- **Chest IoT device** (ground truth and IMU input): RTK GNSS receiver (1 Hz), 9-axis IMU, on-board orientation filter, on-board gyroscope bias estimation, barometer. Mounted on the subject's torso via a harness.

Subjects performed natural pedestrian activities under open sky — walking, turning, stopping, wandering — for 5–30 minutes per session.

## Download

The dataset is available here:
**[Google Drive folder](https://drive.google.com/drive/folders/1Awp0DR8nec4EEV6K0EZ6NuNFcNc8CS4G?usp=drive_link)**

## Code

Processing, training, and baseline code for this dataset is available at [chestnet](https://github.com/mta3004/chestnet).

## Citation

If you use this dataset, please cite our paper (citation to be added upon publication).
