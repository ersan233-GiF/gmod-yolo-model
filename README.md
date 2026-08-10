# YOLOv8n 模型备份

> 模型资产备份（私有仓库）

`yolov8n.pt` — Ultralytics YOLOv8 Nano 目标检测预训练模型（约 6.5 MB）。

## 用途
- GMod 场景/目标检测（配合机器人视觉、数据采集项目）
- 通用目标检测推理

## 来源
- 框架: [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- 模型: YOLOv8n (nano, COCO 80 类)
- 许可: 注意 Ultralytics 模型使用 **AGPL-3.0**，商用需注意许可合规

## 使用示例
```python
from ultralytics import YOLO
model = YOLO("yolov8n.pt")
results = model("image.jpg")
```
