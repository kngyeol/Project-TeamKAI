# Project: TeamKAI

![TeamKAI minimal promotional poster composed from an actual vehicle photo](./assets/cover.png)

> LiDAR로 콘 트랙을 인식하고 경로와 차량 제어로 연결한 자율주행 자작차 프로젝트

| 항목 | 내용 |
| --- | --- |
| 기간 | 2023.11 - 2024.11 |
| 형태 | 건국대학교 자율주행 자작차 동아리 프로젝트 |
| 담당 | Perception Part Lead, Perception & Planning |
| 핵심 기술 | ROS Noetic, C++, Python, PCL, OpenCV, SocketCAN, ESP32 |
| 소스 코드 | [kngyeol/TeamKAI](https://github.com/kngyeol/TeamKAI) |
| 공개 범위 | 공개용 설명·다이어그램과 실제 차량·인지 아티팩트 수록 |

## 목차

- [프로젝트 개요](#프로젝트-개요)
- [실차](#실차)
- [시스템 구조](#시스템-구조)
- [LiDAR 인지 파이프라인](#lidar-인지-파이프라인)
- [담당 작업](#담당-작업)
- [문제 해결](#문제-해결)
- [주행 전략](#주행-전략)
- [기술 스택](#기술-스택)
- [관련 저장소와 공개 범위](#관련-저장소와-공개-범위)

## 프로젝트 개요

TeamKAI는 파란색과 주황색 콘으로 구성된 트랙을 인식하고, 주행 가능한 경로를 만들어 조향·속도 제어로 전달하는 자율주행 자작차 프로젝트입니다.

LiDAR와 카메라에서 얻은 인지 결과를 Planning과 Control로 전달하고, CAN과 ESP32를 통해 실제 차량의 조향·구동 장치에 연결했습니다.

## 실차

![TeamKAI autonomous race car at K-City](./assets/vehicle-kcity.jpg)

K-City 콘 트랙에서 촬영한 실제 차량입니다. 대표 포스터도 이 사진만 사용해 구성했으며 생성형 차량 이미지는 사용하지 않았습니다.

## 시스템 구조

![TeamKAI system architecture](./assets/architecture.svg)

- LiDAR와 카메라는 콘, 트랙과 신호 정보를 인지합니다.
- Planning은 좌·우 콘 배열을 바탕으로 주행 경로와 제어 목표를 구성합니다.
- Control은 조향 CAN과 ESP32 기반 속도·제동 장치에 명령을 전달합니다.
- E-Stop은 차량 구동 계층의 안전 장치로 연결됩니다.

## LiDAR 인지 파이프라인

![TeamKAI LiDAR perception pipeline](./assets/perception-pipeline.svg)

Ouster LiDAR의 큰 포인트클라우드에서 주행에 필요한 콘 트랙 정보만 남기기 위해 단계를 나누어 처리했습니다.

1. 전방 관심 영역을 남기는 ROI 필터링
2. RANSAC 기반 지면 평면 제거
3. 콘 높이 범위 중심의 후보 필터링
4. 가까운 콘부터 연결해 좌·우 콘 배열 구성

<p align="center">
  <img src="./assets/cone-detection.jpg" width="40%" alt="Camera cone detection result" />
  <img src="./assets/lidar-rviz.png" width="56%" alt="LiDAR point cloud and cone visualization in RViz" />
</p>

위 이미지는 실제 프로젝트의 카메라 검출 결과와 RViz 기반 LiDAR 실험 화면입니다.

## 담당 작업

- 인지 파트 리드로 LiDAR 콘 검출 파이프라인 설계·구현
- C++와 PCL을 이용한 포인트클라우드 필터링 및 콘 후보 추출
- 차량 heading 변화에도 트랙 경계를 유지하도록 좌·우 콘 배열 구성
- 카메라 기반 콘·신호 인지 실험과 인지 결과의 Planning 연동
- 콘 트랙 경로 생성과 차량 제어 인터페이스 통합 참여

공개 소스 저장소는 2026년에 정리한 코드 스냅샷으로, 2024년 당시의 전체 협업 커밋 이력을 재현하는 저장소는 아닙니다.

## 문제 해결

### 큰 PointCloud에서 콘 트랙 정보만 유지

**문제**

원본 LiDAR 입력에는 지면, 주변 구조물과 원거리 잡음이 함께 포함되어 있어 필요한 콘 정보를 곧바로 사용하기 어려웠습니다.

**대응**

- ROI, 지면 제거와 높이 필터를 순서대로 적용했습니다.
- 각 단계의 결과를 RViz에서 확인하며 불필요한 포인트가 제거되는지 분리해 검증했습니다.
- 최종 후보를 트랙 경계에 사용할 좌·우 배열로 전달했습니다.

### Heading 변화에서 좌·우가 뒤바뀌는 문제

차량 좌표의 단순 y축 부호만 사용하면 heading이 크게 바뀔 때 트랙의 좌·우 의미가 흔들릴 수 있었습니다. 현재 위치에서 가까운 콘을 시작점으로 삼고 인접 콘을 순차적으로 연결해 좌·우 배열을 유지하는 방향으로 처리했습니다.

## 주행 전략

![TeamKAI two-lap strategy](./assets/lap-strategy.svg)

대회 규칙의 두 바퀴 주행을 고려해 1랩에서 트랙맵을 구성하고 2랩에서 맵 기반으로 더 빠르게 추종하는 전략을 수립했습니다. 이 저장소에서는 전략을 설명하며, 완전 구현이나 성능 향상을 완료된 정량 성과로 주장하지 않습니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Runtime | ROS Noetic, Ubuntu 20.04, C++, Python |
| Perception | Ouster LiDAR, PCL, OpenCV, YOLO |
| Planning | Cone sorting, path generation, Stanley, Pure Pursuit |
| Vehicle Interface | SocketCAN, ESP32, rosserial |
| Sensors | LiDAR, Camera, GPS, IMU, Encoder |

## 관련 저장소와 공개 범위

실행 코드와 세부 구성은 별도의 [TeamKAI 공개 소스 저장소](https://github.com/kngyeol/TeamKAI)에서 확인할 수 있습니다. 이 저장소는 프로젝트 소개를 위한 문서·다이어그램·선별 아티팩트만 담습니다.

미검증 검출률, 2026년에 작성한 ROS2 재설계 목표값과 팀 전체 결과를 개인 단독 성과로 사용하지 않았습니다. 자세한 기준은 [NOTICE.md](./NOTICE.md)를 참고해 주세요.
