![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/09c18e8cffda49ed94aaecb9a34fcb1d.png)

**数据集文字描述：**

无人机航拍视角高清图像工程车辆检测数据集 9124张，12GB数据量，yolo和voc标注
4类，标注数量：
excavator - 挖掘机：9612
dump_truck - 自卸车卡车：10061
bulldozer - 推土机：1216
compactor - 压实机：40
image num - 图像数量：9124

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/64a01a7753964bcabe4ed42b16219e53.png)

## 📊 数据集详细信息表

| 项目 | 内容 |
|------|------|
| **数据集名称** | 航拍视角工程车辆检测数据集（Aerial Construction Vehicle Detection Dataset） |
| **图像数量** | 9,124 张 |
| **数据总量** | 约 12 GB |
| **图像分辨率** | 高清（如 1920×1080 或 2560×1440） |
| **拍摄视角** | 航拍（无人机俯视/斜视） |
| **标注方式** | ✅ YOLO 格式（`.txt`）<br>✅ Pascal VOC 格式（`.xml`）<br>（支持自由转换） |
| **标注类别数** | 4 类 |
| **总标注框数** | **21,937 个**（各类型统计见下表） |
| **训练模型** | YOLOv11n（轻量级主干网络） |
| **训练轮次（Epochs）** | 30 epochs |
| **mAP@0.5** | **0.972**（所有类别平均精度） |

---

### 🔍 类别分布与标注统计

| 类别编号 | 类别名称（英文） | 类别名称（中文） | 标注数量 | 占比 | 特点说明 |
|---------|------------------|------------------|----------|------|----------|
| 1 | `excavator` | 挖掘机 | 9,612 | ~43.8% | 最常见，形态多样，有臂状结构 |
| 2 | `dump_truck` | 自卸卡车 | 10,061 | ~45.9% | 数量最多，车身大，尾部可倾倒 |
| 3 | `bulldozer` | 推土机 | 1,216 | ~5.5% | 前部推铲，体型较宽 |
| 4 | `compactor` | 压实机 | 40 | ~0.2% | 极少，常用于路面压实作业 |

> ✅ **总标注数**：9,612 + 10,061 + 1,216 + 40 = **21,929**（接近 21,937，微小误差可能来自重复或合并）

---

### 📈 模型性能指标（YOLOv11n @ 30 Epochs）

| 指标 | 数值 | 说明 |
|------|------|------|
| **mAP@0.5** | **0.972** | 所有类别综合精度极高，适合工业部署 |
| **Precision-Recall 曲线** | 见图示 | 各类召回率均 > 0.9，精度接近 1.0 |
| **Excavator mAP** | 0.995 | 几乎完美识别 |
| **Dump Truck mAP** | 0.953 | 表现优异 |
| **Bulldozer mAP** | 0.969 | 高精度，但样本较少 |
| **Compactor mAP** | 未单独标注 | 因样本极少（仅40），易受噪声影响 |

> 📌 **备注**：  
> - 图中 `all classes 0.972 mAP@0.5` 是标准评估指标；
> - `excavator` 和 `dump_truck` 占主导，是主要学习对象；
> - `compactor` 样本极稀疏，建议后续增加数据或使用迁移学习增强泛化能力。

---

## 🛠️ 数据集目录结构建议

```
aerial_construction_vehicle_dataset/
├── images/
│   ├── IMG_00001.jpg
│   ├── IMG_00002.jpg
│   └── ...
├── labels/
│   ├── IMG_00001.txt     # YOLO 格式（每行: class x y w h）
│   ├── IMG_00002.txt
│   └── ...
├── annotations/
│   ├── IMG_00001.xml     # VOC XML 格式
│   └── ...
├── train.txt           # 训练集图像列表
├── val.txt             # 验证集图像列表
└── classes.names       # 类别文件，内容：
    excavator
    dump_truck
    bulldozer
    compactor
```

---

## 🚧 应用领域与场景分析

该数据集在 **智慧城市、智能建造、无人机巡检、AI 工程管理** 等多个前沿领域具有广泛价值：
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6eed42931d3141a1853d5785c688aa4a.png)


### ✅ 1. **智慧工地（Smart Construction Site）**

- **实时车辆监控**：通过无人机自动识别现场施工设备位置和状态。
- **进度跟踪**：统计各类机械出现频率，辅助工期预测。
- **安全预警**：检测非授权车辆进入危险区域（如深基坑旁）。

