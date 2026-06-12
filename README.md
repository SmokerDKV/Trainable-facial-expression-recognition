# 😊 实时面部情绪检测系统

基于摄像头和面部识别的实时情绪检测系统，支持7种基本情绪的识别与可视化分析。

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.8+-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## ✨ 功能特点

### 核心功能
- 🎥 **实时摄像头检测** - 通过摄像头实时捕捉面部表情
- 😊 **7种情绪识别** - 支持生气(Angry)、厌恶(Disgust)、恐惧(Fear)、开心(Happy)、悲伤(Sad)、惊讶(Surprise)、中性(Neutral)
- 📊 **面部特征可视化** - 实时显示眼睛、眉毛、嘴巴、额头、鼻子、脸颊等区域的详细参数
- 📈 **情绪概率图表** - 可视化各情绪的概率分布和时间线
- 📸 **截图保存** - 随时保存检测画面

### 数据收集与训练
- 🖥️ **图形化数据收集工具** - 内置GUI界面，方便收集训练数据
- 📁 **批量导入图片** - 支持导入单张图片或整个文件夹
- 🗑️ **数据管理** - 支持删除指定情绪数据或全部数据
- 🧠 **CNN模型训练** - 基于TensorFlow的深度学习模型训练

### 检测算法
- 🔍 **增强启发式检测** - 提取额头、眼睛、眉毛、鼻子、嘴巴、脸颊等多区域特征
- 📐 **多维度特征分析** - 亮度、边缘强度、纹理复杂度、对称性、HOG方向梯度
- 🎯 **历史平滑机制** - 减少情绪跳变，输出稳定结果
- 🎛️ **可调参数** - 置信度阈值、稳定帧数、平滑系数可动态调整


## 🚀 快速开始

### 环境要求
- Python 3.8 - 3.11（推荐 3.10）
- 摄像头设备
- Windows / Linux / macOS

### 安装步骤

1. **克隆项目**
```bash
git clone https://github.com/yourusername/emotion-detector.git
cd emotion-detector




1. 收集数据
bash
python src/collect_data.py
打开GUI工具，选择情绪类型，启动摄像头，按"捕获"按钮收集数据。建议每种情绪收集50-100张。

也可以导入已有的图片：

点击"导入图片文件"选择单张或多张图片

点击"导入文件夹"批量导入整个文件夹

2. 训练模型
bash
python src/train_model.py
训练完成后模型自动保存到 models/emotion_model.h5。

3. 使用模型
bash
python src/main.py
程序会自动加载训练好的模型。如果未找到模型，会使用启发式检测模式。

⚙️ 配置说明
编辑 config/config.yaml 可调整参数：

yaml
camera:
  device_id: 0        # 摄像头ID
  width: 640          # 画面宽度
  height: 480         # 画面高度
  fps: 30             # 帧率

face_detection:
  scale_factor: 1.1   # 缩放因子
  min_neighbors: 5    # 最小邻居数
  min_size: [30, 30]  # 最小人脸尺寸

emotion_model:
  emotions: ["Angry", "Disgust", "Fear", "Happy", "Sad", "Surprise", "Neutral"]

display:
  show_fps: true      # 显示FPS
  show_confidence: true  # 显示置信度
🎛️ 检测参数调优
在 emotion_classifier.py 中可调整：

参数	默认值	说明
confidence_threshold	0.3	置信度阈值，低于此值判为Neutral
stability_frames	8	稳定帧数，连续出现才确认情绪
smoothing_alpha	0.7	平滑系数，越大越稳定
python
classifier.set_parameters(
    confidence_threshold=0.4,  # 提高减少误判
    stability_frames=10,       # 增加更稳定
    smoothing_alpha=0.8        # 增加更平滑
)
🔬 检测原理
启发式模式（无模型时）
提取面部多区域特征进行综合评分：

眼睛区域：亮度、标准差、左右差异

眉毛区域：亮度、纹理复杂度

嘴巴区域：亮度、张嘴程度、暗区比例

额头区域：亮度、标准差（皱眉指标）

鼻子区域：亮度、标准差（皱鼻指标）

脸颊区域：亮度、对称性

全局特征：边缘强度、纹理复杂度、HOG方向梯度

深度学习模式（有模型时）
使用CNN卷积神经网络，自动学习面部特征，准确率更高。

🐛 常见问题
Q: 摄像头无法打开？
A: 检查摄像头是否被其他程序占用，尝试修改 config.yaml 中的 device_id。

Q: 只检测到一种情绪？
A: 确保光照均匀，正对摄像头。调低 confidence_threshold 或减少 stability_frames。

Q: TensorFlow 安装失败？
A: 项目支持无TensorFlow运行（启发式模式）。如需训练模型，建议使用Python 3.10。

Q: 如何提高检测准确率？
A: 收集更多训练数据（每种情绪100+张），训练深度学习模型。

📝 更新日志
v1.0.0
✅ 实时7种情绪检测

✅ 面部区域特征可视化面板

✅ GUI数据收集工具

✅ CNN模型训练支持

✅ 启发式+深度学习双模式

✅ 情绪历史平滑机制

✅ 可调检测参数
