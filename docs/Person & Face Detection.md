#feature
# Person Detection
## **Goal:**
Detect persons in video frames (≥60% confidence), then proceed to **face**, **age**, and **gender** detection.
## **Pipeline:**
1. **Person Detection**
    - Models: `YOLOv12n`, `YOLOv11n`, `YOLOv8n`, `RT-DETR`
    - Use `classes=[0]` to detect humans only.
    - Sample code:
			!pip install ultralytics
			from ultralytics import YOLO
			model = YOLO("yolo12n.pt")
			results = model.predict(source="/content/FH test.mp4", classes=[0], conf=0.60, save=True, show=True)
## Output:
[[YOLO]]
**Yolov12n:**
- YOLOv11n is a bit faster then YOLOv12 on our dataset
![[persondetection_yolov12.mov]]
## **Issues:**
### [[Arducam]]
- **Arducam head detection** (suggested by Cian): ❌ Not suitable – lacks full-body context. https://docs.arducam.com/AI-Camera-Solutions/AI-Model-Zoo/Object-Detection/AI-Model-Hub/
![[IMG_8478.jpeg]]
### [[Human]]
- **[[Human]] models (Vladmandic GitHub)**: ❌ Poor person detection and gaze reliability.
![[IMG_8480.jpeg]]
## **Next Steps**
1. **Test each model** (`YOLOv12n`, `YOLOv11n`, `YOLOv8n`, `RT-DETR`) on actual **CCTV footage**.
    - Measure:
        - Detection **accuracy (mAP@0.5)**
        - **False positives/negatives**
        - **Inference speed (FPS)**
        - **Latency per frame**
2. Compare model performance in **real-world conditions** (lighting, occlusion, angles).
# Face Detection
- **Method:** Apply a face detection algorithm (e.g., **RetinaFace**, MTCNN) within the ROI from the person box.
- **Output:** Face bounding box.

## MediaPipe
Try this one
- https://github.com/google-ai-edge/mediapipe MediaPipe
	- 30.7k stars
	- written in C++ but the library supports Python
## Non-Commercial (we can't use)
- [[RetinaFace]] - used in L2CS-Net