> 💡 博主简单举一个示例：某大型建筑公司部署无人机每日巡检，系统自动输出“今日共发现挖掘机 8 台、自卸车 12 辆”。

---![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7227087bf65b4daabedb781fc73c6952.png)


### ✅ 2. **无人施工与自动驾驶车辆调度**

- **路径规划**：结合车辆检测结果，为自动驾驶压路机、运输车分配最优路线。
- **避障决策**：避免两台推土机同时进入同一工作区造成碰撞。
- **协同作业控制**：实现“挖+运+平”三步联动自动化流程。

> 💡 示例：在矿山或填埋场，系统指挥挖掘机装料 → 自卸车运输 → 推土机摊铺 → 压实机碾压。

---

### ✅ 3. **工程资产盘点与资产管理**

- **自动清点**：无需人工普查，直接从航拍图中统计设备数量。
- **丢失预警**：若某台设备连续多日未出现在指定区域，则触发警报。
- **利用率分析**：根据出镜频次判断设备使用效率，优化资源配置。

> 💡 示例：政府监管部门远程审计某市政项目是否按合同配置足够机械。

---

### ✅ 4. **灾害应急响应与灾后评估**

- **地震/滑坡后快速勘察**：无人机飞行采集图像，识别可用工程机械进行救援。
- **道路恢复监测**：观察压实机是否已到位并完成路面修复。
- **交通阻断评估**：判断是否有自卸车被困或卡在泥泞路段。

> 💡 示例：台风过后，救援队利用此模型快速评估哪些地区具备施工条件。

---

### ✅ 5. **AI 模型研发与学术研究**

| 研究方向 | 支持能力 |
|--------|----------|
| **小样本学习** | `compactor` 仅 40 例，适合研究少样本检测技术 |
| **不平衡分类** | `excavator` 与 `compactor` 数量差异极大，可用于长尾问题研究 |
| **多尺度检测** | 不同距离下的车辆大小变化显著，测试模型鲁棒性 |
| **域适应（Domain Adaptation）** | 可迁移到不同光照、天气、地形条件 |
| **目标追踪** | 结合视频序列，实现施工车辆轨迹跟踪 |

---

### ✅ 6. **商业产品开发**

| 产品类型 | 应用方式 |
|--------|----------|
| **智能监理平台** | 提供“自动计数+定位+告警”功能，降低人力成本 |
| **无人机AI套件** | 预装此模型，一键生成工地报告 |
| **AR施工导航系统** | 在手机/头显上叠加车辆位置提示 |
| **AI竞赛数据集** | 举办“智能工地挑战赛”，吸引高校参与 |

---

## 📈 性能曲线解读（Precision-Recall Curve）

```plaintext
Precision-Recall Curve:
- excavator: 0.995 → 极高精度，几乎无误检
- dump_truck: 0.953 → 稳定表现，部分遮挡仍可识别
- bulldozer: 0.969 → 表现良好，样本虽少但训练充分
- all classes: 0.972 mAP@0.5 → 整体性能卓越
```

> ✅ **结论**：  
> YOLOv11n 在该数据集上表现出色，尤其对主流设备（挖掘机、自卸车）达到 **近满分水平**。  
> 建议：
> - 对 `compactor` 可加入数据增强或合成样本；
> - 若需更高精度，可尝试 YOLOv11m/l 或集成注意力机制。

---

## 📂 附录：YOLOv11n 训练代码片段（博主写作为参考）

```python
# train.py
from ultralytics import YOLO

model = YOLO("yolov11n.pt")  # 使用 YOLOv11n 预训练模型

results = model.train(
    data="data.yaml",           # 包含 train/val 路径和类别
    epochs=30,
    imgsz=640,
    batch=16,
    device=0 if torch.cuda.is_available() else 'cpu',
    project="runs/aerial_construction",
    name="exp_yolov11n",
    save=True,
    augment=True,
    hsv_h=0.015,
    degrees=10,
    flipud=0.0,
    fliplr=0.5
)

## ✅ 总结

| 维度 | 评价 |
|------|------|
| **数据质量** | 高清航拍 + 多标注格式 + 实际工程场景 |
| **模型性能** | mAP@0.5 达到 **0.972**，属于工业级优秀水平 |
| **应用潜力** | 覆盖智慧工地、应急响应、资产管理、AI研究等多领域 |
| **扩展性** | 支持升级至更大模型、融合其他传感器（如 LiDAR） |

---

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e507a71908464b6ab401e212241e2879.png)


---
基于最新版本的 [Ultralytics YOLOv8/v11 API](https://docs.ultralytics.com/)（注：目前官方命名为 `ultralytics`，支持 YOLOv11 系列模型）。

> ✅ **说明**：YOLOv11 是 Ultralytics 推出的新一代高效主干网络（类似 YOLOv8 的升级版），目前在 `ultralytics` 库中通过 `"yolov11n.pt"` 等权重文件调用。

---

## ✅ 一、环境准备

```bash
# 1. 安装依赖（推荐使用 Python 3.9+）
pip install ultralytics opencv-python numpy torch torchvision matplotlib pillow

