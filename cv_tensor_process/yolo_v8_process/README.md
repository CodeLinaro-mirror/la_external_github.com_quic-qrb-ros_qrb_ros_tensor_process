<div align="center">
  <h1>QRB ROS YOLOv8 PROCESSOR</h1>
  <p align="center">
  </p>
  <p>ROS2 package for YOLOv8 detection and segmentation post-processing and visualization</p>

<a href="https://ubuntu.com/download/qualcomm-iot" target="_blank"><img src="https://img.shields.io/badge/Qualcomm%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Qualcomm Ubuntu"></a>
  <a href="https://docs.ros.org/en/jazzy/" target="_blank"><img src="https://img.shields.io/badge/ROS%20Jazzy-1c428a?style=for-the-badge&logo=ros&logoColor=white" alt="Jazzy"></a>

</div>

---

## 👋 Overview

**QRB ROS YOLOv8 PROCESSOR** provides the ROS nodes and corresponding underlying libraries required for implementing a YOLO-based object detection / segmentation pipeline. This project implements the following functional blocks:

- **Yolo Detection PostProcess Node** : Provides YOLOv8 object detection post-processing functionality for tensor output from nn-inference nodes
- **Yolo Detection Overlay Node** : Provides visualization functionality for object detection results.
- **Yolo Segmentation PostProcess Node** : Provides YOLOv8 segmentation post-processing functionality for tensor output from nn-inference nodes
- **Yolo Segmentation Overlay Node** : Provides visualization functionality for image segmentation results.
- **Yolo Processor Library** : Library for YOLOv8 post-processing, required by upper-level ROS2 nodes.

## 🔎 Table of Contents

