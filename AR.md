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
- Visual 내의 inertial(관성) object의 plane과 feature points를 탐지하여 object의 정확한 pose(position/orientation)을 파악해내는 과정
> Visual data 내의 의자의 각도, 러그의 모서리와 같은 특징적인 feature를 잡아냄

### Environmental understanding: Feature points와 Plane finding
- Surface(면)의 점들을 클러스터링하여 Feature points를 먼저 잡아냄
- Plane(Flat한 Surface)을 찾아내어 AR object을 위치할 수 있도록 함 (현재로서 arcore는 plane이 moving하지 않는다고 가정)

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

### Advanced 3D design tools
Maya, Zbrush, Blender, and 3ds Max 

### Poly
이미 만들어진 3D asset을 제공하는 google 레포지토리

### Unity

## Mechanics of ARCore
- Surface detection and creating planes
- Hit-testing(적중 테스트: 사용자 제어 커서가 화면에 그려진 주어진 그래픽 객체와 교차하는지 여부를 결정하는 프로세스) and pose
- Placing anchor points
- Occlusion between virtual assets
- Light estimation: matching virtual light to assets
- Multi-plane detection and spatial mapping

## Resources

### Poly: https://poly.google.com/

Poly is an online library where people can browse, share, and remix 3D assets. An asset is a 3D model or scene created using Tilt Brush, Blocks, or any 3D program that produces a file that can be uploaded to Poly. Many assets are licensed under the CC BY license, which means developers can use them in their apps, free of charge, as long as the creator is given credit.

### Tilt Brush: https://www.tiltbrush.com/

Tilt Brush lets you paint in 3D space with virtual reality. Unleash your creativity with three-dimensional brush strokes, stars, light, and even fire. Your room is your canvas. Your palette is your imagination. The possibilities are endless.

### Blocks: https://vr.google.com/blocks/

Blocks lets you easily create 3D objects in virtual reality, no matter your modelling experience. Using six simple tools, you can bring your applications to life, create a volumetric masterpiece, or simply let your imagination run wild.

### Google Developer Portal: https://developers.google.com/

The entry point to the Google developer community, including relevant news, announcements, and resources.

### Unity game engine: https://unity3d.com/

Unity is a cross-platform game engine developed by Unity Technologies, which is primarily used to develop both three-dimensional and two-dimensional video games and simulations for computers, consoles, and mobile devices. Unity has become a popular game engine for creating VR and AR content.

### Sceneform: https://developers.google.com/ar/develop/java/sceneform/

An overview of building with Google's Sceneform to create AR content.

## Glossary
Accelerometer - measures acceleration; for ARCore-capable smartphones, it helps enable motion tracking (Module 2).

Anchors - user-defined points of interest upon which AR objects are placed. Anchors are created and updated relative to geometry (planes, points, etc.) ARCore detects in the environment (Module 2).

Asset - refers to a 3D model (Module 1).

Augmented Reality (AR) - a direct or indirect live view of a physical, real-world environment whose elements are "augmented" by computer-generated perceptual information (Module 1).

Computer Vision - a blend of artificial intelligence and computer science that aims to enable computers (like smartphones) to visually understand the surrounding world like human vision does (Module 2).

Concurrent Odometry and Mapping (COM) - motion tracking process for ARCore, and tracks the smartphone’s location in relation to its surrounding world (Module 2).

Design Document - a guide for your AR experience that contains all of the 3D assets, sounds, and other design ideas for your team to implement (Module 3).

Drift - refers to the accumulation of potential motion tracking error. If you walk around digital assets too quickly, eventually the device's pose may not reflect where you actually are. ARCore attempts to correct for drift over time and updates Anchors to keep digital objects placed correctly relative to the real world (Module 2).

Edit-time - when edits/changes are made during non-gameplay mode/edit mode and before your application or game is deployed (Module 4).

Environmental understanding - understanding the real world environment by detecting feature points and planes and using them as reference points to map the environment. Also referred to as context awareness (Module 2).