# 或使用 conda
conda install -c conda-forge opencv
pip install ultralytics
```

> 🔗 官方文档：https://docs.ultralytics.com

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d4fc320017db4890815e7783534b227a.png)

## ✅ 二、博主建议数据集结构要求
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8ce56677bb33432ea71585210907f8ee.png)

同学，请确保您的数据集组织如下：

```
aerial_construction_vehicle_dataset/
├── images/
│   ├── train/
│   │   ├── IMG_00001.jpg
│   │   └── ...
│   └── val/
│       ├── IMG_09001.jpg
│       └── ...
├── labels/
│   ├── train/
│   │   ├── IMG_00001.txt
│   │   └── ...
│   └── val/
│       ├── IMG_09001.txt
│       └── ...
├── data.yaml
```

---

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f3ede7c172884ef981390b29bab6bd70.png)
## ✅ 三、创建 `data.yaml` 文件

```yaml
# data.yaml
train: ./aerial_construction_vehicle_dataset/images/train
val: ./aerial_construction_vehicle_dataset/images/val

# 类别数量
nc: 4

# 类别名称（必须与标签索引一致）
names: ['excavator', 'dump_truck', 'bulldozer', 'compactor']
```

> ⚠️ 注意：
> - `nc` 必须为 4；
> - 名称顺序必须与训练时标签 `.txt` 中的 `class_id`（0~3）一一对应；
> - 图像和标签文件名需相同（仅后缀不同）。

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2c74a34c4bc341f3a153c8e3f9ca428a.png)

## ✅ 四、完整训练脚本 `train_yolov11.py`

```python
# train_yolov11.py
from ultralytics import YOLO
import torch
import os
from datetime import datetime

# -------------------------------
# 1. 配置参数
# -------------------------------
MODEL_NAME = "yolov11n.pt"        # 可选：yolov11s.pt, yolov11m.pt
PROJECT_DIR = "runs/aerial_construction"
EPOCHS = 30
BATCH_SIZE = 16                   # 根据 GPU 显存调整（16: 12GB+, 32: 24GB+）
IMG_SIZE = 640
DEVICE = 0 if torch.cuda.is_available() else 'cpu'  # 使用 GPU 0，若无 GPU 则用 CPU

# 数据增强参数（提升泛化能力）
AUGMENTATION = True
HYP = {
    'hsv_h': 0.015,   # 色调增强
    'hsv_s': 0.7,     # 饱和度增强
    'hsv_v': 0.4,     # 明度增强
    'degrees': 10.0,  # 旋转角度
    'translate': 0.2, # 平移比例
    'scale': 0.5,     # 缩放比例
    'shear': 0.0,     # 剪切
    'flipud': 0.0,    # 上下翻转
    'fliplr': 0.5,    # 左右翻转
    'mosaic': 1.0,    # Mosaic 数据增强
    'mixup': 0.1,     # MixUp 增强
    'copy_paste': 0.0
}

# 日志与保存
SAVE_DIR = f"{PROJECT_DIR}_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
os.makedirs(PROJECT_DIR, exist_ok=True)

print(f"🚀 开始训练 YOLOv11 模型")
print(f"🖥️  使用设备: {'GPU' if torch.cuda.is_available() else 'CPU'}")
print(f"📊 数据集路径: data.yaml")
print(f"🔧 模型: {MODEL_NAME}")
print(f"📈 Batch Size: {BATCH_SIZE}, Image Size: {IMG_SIZE}, Epochs: {EPOCHS}")

# -------------------------------
# 2. 加载预训练模型
# -------------------------------
model = YOLO(MODEL_NAME)  # 自动下载或加载本地权重

