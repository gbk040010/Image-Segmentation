# 图像处理器项目

这是一个用于图像批量处理的Python项目，主要功能包括图像数据获取、图像重命名和图像阈值处理。

## 项目结构

```
├── Image_Data_Acquisition.py  # 图像数据获取模块
├── Rename_image.py            # 图像重命名模块
├── intput/                    # 输入图像目录
├── logs/                      # 日志目录
├── main.py                    # 主程序
├── output/                    # 输出图像目录
└── reqments.txt               # 项目依赖
```

## 功能说明

### 1. 图像数据获取 (Image_Data_Acquisition.py)
- 自动创建输入目录
- 从Picsum Photos API下载随机图片
- 可配置下载数量（默认目标500张）
- 下载的图片自动保存到`intput`目录

### 2. 图像重命名 (Rename_image.py)
- 支持多种图像格式（JPG, JPEG, PNG, GIF, BMP, TIFF, WebP）
- 将图像按顺序重命名为`image_1`, `image_2`, ...格式
- 提供两种重命名实现方式
- 支持大小写格式的扩展名

### 3. 图像处理主程序 (main.py)
- 批量图像阈值处理（二值化）
- 完善的日志记录系统
- 图像加载验证功能
- 处理统计信息输出
- 可选的图像对比显示功能
- 支持灰度和彩色图像处理
- 自动创建必要的目录

## 安装依赖

```bash
pip install -r reqments.txt
```

## 使用方法

### 1. 准备图像数据

**方法A: 使用图像获取脚本**
```bash
python Image_Data_Acquisition.py
```

**方法B: 手动放入图像**
- 将图像文件放入`intput`目录
- 如需要重命名，运行：
  ```bash
  python Rename_image.py
  ```

### 2. 运行图像处理

```bash
python main.py
```

## 配置参数

在`main.py`中可以调整以下参数：

- `INPUT_DIR`: 输入目录，默认为"intput"
- `OUTPUT_DIR`: 输出目录，默认为"output"
- `THRESHOLD_VALUE`: 阈值，默认为128
- `MAX_THRESHOLD_VALUE`: 最大阈值，默认为255
- `GRAYSCALE`: 是否以灰度模式加载，默认为True
- `DISPLAY_IMAGES`: 是否显示处理前后对比，默认为False
- `SAVE_COMPARISON`: 是否保存对比图像，默认为False
- `CREATE_SAMPLES`: 是否创建示例图像，默认为False

## 输出结果

- 处理后的图像保存在`output`目录下，文件名格式为`原文件名_out.扩展名`
- 日志记录保存在`logs/Main_Run.log`
- 处理统计信息会在控制台输出

## 示例

以下是一个完整的工作流程示例：

1. 下载示例图像
```bash
python Image_Data_Acquisition.py
```

2. 重命名图像（可选）
```bash
python Rename_image.py
```

3. 运行图像处理
```bash
python main.py
```

4. 查看`output`目录中的处理后图像和`logs`目录中的处理日志

## 注意事项

- 请确保安装了所有必要的依赖包
- 输入目录中的图像文件名应避免特殊字符
- 如遇图像处理失败，可在日志文件中查看详细错误信息
- 处理大量图像时可能需要较长时间，请耐心等待

## 开发环境

- Python 3.x
- 依赖库：OpenCV, Matplotlib, Pillow, NumPy

## 许可证

本项目采用MIT许可证。
