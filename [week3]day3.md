
11.23.(수)

## 어제 한 일
- 효석
  -  webrtc 개념 추가 학습, nginx 설정 (https는 못함)
- 승헌
  - TURN 서버용 인스턴스 생성 후 https 적용
  - coturn 설정 후 테스트, 정상 작동 확인
- 용석
  - 도메인 구입 및 설정 -> nCloud SSL적용
  - webRTC 1:1 연결
- 순규
  - webRTC 학습 및 레포지토리 따로 파서 구현

## 오늘 할 일

- 효석
  - webRTC 1:N 연결
- 승헌
  - mediasoup 데모 참고해서 서버 부분 이해하기
- 용석
  - NginX설치 SSL 인증서 설정
  - coTURN 서버 띄우기
  - webRTC 1:N 연결(https://mediasoup.org/ 데모 세팅)
- 순규
  -  webRTC 추가학습
## 이슈
  - 아키텍처 구성

- 다대다 화상 연결을 어떻게 할 것인가?
  - 메시로 연결해보기 -> 1:1로 충분
  - SFU를 구현해보기 -> 학습정도해보기
  - 오픈 소스를 적용하기 -> https://mediasoup.org/