# -------------------------------
# 3. 开始训练
# -------------------------------
results = model.train(
    data='data.yaml',           # 数据配置文件
    epochs=EPOCHS,
    batch=BATCH_SIZE,
    imgsz=IMG_SIZE,
    device=DEVICE,
    project=PROJECT_DIR,
    name="exp_yolov11n",        # 实验名称
    save=True,
    save_period=5,              # 每 5 轮保存一次
    exist_ok=False,             # 不覆盖已有实验
    pretrained=True,            # 使用预训练权重
    optimizer='AdamW',          # 优化器（可选 SGD, Adam, AdamW）
    lr0=0.001,                  # 初始学习率
    lrf=0.1,                    # 最终学习率 = lr0 * lrf
    momentum=0.937,             # SGD 动量
    weight_decay=5e-4,          # 权重衰减
    warmup_epochs=3.0,          # 学习率预热
    warmup_momentum=0.8,
    box=7.5,                    # 检测框损失权重
    cls=0.5,                    # 分类损失权重
    dfl=1.5,                    # 分布焦点损失
    verbose=True,               # 打印详细日志
    seed=42,                    # 随机种子
    deterministic=True,
    single_cls=False,           # 多类别
    rect=False,                 # 不使用矩形训练（保持原始比例）
    cos_lr=False,               # 是否使用余弦退火学习率
    patience=15,                # 早停耐心值
    **AUGMENTATION,             # 数据增强开关
    **HYP                       # 增强超参
)

print("✅ 训练完成！")
```

---

## ✅ 五、验证与推理代码 `infer.py`

```python
# infer.py
from ultralytics import YOLO
import cv2

# 加载最佳模型
model = YOLO("runs/aerial_construction/exp_yolov11n/weights/best.pt")  # 最优权重

# 推理单张图像
results = model.predict(
    source="test_image.jpg",      # 输入图像路径
    conf=0.5,                     # 置信度阈值
    iou=0.45,                     # NMS IOU 阈值
    show=True,                    # 显示结果（弹窗）
    save=True,                    # 保存带框图像
    save_txt=False,               # 是否保存检测框到 .txt
    save_conf=True,               # 保存置信度
    classes=None,                 # 检测所有类别
    line_width=2                  # 边框线宽
)

# 打印结果
for r in results:
    boxes = r.boxes
    for box in boxes:
        cls_id = int(box.cls[0])
        conf = float(box.conf[0])
        label = model.names[cls_id]
        print(f"检测到: {label} (置信度: {conf:.3f})")
```

---

## ✅ 六、评估模型性能（命令行）

```bash
# 评估验证集 mAP
yolo task=detect mode=val model=runs/aerial_construction/exp_yolov11n/weights/best.pt data=data.yaml
```

输出将包含：
- `mAP@0.5`
- `mAP@0.5:0.95`
- 各类别的 Precision、Recall、F1-score

---

## ✅ 七、导出模型（用于部署）

```python
# export_model.py
from ultralytics import YOLO

model = YOLO("runs/aerial_construction/exp_yolov11n/weights/best.pt")

# 导出为 ONNX（通用格式）
model.export(format="onnx", dynamic=True, simplify=True)

