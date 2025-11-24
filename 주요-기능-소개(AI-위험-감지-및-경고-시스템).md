# 📌 AI 위험 감지 및 경고 시스템

본 프로젝트는 스마트 안전 보행기에 탑재된 YOLOv8 기반 실시간 객체 인식 시스템을 통해 <br>
고령자 보행 중 발생 가능한 위험 요소(사람, 자전거, 자동차, 포트홀, 차선 등)를 감지하고 <br>
STOP / SLOW / CAUTION / NORMAL 의 4단계 위험도를 산출하여 사용자에게 즉시 경고한다. <br>


---


## 📄 YOLO 기반 객체 감지
본 시스템은 전면(장애물) + 하단(포트홀·차선) 두 개의 카메라 입력을 받아 실시간 분석한다.

- YOLOv8s 모델 사용
- 60,000장 이상의 학습 데이터 기반 커스텀 모델
- Segmentation + Detection 모델 모두 사용
- 차선: 세그멘테이션 모델
- 장애물/포트홀: Detection 모델
- Confidence 기준치(0.85) 이상만 “위험”으로 처리

- 실시간 스트리밍 처리(OpenCV)
- Queue 구조로 항상 최신 프레임 1개만 유지해 성능 최적화
- Raspberry Pi에서 YOLO 추론 후 서버로 결과 전송


---


## ⌨️ code
<details>
<summary>main.py</summary>

```
# 위험도 설정
RISK_LEVELS = {
    'car': 0.9, 'truck': 0.95, 'bus': 0.9, 'motorcycle': 0.7,
    'bicycle': 0.5, 'person': 0.3,
    'traffic light': 0.1, 'stop sign': 0.5,
    'pothole': 0.6, 'barrier': 0.4
}

def calculate_alert_level(labels, confidences, boxes):
    # 라벨, 신뢰도, 박스 크기를 종합해서 알림 레벨 계산
    if not labels:
        return "NORMAL", 0.0
    
    max_risk = 0.0
    alert_level = "NORMAL"
    
    for i, label in enumerate(labels):
        conf = confidences[i]
        box = boxes[i]
        
        # 객체별 기본 위험도
        base_risk = RISK_LEVELS.get(label, 0.5)
        
        # 박스 크기로 거리 추정 (큰 박스 = 가까운 거리 = 더 위험)
        box_area = (box['x2'] - box['x1']) * (box['y2'] - box['y1'])
        size_multiplier = 1.0
        if box_area > 100000:  # 매우 큰 객체
            size_multiplier = 1.5
        elif box_area > 50000:  # 큰 객체
            size_multiplier = 1.2
        
        # 최종 위험도 계산
        risk_score = base_risk * conf * size_multiplier
        max_risk = max(max_risk, risk_score)
    
    # 알림 레벨 결정
    if max_risk > 0.8:
        alert_level = "STOP"
    elif max_risk > 0.6:
        alert_level = "SLOW"
    elif max_risk > 0.4:
        alert_level = "CAUTION"
    
    return alert_level, max_risk

def draw_boxes(frame, boxes, labels):
    annotated = frame.copy()
    for i, box in enumerate(boxes):
        x1, y1, x2, y2 = box.xyxy[0].tolist()
        conf = float(box.conf[0])
        pt1 = (int(x1), int(y1))
        pt2 = (int(x2), int(y2))
        cv2.rectangle(annotated, pt1, pt2, (0, 255, 0), 2)
        label_text = labels[i] if i < len(labels) else "obj"
        text = f"{label_text} {conf:.2f}"
        cv2.putText(
            annotated, text, (pt1[0], max(0, pt1[1] - 8)),
            cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2, cv2.LINE_AA
        )
    return annotated
```
</details>

## 🔎 View
<details>
<summary>Image</summary>

<img width="892" height="499" alt="image" src="https://github.com/user-attachments/assets/9222773b-10ee-4e10-8951-fa10d5f82dc0" />

<img width="852" height="513" alt="image" src="https://github.com/user-attachments/assets/9e2f9cf1-f6a9-435e-8ad1-fba291ba384c" />

</details>


