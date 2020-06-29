2020년 06월 29일 아키텍쳐 회의

참석: LG전자, ETRI, 커먼컴퓨터

플랫폼 Pkg를 포함한 Docker Template이미지 초안 공유

플랫폼 Pkg에 대한 설명
  -> DB연결, 머신 러닝 서비스, AI엔진 연결 서비스용 라이브러리나 API 모음

Docker hub
  - 사용자가 ID를 각각 만들어야 함
  - 기관 차원에서 완전 공개하기 어려운 이미지나 테스트 단계 이미지를 모두 올리는 것에 문제가 있을 수 있음
  - 각 기관들끼리 협업하는 느낌이 줄어듬
**  -> private Docker registry를 만들어 이용**

DataBase용 도커 이미지를 만드는 것이 좋음

연구노트, 회의록 등을 위한 공용문서 모음집이 필요함
  -> Github wiki 이용

다음 회의(7월 7일 화요일)까지 준비사항
커먼 컴퓨터
  - jupiter, tensorflow 개발을 위한 Docker Template 이미지(Dockerfile) 준비
  - ROS 개발은 ETRI에서 만든 Dockerfile 사용
  - agent는 추후에 공유

ETRI
  - 컨테이너 사용에 관한 설명 준비