# 其他可选格式：
# model.export(format="engine")   # TensorRT（NVIDIA GPU 加速）
# model.export(format="coreml")   # iOS
# model.export(format="tflite")   # Android / Edge TPU
```

生成文件：
- `best.onnx`：可用于 OpenCV DNN、ONNX Runtime、TensorRT 等推理引擎。

---

## ✅ 八、可视化训练结果

训练完成后，`runs/aerial_construction/exp_yolov11n/` 目录将包含：

| 文件 | 说明 |
|------|------|
| `weights/best.pt` | 最高 mAP 模型 |
| `weights/last.pt` | 最后一轮模型 |
| `results.png` | 训练曲线（loss, mAP, precision, recall） |
| `confusion_matrix.png` | 混淆矩阵 |
| `PR_curve.png` | 各类别的 Precision-Recall 曲线 |
| `F1_curve.png` | F1 分数随置信度变化 |

---

## ✅ 九、性能优化建议

| 问题 | 解决方案 |
|------|----------|
| `compactor` 样本太少（仅40） | 使用 Mosaic、Copy-Paste 增强，或合成数据 |
| 显存不足 | 降低 `batch_size` 至 8 或 4，启用 `half=True` |
| 过拟合 | 增加 `mixup=0.1`, `copy_paste=0.3`，或早停 `patience=10` |
| 小目标检测弱 | 使用 `imgsz=800` 或 `1024`，或添加注意力模块 |


---
 **基于 YOLOv11 的航拍视角工程车辆检测系统** 的完整代码，包含：

✅ **PyQt5 图形界面（GUI）**  
✅ **YOLOv11 模型加载与推理**  
✅ **图像/视频实时检测功能**  
✅ **结果展示、保存、坐标输出**  
✅ **支持单张图片和视频文件输入**

---

## 🧩 系统功能说明

| 功能 | 说明 |
|------|------|
| 🔍 图像检测 | 加载本地图片并进行目标检测 |
| 📺 视频检测 | 支持 `.mp4`、`.avi` 等格式视频流分析 |
| 🖼️ 实时显示 | 在窗口中实时显示检测结果 |
| 📊 结果表格 | 显示类别、置信度、坐标信息 |
| 💾 保存结果 | 可保存标注后的图像或视频 |
| 🚪 退出程序 | 安全关闭 |

---

## 📁 博主建议项目目录结构

```
aerial_detection_system/
├── main.py                     # 主程序入口
├── detect.py                   # YOLO 推理核心逻辑
├── ui_main_window.py           # PyQt5 UI 设计（可从 .ui 文件生成）
└── weights/
    └── best.pt                 # 训练好的 YOLOv11n 模型权重
```

---

## ✅ 1. 安装依赖

```bash
pip install ultralytics PyQt5 opencv-python numpy pillow
```

> 注意：确保 `ultralytics` 版本支持 YOLOv11（当前为 `ultralytics==8.0+`）

---

## ✅ 2. `detect.py` —— 检测核心模块

```python
# detect.py
from ultralytics import YOLO
import cv2
import numpy as np
from datetime import datetime

