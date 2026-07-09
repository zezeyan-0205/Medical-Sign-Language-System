# 医疗手语识别与电子病历系统

本项目面向听障患者门诊沟通场景，以 RK3588 为核心平台，将 USB 摄像头、
MediaPipe 关键点提取、TCN 动态手语识别、RKNN NPU 推理、规则/RKLLM
句子整理以及 Qt/QML 医患双屏交互整合为一套端侧医疗辅助系统。

患者通过 MIPI 触控屏完成手语表达和识别控制，医生通过 HDMI 屏幕查看自然语言
主诉、发送文字回复，并填写、保存及导出电子病历。

## 核心链路

```text
RGB 视频采集
  -> Qt/C++ 实时预览与 JPEG 帧传输
  -> MediaPipe Pose + Hands 关键点提取
  -> 固定长度关键点时序窗口
  -> TCN RKNN NPU 分类
  -> 置信度、投票及词边界控制
  -> 规则/RKLLM 中文主诉整理
  -> 患者端反馈与医生端电子病历
```

## 开源内容

```text
qt_qml_app/          Qt/QML 患者端、医生端及 C++ 控制器
scripts/data/        关键点数据采集与查看
scripts/common/      特征处理、TCN结构及句子整理
scripts/train/       TCN模型训练
scripts/export/      ONNX导出与RKNN转换
scripts/infer/       ONNX/RKNN实时推理
scripts/eval/        模型评估与输出一致性检查
scripts/deploy/      RK3588板端检查与同步脚本
mediapipe_wrapper/   MediaPipe C++封装接口
pipeline/            V4L2、RGA、关键点与RKNN流水线设计
docs/                系统架构和医患界面设计文档
```

仓库不包含训练数据、患者信息、模型权重、MediaPipe模型文件、RKLLM权重、
构建产物及运行日志。相关文件应按实际环境放入 `dataset_keypoints/`、
`models/` 和 `artifacts/models/`。

## 构建界面

依赖 Qt 5、OpenCV、CMake 和支持 C++17 的编译器：

```bash
cmake -S . -B build
cmake --build build --target SignLanguageQml -j4
```

板端运行：

```bash
export DISPLAY=:0.0
./build/qt_qml_app/SignLanguageQml
```

一键启动脚本位于：

```bash
./scripts/run_qml_with_ai.sh
```

脚本中的摄像头节点、RKLLM服务路径及显示设备参数需要根据部署环境调整。

## 模型训练与部署

采集关键点数据：

```bash
python3 scripts/data/collect_keypoints_tasks.py --label 咳嗽 --camera 21
```

训练TCN：

```bash
python3 scripts/train/train_tcn.py \
  --dataset dataset_keypoints \
  --label-map label_map.json \
  --feature-mode full_face_relative
```

导出ONNX并转换RKNN：

```bash
python3 scripts/export/export_tcn_onnx.py
python3 scripts/export/convert_tcn_rknn.py
```

实际导出参数应与训练使用的 `feature_mode`、类别映射和模型结构保持一致。

## 技术文档

完整数据采集、训练、模型转换、板端推理和双屏交互说明见：

- `docs/system-technical-architecture.md`
- `docs/patient-ui-redesign.md`
- `docs/doctor-ui-redesign.md`

## 开源协议

主体任务代码采用 [MIT License](LICENSE) 开源。