* [APIs](#-apis)
* [Supported Targets](#-supported-targets)
* [Usage](#-usage)
* [Build ROS2 Package From Source](#-build-ros2-package-from-source)
* [Contributing](#-contributing)
* [License](#-license)

## ⚓ APIs

### 🔹 YoloDetection PostProcessNode APIs

**ROS Parameters**

```
Name          Type      Default Value    Description
--------------------------------------------------------------------------
label_file    string    ""               The yaml file that stores the mapping between class-id and class-string
score_thres   double    0.3              Confidence threshold in ranges (0.0, 1.0); Detected instance with score above will be kept.
iou_thres     double    0.5              NMS (Non-Maximum Suppression) parameter IoU for filtering redundant bounding boxes.
```

**ROS Interfaces**

```
Interface    Name                          Type                                        Description
-----------------------------------------------------------------------------------------------------------------
Subscriber   /yolo_detect_tensor_output    qrb_ros_tensor_list_msgs/msg/TensorList     Msg for tensor
Publisher    /yolo_detect_result           vision_msgs/msg/Detection2DArray            Post-processed detection result.
```

### 🔹 YoloDetection OverlayNode APIs

**ROS Parameters**

```
Name          Type      Default Value    Description
--------------------------------------------------------------------------
target_res    string    (required)       Model input tensor resolution, e.g. "640x640"
```

**ROS Interfaces**

```
Interface    Name                    Type                                  Description
---------------------------------------------------------------------------------------------------
Subscriber   /resized_image          sensor_msgs/msg/Image                 Image to overlay detection results on.
Subscriber   /yolo_detect_result     vision_msgs/msg/Detection2DArray      Contains the post-processed target information.
Publisher    /yolo_detect_overlay    sensor_msgs/msg/Image                 The final image with detection info.
```

### 🔹 YoloSegmentation PostProcessNode APIs

**ROS Parameters**

```
Name          Type      Default Value    Description
--------------------------------------------------------------------------
label_file    string    ""               The yaml file that stores the mapping between class-id and class-string
score_thres   double    0.3              Confidence threshold in ranges (0.0, 1.0); Detected instance with score above will be kept.
iou_thres     double    0.5              NMS (Non-Maximum Suppression) parameter IoU for filtering redundant bounding boxes.
```

**ROS Interfaces**

```
Interface    Name                       Type                                              Description
----------------------------------------------------------------------------------------------------------------------
Subscriber   /yolo_seg_tensor_output    qrb_ros_tensor_list_msgs/msg/TensorList           Input tensor message.
Publisher    /yolo_seg_result           qrb_ros_vision_msgs/msg/Detection2DWithMaskArray  Contains the post-processed target information.
```

### 🔹 YoloSegmentation OverlayNode APIs

**ROS Parameters**

```
Name          Type      Default Value    Description
--------------------------------------------------------------------------
target_res    string    (required)       Model input tensor resolution, e.g. "640x640"
mask_res      string    "160x160"        Model mask output resolution, e.g. "160x160"
```

**ROS Interfaces**

```
Interface    Name                      Type                                              Description
---------------------------------------------------------------------------------------------------------------------
Subscriber   /yolo_segment_result      qrb_ros_vision_msgs/msg/Detection2DWithMaskArray  Post-processed segmentation result
Subscriber   /resized_image            sensor_msgs/msg/Image                             Image to overlay segmentation results on.
Publisher    /yolo_segment_overlay     sensor_msgs/msg/Image                             Image with object info & segmentation mask.
```

## 🎯 Supported Targets

- Qualcomm Dragonwing™ IQ-10

---

## 🚀 Usage

### 1. Generate YOLOv8 model using QAIHUB

### 🔹Install and setup QAIHUB

> Need sign in to [QAIHUB](https://app.aihub.qualcomm.com/docs/hub/getting_started.html).

```bash
## It is recommended to use python venv to avoid impacting the host environment
sudo apt install python3-venv
python3 -m venv venv_qaihub
source venv_qaihub/bin/activate
 
## install qai-hub related python packages
pip3 install qai-hub

## configure qai-hub token, replace xxx with your own token got from qaihub page.
qai-hub configure --api_token xxx

pip3 install "qai-hub-models[yolov8_det]"
pip3 install "qai-hub-models[yolov8_seg]"
```

### 🔹Export model

Supported target runtimes for different devices in the current ROS package are as follows.

```bash
# Export YOLOv8 detection model
## Example: 
##   python -m qai_hub_models.models.yolov8_det.export --target-runtime "qnn_context_binary" --chipset "qualcomm-dragonwing-iq-9075" --skip-profiling --skip-inferencing
python -m qai_hub_models.models.yolov8_det.export --target-runtime "<supported-runtime>" --chipset "<chipset>" --skip-profiling --skip-inferencing

# Export YOLOv8 segmentation model
python -m qai_hub_models.models.yolov8_seg.export --target-runtime "<supported-runtime>" --chipset "<chipset>"  --skip-profiling --skip-inferencing
```

### 2. Run YOLOv8 pipeline

> This project only includes the ROS package related to post-processing in the YOLO pipeline. For a complete YOLO pipeline including image input, preprocessing and post-processing, please refer to:
>
> * sample_object_detection
> * sample_object_segmentation


---

## 👨‍💻 Build ROS2 Package From Source

Source is located at `sources/quic-qrb-ros/qrb_ros_tensor_process/` in the workspace.

```bash
cd build-utils/ubuntu/
python3 build.py --gen-debians --package ros-jazzy-qrb-ros-vision-msgs
python3 build.py --gen-debians --package ros-jazzy-qrb-ros-cv-tensor-common-process
python3 build.py --gen-debians --package ros-jazzy-qrb-yolo-process
python3 build.py --gen-debians --package ros-jazzy-qrb-ros-yolo-process
```

Built .deb files are output to:

```
<workspace>/debian_packages/oss/ros-jazzy-qrb-ros-vision-msgs/
<workspace>/debian_packages/oss/ros-jazzy-qrb-ros-cv-tensor-common-process/
<workspace>/debian_packages/oss/ros-jazzy-qrb-yolo-process/
<workspace>/debian_packages/oss/ros-jazzy-qrb-ros-yolo-process/
```

## 🤝 Contributing

We love community contributions! Get started by reading our [CONTRIBUTING.md](../../CONTRIBUTING.md).
Feel free to create an issue for bug reports, feature requests, or any discussion 💡.

## 📜 License

Project is licensed under the [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause.html) License. See [LICENSE](../../LICENSE) for the full license text.