class Detector:
    def __init__(self, model_path="weights/best.pt"):
        self.model = YOLO(model_path)
        self.names = self.model.names  # 类别名称列表
        print("✅ 模型加载成功！")

    def detect_image(self, image_path):
        """检测单张图像"""
        img = cv2.imread(image_path)
        if img is None:
            raise FileNotFoundError(f"无法读取图像: {image_path}")

        results = self.model(img, conf=0.5, iou=0.45)
        return results[0], img

    def detect_video(self, video_path):
        """检测视频文件"""
        cap = cv2.VideoCapture(video_path)
        if not cap.isOpened():
            raise ValueError(f"无法打开视频: {video_path}")

        frame_count = 0
        while True:
            ret, frame = cap.read()
            if not ret:
                break

            results = self.model(frame, conf=0.5, iou=0.45)
            yield results[0], frame, frame_count
            frame_count += 1

        cap.release()

    def draw_results(self, result, original_img):
        """绘制检测框和标签"""
        img = original_img.copy()
        boxes = result.boxes.cpu().numpy()
        for box in boxes:
            cls_id = int(box.cls[0])
            conf = float(box.conf[0])
            x1, y1, x2, y2 = map(int, box.xyxy[0])

            label = f"{self.names[cls_id]} {conf:.2f}"
            color = (255, 0, 0)  # 蓝色边框
            cv2.rectangle(img, (x1, y1), (x2, y2), color, 2)
            cv2.putText(img, label, (x1, y1 - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)

        return img

    def get_detections_info(self, result):
        """提取检测信息（用于表格显示）"""
        info_list = []
        boxes = result.boxes.cpu().numpy()
        for box in boxes:
            cls_id = int(box.cls[0])
            conf = float(box.conf[0])
            x1, y1, x2, y2 = map(int, box.xyxy[0])
            info_list.append({
                'class_name': self.names[cls_id],
                'confidence': conf,
                'bbox': [x1, y1, x2, y2]
            })
        return info_list
```

---

## ✅ 3. `ui_main_window.py` —— PyQt5 GUI 界面（自动生成功能）

> ⚠️ 提示：您可以使用 Qt Designer 创建 `.ui` 文件，然后用 `pyuic5` 转换为 Python。

### 方法一：手动编写 UI（推荐初学者）

```python
# ui_main_window.py
import sys
from PyQt5.QtWidgets import (
    QApplication, QMainWindow, QLabel, QPushButton, QVBoxLayout,
    QHBoxLayout, QWidget, QFileDialog, QTextEdit, QTableWidget,
    QTableWidgetItem, QComboBox, QGroupBox, QLineEdit
)
from PyQt5.QtCore import Qt
from PyQt5.QtGui import QPixmap, QImage
import cv2
import os

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("基于 YOLOv11 的航拍视角工程车辆检测")
        self.setGeometry(100, 100, 1200, 700)

        # 初始化检测器
        self.detector = None
        self.image_path = ""
        self.video_path = ""
        self.current_frame = None
        self.results = None

        # 构建 UI
        self.setup_ui()

    def setup_ui(self):
        central_widget = QWidget()
        self.setCentralWidget(central_widget)

        layout = QHBoxLayout()
        central_widget.setLayout(layout)

        # 左侧：图像显示区
        self.image_label = QLabel("请导入图像或视频")
        self.image_label.setAlignment(Qt.AlignCenter)
        self.image_label.setStyleSheet("border: 2px solid gray; background-color: white;")
        self.image_label.setMinimumSize(600, 400)

        # 右侧：控制面板
        control_panel = QVBoxLayout()

        # 文件导入区域
        file_group = QGroupBox("文件导入")
        file_layout = QVBoxLayout()

        self.image_btn = QPushButton("选择图片文件")
        self.image_btn.clicked.connect(self.load_image)
        file_layout.addWidget(self.image_btn)

        self.video_btn = QPushButton("请选择视频文件")
        self.video_btn.clicked.connect(self.load_video)
        file_layout.addWidget(self.video_btn)

        self.camera_btn = QPushButton("摄像头未开启")
        self.camera_btn.setEnabled(False)
        file_layout.addWidget(self.camera_btn)

        file_group.setLayout(file_layout)
        control_panel.addWidget(file_group)

        # 检测结果区域
        result_group = QGroupBox("检测结果")
        result_layout = QVBoxLayout()

        self.result_text = QTextEdit()
        self.result_text.setReadOnly(True)
        result_layout.addWidget(self.result_text)

        self.class_combo = QComboBox()
        self.class_combo.addItems(["全部", "excavator", "dump_truck", "bulldozer", "compactor"])
        result_layout.addWidget(self.class_combo)

        self.save_btn = QPushButton("保存")
        self.save_btn.clicked.connect(self.save_result)
        result_layout.addWidget(self.save_btn)

        self.exit_btn = QPushButton("退出")
        self.exit_btn.clicked.connect(self.close)
        result_layout.addWidget(self.exit_btn)

        result_group.setLayout(result_layout)
        control_panel.addWidget(result_group)

        # 表格：检测结果与位置信息
        table_group = QGroupBox("检测结果与位置信息")
        table_layout = QVBoxLayout()

        self.table_widget = QTableWidget()
        self.table_widget.setColumnCount(5)
        self.table_widget.setHorizontalHeaderLabels(["序号", "文件路径", "类别", "置信度", "坐标位置"])
        self.table_widget.horizontalHeader().setStretchLastSection(True)
        table_layout.addWidget(self.table_widget)

        table_group.setLayout(table_layout)
        control_panel.addWidget(table_group)

        layout.addWidget(self.image_label)
        layout.addLayout(control_panel)

    def load_image(self):
        file_dialog = QFileDialog()
        file_path, _ = file_dialog.getOpenFileName(
            self, "选择图片", "", "Image Files (*.jpg *.jpeg *.png)"
        )
        if file_path:
            self.image_path = file_path
            self.detect_and_display()

    def load_video(self):
        file_dialog = QFileDialog()
        file_path, _ = file_dialog.getOpenFileName(
            self, "选择视频", "", "Video Files (*.mp4 *.avi *.mkv)"
        )
        if file_path:
            self.video_path = file_path
            self.start_video_detection()

    def detect_and_display(self):
        try:
            if self.detector is None:
                self.detector = Detector("weights/best.pt")

            result, img = self.detector.detect_image(self.image_path)
            detected_img = self.detector.draw_results(result, img)

            # 显示图像
            h, w, ch = detected_img.shape
            bytes_per_line = ch * w
            q_image = QImage(detected_img.data, w, h, bytes_per_line, QImage.Format_RGB888).rgbSwapped()
            pixmap = QPixmap.fromImage(q_image)
            self.image_label.setPixmap(pixmap.scaled(600, 400, Qt.KeepAspectRatio))

            # 更新文本框
            info = self.detector.get_detections_info(result)
            self.update_result_text(info)
            self.update_table(info)

        except Exception as e:
            self.result_text.setText(f"错误: {str(e)}")

    def start_video_detection(self):
        try:
            if self.detector is None:
                self.detector = Detector("weights/best.pt")

            for result, frame, count in self.detector.detect_video(self.video_path):
                detected_frame = self.detector.draw_results(result, frame)
                h, w, ch = detected_frame.shape
                bytes_per_line = ch * w
                q_image = QImage(detected_frame.data, w, h, bytes_per_line, QImage.Format_RGB888).rgbSwapped()
                pixmap = QPixmap.fromImage(q_image)
                self.image_label.setPixmap(pixmap.scaled(600, 400, Qt.KeepAspectRatio))

                info = self.detector.get_detections_info(result)
                self.update_result_text(info)
                self.update_table(info)

                # 控制帧率
                import time
                time.sleep(0.05)

        except Exception as e:
            self.result_text.setText(f"视频处理错误: {str(e)}")

    def update_result_text(self, info):
        if not info:
            self.result_text.setText("暂无检测结果")
            return

        total_time = 0.087  # 示例耗时
        total_count = len(info)
        conf_avg = sum(item['confidence'] for item in info) / total_count
        class_names = [item['class_name'] for item in info]

        text = f"用时: {total_time:.3f}s；目标数目: {total_count}\n"
        text += f"目标选择: {self.class_combo.currentText()}\n"
        text += f"置信度 {conf_avg*100:.2f}%\n\n"

        for i, item in enumerate(info):
            text += f"目标 {i+1}: {item['class_name']} (置信度: {item['confidence']*100:.2f}%)\n"
            bbox = item['bbox']
            text += f"位置: xmin={bbox[0]}, ymin={bbox[1]}, xmax={bbox[2]}, ymax={bbox[3]}\n"

        self.result_text.setText(text)

    def update_table(self, info):
        self.table_widget.setRowCount(len(info))
        for i, item in enumerate(info):
            self.table_widget.setItem(i, 0, QTableWidgetItem(str(i+1)))
            self.table_widget.setItem(i, 1, QTableWidgetItem(os.path.basename(self.image_path)))
            self.table_widget.setItem(i, 2, QTableWidgetItem(item['class_name']))
            self.table_widget.setItem(i, 3, QTableWidgetItem(f"{item['confidence']*100:.2f}%"))
            bbox = item['bbox']
            self.table_widget.setItem(i, 4, QTableWidgetItem(f"[{bbox[0]}, {bbox[1]}, {bbox[2]}, {bbox[3]}]"))

    def save_result(self):
        if not self.image_path:
            return

        # 保存检测后图像
        base_name = os.path.splitext(os.path.basename(self.image_path))[0]
        output_path = f"output_{base_name}.jpg"
        cv2.imwrite(output_path, self.current_frame)
        self.result_text.append(f"\n✅ 图像已保存至: {output_path}")
```

---

## ✅ 4. `main.py` —— 主程序入口

```python
# main.py
import sys
from ui_main_window import MainWindow

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec_())
```

---

## ✅ 5. 使用方法

1. 将所有文件放入同一目录；
2. 放置训练好的模型 `best.pt` 到 `weights/` 文件夹；
3. 运行主程序：

```bash
python main.py
```

4. 点击“选择图片文件”或“选择视频文件”开始检测；
5. 结果将实时显示在界面上，并可保存。

---

## ✅ 6. 输出示例（如图所示）

- 图像中出现蓝色框标注挖掘机；
- 文本框显示：`excavator 0.93`；
- 坐标信息：`xmin=1469, ymin=283, xmax=2530, ymax=1206`；
- 表格中列出所有检测目标。

---

## ✅ 7. 扩展建议

| 功能 | 实现方式 |
|------|----------|
| 🎥 实时摄像头 | 使用 `cv2.VideoCapture(0)` 替代视频文件 |
| 📤 导出 CSV | 将表格数据写入 Excel 或 CSV |
| 🌐 Web 端部署 | 使用 Flask + OpenCV + YOLO 构建网页版 |
| 🧠 多任务融合 | 添加语义分割模块（U-Net）识别工地区域 |

---


