# VisDrone 航拍车辆检测：YOLO11n vs YOLO26n 双基线对照

在官方 VisDrone 数据集上，用完全相同的超参数对照训练 YOLO11n 与 YOLO26n 两个 nano 模型，只检测四类车辆（car / van / truck / bus）。全部指标来自训练日志 `results.csv`，可复现、可核查。

![指标曲线](docs/metrics-curves.png)

## 结果（验证集，best epoch）

| 模型 | Best epoch | 训练轮数 | Precision | Recall | mAP50 | mAP50-95 |
| --- | --- | --- | --- | --- | --- | --- |
| YOLO11n | 71 | 91（早停） | 0.641 | 0.445 | **0.486** | **0.327** |
| YOLO26n | 61 | 81（早停） | 0.629 | **0.454** | 0.484 | 0.320 |

**结论**：精度基本持平，YOLO11n 的 mAP 略高（+0.002 / +0.007）；YOLO26n 召回更高、收敛更快（best 提前 10 轮）。新模型没有打赢旧模型——这本身就是对照实验的结论。

![训练损失](docs/loss-curves.png)

## 实验设置

- **数据**：官方 VisDrone（Ultralytics 内置 yaml 自动下载与转换），train 6,471 张 / val 548 张
- **类别**：仅车辆四类 `classes=[3, 4, 5, 8]`（car / van / truck / bus），其余类别作背景，类别 ID 不重映射
- **超参数（两组完全一致）**：`epochs=100, patience=20, imgsz=640, batch=48, seed=0, workers=8`
- **框架**：Ultralytics 8.4.245，优化器与损失用各模型官方默认
- **环境**：Google Colab T4，数据放运行时硬盘，runs 存 Google Drive
- **早停**：连续 20 轮验证 mAP 未刷新 best 即停，报的数字为 best 权重而非最后一轮

## 复现

打开 `visdrone_colab_first.ipynb`，在 Colab 中依次运行环境、数据与训练单元格。官方转换脚本处理数据格式，不做自研预处理。

## 项目结构

```
├── visdrone_colab_first.ipynb      # Colab 训练笔记本（环境/数据/双基线/上传）
├── results/
│   ├── yolo11n-vehicles/           # A 组日志 results.csv + args.yaml
│   ├── yolo26n-vehicles/           # B 组日志 results.csv + args.yaml
│   └── smoke-yolo11n/              # 冒烟测试（3 轮，仅验证管线）
└── docs/                           # 指标与损失曲线图
```

## 下一步

误差分析（分类别 AP、漏检/误检构成、小目标占比）→ 单一改进实验（imgsz 1280 / P2 检测头 / SAHI 切片推理三选一）→ ONNX 导出测速。一次只改一个变量，保持对照干净。
