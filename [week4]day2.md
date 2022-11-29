<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

11.29.(화)
--
## 어제 한 일
- 효석
  - 데모 코드 적용 (실패)
 
- 승헌
  - 로그인 확인용 유저 정보 조회 api 구현
 
- 용석
  - 더미 데이터 준비(SQL)
  - 화상프로그램 랜덤 출력용 API(초안)

- 순규
  - 실제 api 연결
  - 사용자 확인 로직 변경 (쿠키 -> api 요청)
  - 쿠키 알아보기
  - webRTC mediasoup 구현하고 배포 (동작 확인)
 
## 오늘 할 일
- 효석
  - 데모 코드 수정해보기
  - 면접프로그램 레이아웃 그리기

- 승헌
 
- 용석(개인일정 13:00~15:00)
  - 화상프로그램 질문 랜덤 생성시 feedback 저장
 
- 순규
  - 메인페이지 완성 
  - 배포 결과에 따라 webRTC component 만들기

## 이슈

- dev / main 관련
  - (API 테스트하려면 배포 해야함 ?)
- readme
- 개발단계 구분 치밀하지 않음
- 신청 없는 상태에서 질문 준비하는게 쉽지 않음(2단계 로직 정리 필요)

- 로그인 로컬에서 테스트 하기 어려움, cookie sameSite, secure 문제 있음
   -  sameSite none으로 설정하면, https에서만 보내는 secure 설정해야 동작함: 배포되면 문제가 없으나 테스트가 어려움 .
   -  일단 쿠키로 확인하는 로직 거치고 


- webRTC 현황
   - 프론트 코드 배포 서버에서 동작 실패 
   - 개인 인스턴스에서 동작 확인 
   - 이식하려면 결국 프론트 배포 서버에서 동작되게 해야 함 