Feature Points - are visually distinct features in your environment, like the edge of a chair, a light switch on a wall, the corner of a rug, or anything else that is likely to stay visible and consistently placed in your environment. ARCore uses feature points in the captured camera image to compute change in location, further environmental understanding, and place planes in an AR app (Module 2).

Framing - with regards to mobile AR design, this is the strategic placement of 3D objects in the environment to avoid breaking immersion (Module 4).

Google Poly - a free repository of 3D assets that can be quickly downloaded and used in your ARCore experience (Module 3).

GPS - global navigation satellite system that provides geolocation and time information; for ARCore-capable smartphones, it helps enable location-based AR apps. (Module 2).

Gyroscope - measures orientation and angular velocity; for ARCore-capable smartphones, it helps enable motion tracking (Module 2).

Hit-testing - used to take an (x,y) coordinate corresponding to the phone's screen (provided by a tap or whatever other interaction you want your app to support) and project a ray into the camera's view of the world. This returns any planes or feature points that the ray intersects, along with the pose of that intersection in world space. This allows users to select or otherwise interact with objects in the environment (Module 4).

HMD - Head-Mounted Display (Module 1).

Immersion - the sense that digital objects belong in the real world. Breaking immersion means that the sense of realism has been broken; in AR this is usually by an object behaving in a way that does not match our expectations (Module 2).

Inside-Out Tracking - when the device has internal cameras and sensors to detect motion and track positioning (Module 2).

Light estimation - allows the phone to estimate the environment's current lighting conditions (Module 2).

Magnetometer - measures cardinal direction and allows ARCore-capable smartphones to auto-rotate digital maps depending physical orientation, which helps enable location-based AR apps (Module 2).

Motion Tracking - in the basic sense, this means tracking the movement of an object in space. ARCore uses your phone's camera, internal gyroscope, and accelerometer to estimate its pose in 3D space in real time (Module 2).

Multi-plane detection - ARCore's ability to detect various surfaces as different height and depth (Module 4).

Occlusion - when one 3D object blocks another 3D object. Currently, this can only happen with digital objects. ARCore objects cannot be occluded by a real world object (Module 2).

Outside-In Tracking - when the device uses external cameras or sensors to detect motion and track positioning (Module 2).

Phone Camera - supplies a live feed of the surrounding real world upon which AR content is overlaid when using mobile AR (Module 2).

Placing - when the tracking of a digital object is fixed, or anchored, to a certain point in the real-world (Module 2).

Plane Finding - the smartphone-specific process by which ARCore determines where horizontal and vertical surfaces are in your environment and uses those surfaces to place and orient digital objects (Module 2).

Pose - the unique position and orientation of any object in relation to the world around it, from your mobile device to the augmented 3D asset that you see on your display (Module 4).

Raycasting - projecting a ray to help estimate where the AR object should be placed in order to appear in the real-world surface in a believable way; used during hit testing (Module 3).

Runtime - when edits/changes are made during active gameplay mode or while your app is running. For example, you can download Poly assets while your application is in gameplay mode or running (Module 4).

Scaling - When a placed AR object changes size and/or dimension relative to the AR device's position; enabled by environment understanding. (Module 2)

SLAM - motion tracking process that tracks the device in relation to its surrounding world (Module 2).

Spatial mapping - the ability to create a 3D map of the environment and helps establish where assets should be posed (Module 4).

Standalone headset - VR or AR headset that does not require external processors, memory, or power (Module 1).

Surface detection - allows ARCore to place digital objects on various surface heights, to render different objects at different sizes and positions, and to create more realistic AR experiences in general (Module 4).

Unity - cross-platform game engine and development environment for both 3D and 2D interactive applications (Module 4).

User Experience (UX) - the process and underlying framework of enhancing user flow to create products with high usability and accessibility for end users (Module 3).

User Flow - the journey of your app's users and how a person will engage, step by step, with your AR experience (Module 3).

User Interface (UI) - the visuals of your app and everything that a user interacts with (Module 3).

User interface metaphor - gives the user instantaneous knowledge about how to interact with the user interface, like a QWERTY keyboard or a computer mouse (Module 2).

Virtual Reality (VR) - the use of computer technology to create a simulated environment, placing the user inside an experience (Module 1).