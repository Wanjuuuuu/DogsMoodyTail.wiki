일단은

필요한거

- 안드로이드 앱 or React Native 앱?
- 앱서버
- Unity engine as Library
- 게임서버
서버를 여러개로 나누어 사용하는것이 일반적.
부하가 큰것은 다 따로 서버를 떼어놓는다고 한다.
인증서버, L4스위치 (유저가 접속하는 서버를 나누어주는거라는데 ?? 어떤써버??), 웹으로 된 게임서버(간단히 아이템 보여주기등.. db 접속 전송 등의 작업), 게임서버(실시간 플레이할때라는데.. 자세히 모르겟), 채팅서버, CDN 서버(클라가 다시 앱다운 받았을때 새롭게 데이터를 받는 용도,.,,)
https://popcorntree.tistory.com/166
- 데이터 베이스

- phase1: 유저의 playlist -> phase2: 추천시스템

NO SQL: Graph DB or Document DB (MongoDB)?? Wide Column Database(HBase, 이게 Hadoop과 자주 사용되는듯) 
https://khj93.tistory.com/entry/Database-RDBMS%EC%99%80-NOSQL-%EC%B0%A8%EC%9D%B4%EC%A0%90
Redis: 시스템 메모리를 사용하는 Key-value 구조의 Store
https://brunch.co.kr/@skykamja24/575


hadoop: 여러대의 컴퓨터 클러스터에서 대규모 데이터 세트를 분산해서 처리할 수 있도록 해주는 츠레임워크 https://m.blog.naver.com/acornedu/222069158703
Spark: 데이터 처리를 위한 빠른 속도로 병렬 처리를 할 수 있는 엔진
https://velog.io/@jodawooooon/Hadoop-Hadoop-Spark-Hive..-%EB%8F%84%EB%8C%80%EC%B2%B4-%EB%AD%90%EA%B0%80-%EB%8B%A4%EB%A5%B8%EA%B1%B8%EA%B9%8C


Look-alike:

https://deview.naver.com/data/deview/session/attach/6_Look-alike%20Modeling%20and%20Serving%20%EB%B9%84%EC%8A%B7%ED%95%9C%20%EC%82%AC%EB%9E%8C%EC%9D%84%20%EC%B0%BE%EC%95%84%EC%A3%BC%EC%84%B8%EC%9A%94.pdf


- phase3: 동시 접속 대화 음성 스트리밍 기능 구현 아돈노


https://velog.io/@codelog/react-native-%EC%97%90%EC%84%9C-unity-%EC%9E%84%EB%B2%A0%EB%94%A9%ED%95%98%EA%B8%B0

react native?


https://kukuta.tistory.com/251
게임서버

https://tech.kakao.com/2021/10/18/collaborative-filtering/
추천시스템