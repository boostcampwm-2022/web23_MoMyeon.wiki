## 프로젝트명
<img width="170" alt="image" src="https://user-images.githubusercontent.com/106823684/201805789-52ef3a88-13cd-4b58-9f85-fb7da8f1fa13.png">

## 주제
온라인 모의 면접 서비스 

## 참여자

| [J102](https://github.com/Hyodori04)#서효석 | [J105](https://github.com/SeungheonShin)#신승헌 | [J206](https://github.com/yongseok-dev)#최용석 | [J219](https://github.com/kabosuMy3a)#홍순규 |
---|---|---|---
<img width="100" src="https://avatars.githubusercontent.com/u/57362573?s=60&v=4">|<img width="100" src="https://avatars.githubusercontent.com/u/75475398?s=60&v=4">|<img width="100" src="https://avatars.githubusercontent.com/u/106823684?s=60&v=4">|<img width="100" src="https://avatars.githubusercontent.com/u/44742646?v=4">

## 개요
‘온라인 모의 면접 서비스' 온라인으로 다대다 모의 면접을 모집하고 진행할 수 있는 개발자 대상 서비스. 각자 원하는 질문을 사전에 준비할 수 있으며, 모의 면접 시 이력서 열람, 코멘트 작성, 면접 피드백과 같은 모의 면접 편의 UI를 지원한다.

최대 6명 규모의 모의 면접 서비스를 진행할 예정으로, 브라우저 부담이 강한 peer-to-peer mesh 방식의 webRTC 구현이 아닌 서버가 mediaStream을 받아 선별해 전달하는 SFU 방식의 webRTC 사용해 높은 사용자 경험을 갖는 서비스를 제공할 예정입니다.

## 배경 (Background)
개발자 인력은 점점 중요해져가고 있다. 개발자 채용에서 면접은 빼놓을 수 없는 중요한 과정이다. 이에 개발자들은 면접 준비에 많은 시간을 쏟는다. 면접을 잘 준비하기 위해서 비슷한 분야의 사람들과 모의면접을 진행하기도 한다. 하지만 현재 모의 면접을 진행하기 위해서 사람들을 모으는 것이 쉽지 않다. 또한 면접준비를 하며 준비한 질문들을 정리하는 것도 번거롭다. 이에 우리 서비스는 모의 면접 인원을 쉽게 모을 수 있게 하고, 질문 들을 관리하여 서비스 안에서 모의 면접을 진행할 수 있게 하려고 한다.

## 목표
- 서효석
    - 누가봐도 납득, 이해할 만한 코드를 짜기, 유지보수가 가능한 코드를 짜기
    - 기본 구현을 넘어서, 문제 상황을 예측하고 처리하기
    - 기업에서 마주할 만한 문제들을 생각하여 구현하기
- 신승헌
    - 이유가 있는 기술선택, 개발하기
    - 한번에 프로젝트를 완성하기보단 나중에 더 견고하게 개선하기
- 최용석
    - 역량 리스트를 바탕으로 주차 별 목표 설정 및 완료하기
    - 집중과 몰입을 바탕으로 프로젝트팀 협업 과정을 이뤄나가기
    - 프로젝트에 적용된 개념, 기술은 제대로 이해하기
- 홍순규
    - 구현을 하면서 흥미를 많이 느낄 수 있으면 좋겠다
    - 팀원들과 충분히 소통을 하는 경험을 갖고 싶다
    - 디테일, 실용 가능한 서비스 제작

## 기능 소개

- 메인페이지
    - 무한스크롤 & 카테고리 검색
![무한스크롤](https://user-images.githubusercontent.com/106823684/208058829-6e2a6091-e522-4bda-8178-733c78bcb06a.gif)
    - 로그인 & 로그아웃
![로그인로그아웃](https://user-images.githubusercontent.com/106823684/208058872-22fdd4c1-08be-4ba3-8a5c-7dc6025a7132.gif)
- 상세페이지
    - 작성
![모의면접모집](https://user-images.githubusercontent.com/106823684/208059170-e5fc71c2-098d-4226-9e62-bbd8b22c68e5.gif)
    - 보기
![상세보기](https://user-images.githubusercontent.com/106823684/208059117-e7f9b63f-c5d2-4166-b2ff-e1be1e87d978.gif)
        
- 면접프로그램
    - 모의면접 접속
![모의면접 입장](https://user-images.githubusercontent.com/106823684/208059216-56665459-9e5a-40eb-ba70-2d76905c666a.gif)
    - 피드백 입력
![피드백 입력](https://user-images.githubusercontent.com/106823684/208059258-47698656-691b-436a-9a45-266fd26dd33b.gif)
    - 피드백 결과 
![피드백 보기](https://user-images.githubusercontent.com/106823684/208059324-e807a80f-b873-4bf7-8c0d-ec8a9f1f38b1.gif)
        
- 마이페이지
    - 이력서 관리
![이력서](https://user-images.githubusercontent.com/106823684/208059407-41b83b6b-72d8-4582-8bab-2abf0d1d46ad.gif)
    - 면접 관리
![모의면접 관리](https://user-images.githubusercontent.com/106823684/208059431-58b7f817-0bb7-40bd-9e1c-8922b83bf0d1.gif)
    - 면접 질문 관리
![질문관리](https://user-images.githubusercontent.com/106823684/208059473-10018c71-02de-458b-9ab6-aa205bb67ba7.gif)