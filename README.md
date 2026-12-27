# LiftUp

AI 画质增强与补帧工具（Android 本地推理版）。

## 功能

- **画质增强（超分辨率）**：本地 ONNX 模型推理，支持 2× 超分
- **AI 补帧**：v24 丝光（高质量）/ Dash 疾影（快速）双模型
- **云端渲染**：可选云端 GPU 加速链路
- **批量处理**：图片/视频队列批量增强，支持并行处理
- **本地优先**：全部推理在设备端完成（NNAPI 优先，CPU 回退），无需上传原片

## 环境要求

- Android 8.0（API 26）及以上
- 建议 4GB+ 内存

## 下载

Latest release: [LiftUp-2.4.apk](../../releases/latest/download/LiftUp-2.4.apk)

## 构建

- 源码为纯 Java（minSdk 26 / target 34）
- 构建链：aapt2 → javac → d8 → apksigner
- 模型文件位于 `assets/`（fi_silk.onnx / fi_dash.onnx / sr_aurora_x2.onnx / sr_swift_x2.onnx）
