# AR 개발 tool big 10
https://jelvix.com/blog/5-best-tools-for-ar-development

# ARCore

Google에서 만들고 있는 AR 개발 SDK (Android/ios 모두 지원)
> https://developers.google.com/ar/develop/java/quickstart

Google ARCore codelabs
> https://codelabs.developers.google.com/?category=ar

API Documents
> https://developers.google.com/ar/reference/java/com/google/ar/core/package-summary

# 강좌: Introduction to Augmented Reality and ARCore
> https://www.coursera.org/learn/ar

## Hardware that makes mobile AR work
움직임을 파악하는 하드웨어
- Accelerometer(가속도 센서): 중력가속도가 3축에 작용되는 수치를 이용해 방향과 기울기를 파악, 하지만 움직이는 상태에서는 움직임에 의한 가속도도 함께 측정되어 정확한 기울기를 파악 불가.
- Gyroscope(자이로 센서): 각속도(어느 순간의 회전이 일어나는 뱡향으로 이동하는 정도)가 3축에 작용되는 수치를 이용해 방향과 기울기를 파악, 하지만 정적인 상태에는 각속도가 0이기 때문에 움직임이 있을때만 파악 가능.
서로의 단점을 보완하기 위해 두 가지 센서 모두를 사용하여 기울기를 측정함.
> https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=lagrange0115&logNo=220767476955
- 카메라: 복합적인 기술들(머신러닝, 이미지 프로세싱, 컴퓨터 비전)을 통해 움직임을 파악 가능.

위치를 파악하는 하드웨어
- Magnetometer(자기계): 나침반 같은 역할
- GPS

보여줄 수 있는 하드웨어
- Display

## AR의 Reality와 Immersion을 위한 필수 요소
### Placing and Positioning assets
AR object가 어느 위치에 딱 fixed되어 배치되어야함
> eg. 한 곳에 배치한 object, 카메라의 화각에서 벗어났다가 다시 돌아와도 동일한 위치에 배치되어 있는 채로 보여야함.

### Scale and the size of assets
배치된 AR(Virtual) object가 AR device의 위치에 따라 보이는 크기와 차원이 바뀌어야함
> eg. object가 가까이서는 크게 보였다가 멀리서는 작게 보여야 함, 보는 방향에 따라 다른 부분이 입체감있게 더 부각되어 보여야함.

### Occlusion(교합)
AR object를 다른 object를 가릴때 보이지 않아야 함, 다만 지금으로서는 real world object가 AR object를 가릴 수는 없다는 제약이 존재.

### Lighting for Increased realism
실제 환경의 변화에 따라 AR object에도 색상, 명암, 그리고 그림자가 반영되어야함.
> eg. 불을 꺼서 주변 환경이 어두워졌을때 AR object의 색상과 명암이 변해야함, 움직였을때 그림자도 변해야함.

### Solid argumented assets

### Context awareness
AR Hardware는 변화(움직임)에도 불구하고 빠르게 모든 물체를 트래킹하여 drop이 없도록 해야함. (가장 challenging)

## Tracking
컴퓨터 비전이 중요한 기술로 활용됨, visual information을 scan, recognize, segment, analyze하는 과정을 tracking이라 일컬음.

### Outside-in Tracking
외부 카메라/센서를 활용하여 AR device에 정보를 전달해주는 것.

### Inside-out Tracking
카메라/센서가 AR device에 내장된 것으로 스마트폰이 대표적.

## Fundamentals of ARCore
AR device user의 움직임을 파악하여 AR object가 logical한 상태로 보여지도록 해야함.

### Motion Tracking

Simultaneous Localization and Mapping(SLAM)
- 로봇이나 스마트폰 등이 자신의 물리적 위치, 방향, 기울기 등을 판단하는 기술
> Camera, Depth sensor, Light sensor, Gyroscope, Accelerometer 등의 하드웨어를 이용하여 Data collection

Concurrent Odometry and Mapping(COM)
- Visual 내의 inertial(관성) object의 plane과 feature points를 탐지하여 device의 정확한 pose(position/orientation)을 파악해내는 과정
> Visual data 내의 의자의 각도, 러그의 모서리와 같은 특징적인 feature를 잡아냄

### Environmental understanding: Feature points와 Plane finding
- Surface(면)의 점들을 클러스터링하여 Feature points를 먼저 잡아냄
- Plane(Flat한 Surface)을 찾아내어 AR object을 위치할 수 있도록 함

### Light estimation
- light sensor나 pixel의 average한 incoming light를 계산하여 AR object의 색,, 등을 정할 수 있도록 함

### Anchor
- finding한 plane 기반으로 유저가 정한 AR object의 위치
- 다만 static하지 않고 움직이는 경우 challenging함

## Current Challenges of AR
- UI Metaphors(UI와의 인터랙션 방법을 사용자의 경험과 지식에 비겨서 표현하는 유추적 모형) 부족
- AR의 기술적 제약: size(컴퓨팅 파워), power(에너지), heat(발열)
- 3D 개발 장벽
- Computer Vision의 한계
- occlusion(실제 object가 AR object를 가리게 하는 것을 아직 ARCore가 하지 못함)과 shading(unity에서는 지원됨)의 제약

## Cloud Anchors for shared AR
How users can set up these?
1. Host a native anchor to the cloud.
2. Create a Cloud Anchor (requires Cloud Anchor ID).
3. Cloud Anchor ID shared.
4. Resolve a Cloud Anchor with the ID.
5. Cloud Anchor resolved.

## Tools to create 3D assets

### Poly
이미 만들어진 3D asset을 제공하는 google 레포지토리
> Advanced 3D design tools like Maya, Zbrush, Blender, and 3ds Max 
