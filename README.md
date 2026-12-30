![It's a good day to code](https://capsule-render.vercel.app/api?type=blur&color=timeGradient&height=220&section=header&text=It's%20a%20good%20day%20to%20code&fontColor=8250df&fontSize=52)

## 👋 안녕하세요, gyuping입니다

영상 속 픽셀이 지도의 어디인지 찾는 일을 합니다. 컴퓨터 비전과 공간정보(GIS)를 함께 다룹니다.

## 🔭 프로젝트

### 헬기 영상으로 산불 화선 지도 만들기 `private repo`

헬기 영상에 찍힌 산불의 경계(화선)를 실시간으로 지도 위에 그립니다. 카메라 자세 센서 기록이 없어, 영상을 정사영상과 맞춰 보며 카메라의 위치와 자세를 거꾸로 계산합니다.

```mermaid
flowchart LR
  A[헬기 영상] --> B[정사영상과 매칭<br/>절대 위치·자세]
  A --> C[SLAM<br/>상대 궤적]
  A --> D[YOLO + SAM<br/>화선 검출]
  B --> E[지도 좌표로<br/>궤적 정합]
  C --> E
  E --> F[지도 위 화선]
  D --> F
```

- **위치·자세 추정:** DINOv2로 비슷한 장소를 찾고, MASt3R 대응점과 DEM 높이로 PnP를 풉니다.
- **실시간 궤적:** MASt3R-SLAM의 상대 궤적을 신뢰도 검사를 통과한 결과에 맞춰 지도에 고정합니다.
- **화선 투영:** YOLOv8과 SAM으로 찾은 불의 외곽선을 DEM에 투영해 지도 좌표로 바꿉니다.
- **비행 기록이 없을 때:** 위성영상에서 첫 위치를 찾고, 여러 장면이 같은 곳을 가리킬 때만 받아들입니다.

### [livecam_detection](https://github.com/sgkim39/livecam_detection)

NVIDIA Jetson에 연결한 카메라 영상에서 물체를 찾고, 네모 박스 대신 **물체의 윤곽선**을 그려 RTSP로 실시간 송출합니다.

```mermaid
flowchart TD
  A[카메라] --> B[에지 검출]
  A --> C[객체 탐지]
  B --> D[윤곽선 추출]
  C --> D
  D --> E[RTSP 송출]
```

- **객체 탐지:** SSD-MobileNet-v2, YOLOv5m, YOLOv8n을 각각 적용
- **에지 검출:** Canny, DoG, Morphological Gradient 방식을 각각 구현

## 🧱 기술 스택

| 분야 | 기술 |
| :-- | :-- |
| 언어 | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| 컴퓨터 비전 | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics_YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white) ![COLMAP](https://img.shields.io/badge/COLMAP-4B5563?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| 공간정보 | ![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat-square&logo=geopandas&logoColor=white) ![Cesium](https://img.shields.io/badge/Cesium-6CADDF?style=flat-square&logo=cesium&logoColor=white) |
| 엣지 디바이스 | ![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white) |
