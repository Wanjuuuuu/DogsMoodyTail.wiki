# AR 개발 tool big 10
https://jelvix.com/blog/5-best-tools-for-ar-development

# ARCore

Google에서 만들고 있는 AR 개발 SDK (Android/ios 모두 지원)
> https://developers.google.com/ar/develop/java/quickstart

Google ARCore codelabs
> https://codelabs.developers.google.com/?category=ar

API Documents
> https://developers.google.com/ar/reference/java/com/google/ar/core/package-summary

## 강좌: Introduction to Augmented Reality and ARCore
> https://www.coursera.org/learn/ar

### Hardware that makes mobile AR work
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

