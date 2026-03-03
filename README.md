# Object Detection for Autonomous Vehicles

AI-powered real-time obstacle recognition using YOLOv8 + NLP contextual analysis.

## Key Features
- YOLOv8n real-time detection: cars, pedestrians, cyclists, trucks, traffic lights
- NLP traffic sign interpretation via BART zero-shot classification
- Precision, Recall, F1, mAP@0.5 performance evaluation
- 30-frame multi-scenario pipeline simulation with danger scoring
- Hybrid AV decision engine (rule-based + ML)

## Getting Started

    git clone https://github.com/YOUR_USERNAME/object-detection-autonomous-vehicles.git
    cd object-detection-autonomous-vehicles
    pip install -r requirements.txt
    jupyter notebook object_detection_av.ipynb

## Notebook Sections

1. Setup and Installation
2. YOLOv8 Model Loading
3. Object Detection on Images
4. Bounding Box Visualization
5. NLP Traffic Sign Interpretation
6. Simulated Real-Time Detection Pipeline
7. Performance Metrics and Evaluation
8. Full AV Decision Engine

## Model Performance (YOLOv8n on COCO)

| Class     | Precision | Recall | F1    | mAP@0.5 |
|-----------|-----------|--------|-------|---------|
| car       | 0.943     | 0.930  | 0.936 | 0.89    |
| person    | 0.887     | 0.860  | 0.873 | 0.81    |
| stop sign | 0.879     | 0.853  | 0.866 | 0.87    |
| Overall   | 0.874     | 0.843  | 0.858 | 0.79    |

## Future Extensions
- Live video via cv2.VideoCapture
- Object tracking (DeepSORT / ByteTrack)
- Custom training on BDD100K / nuScenes
- FastAPI deployment for edge inference
- Depth estimation with MiDaS

Built with Ultralytics YOLOv8, HuggingFace Transformers, OpenCV, Python.
