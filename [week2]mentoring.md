# 상황공유
- 전체적인 프로젝트 일정 [(마일스톤)](https://github.com/boostcampwm-2022/web23_MoMyeon/wiki/%5B%EB%AC%B8%EC%84%9C%5D%EA%B8%B0%ED%9A%8D%EC%84%9C#%EB%A7%88%EC%9D%BC%EC%8A%A4%ED%86%A4-milestones)
- 피처리스트 확인[(스프레드시트)](https://docs.google.com/spreadsheets/d/1gXSn103ELNSmDSsqU3sBvBdIzm2hW027mbipSYNtNcw/edit?usp=sharing)
    - 주차별 계획 -> 데모시나리오 -> 과업 분배
    - ![image](https://user-images.githubusercontent.com/106823684/201873381-c08714a1-11fe-463a-a9d4-7623637099f2.png)

    - Github project 사용
- FE
    - ~
- BE
    - [ERD](https://github.com/boostcampwm-2022/web23_MoMyeon/wiki/%5B%EB%AC%B8%EC%84%9C%5D%EB%94%94%EC%9E%90%EC%9D%B8#erd)
    - [API 명세](https://docs.google.com/spreadsheets/d/1gXSn103ELNSmDSsqU3sBvBdIzm2hW027mbipSYNtNcw/edit#gid=933038505)

# 질문하기
1. next 상태관리
    - react query 적용 해봤지만, prefetchQuery가 정확히 어떻게 작동하는지 이해하기 힘들었습니다.

2. 화상회의 프로그램 `접속-피드백-종료` 로직
    - Q. 통신방식 (API, Socket)
    - Q. 피드백 임시 저장 위치(메모리, 레디스, DB)
    - DB 읽어서 클라로 내리고, 메모리(레디스) 저장, 클라에서 정보를 메모리(레디스)에 저장, 최종완료시(피드백하러가기) DB저장
> 1. 모의면접 [시작하기]로 접속시 3개의 질문 테이블(user_question , interview_question , sample_question)에서 면접관 질문지를 생성 -> 메모리 저장
> 2. 서버 메모리에 저장 -> 서버 터지면 보완해보는 것은 어떤가요? (산술적 용량 계산해보기)
> 3. 피드백 입력후 다음 질문 선택 시 메모리에 임시저장 -> 재접속시 메모리에서 값을 찾아서 전달
> 4. 호스트의[피드백 확인하기] 클릭시 피드백 내용 DB에 저장 -> 메모리에서 피드백 클라로 전달 후 삭제
> 5. 전체 피드백 출력
    - ![image](https://user-images.githubusercontent.com/106823684/201872757-9bf01e6c-61e8-4bd7-a7c0-bf3481fbef2e.png)

3. MVP를 만드는 과정에서 하드코딩 어느 수준이 적절한가?
    - * 백엔드에서 항목을 문자열 -> 상수 변환을 해준다?
> 1. 프론트에서 user/resume로 post 요청, body로 `{"item": 1, "content": "hi"}`와 같이 보낸다.
> 2. 백엔드는 item 테이블에 `1`을 찾는다. 없으면 거절
> 3. resume 테이블에 해당 id값과 유저 id를 외래키로 해서 저장한다.
> 4. 이후 이력서 조회를 요청하면 resume 테이블에서 해당 유저 id에 해당하는 모든 row를 찾고, 각 항목의 id와 문자열을 포함해 응답한다.
> ex) 쿼리 조회값이 (item:1, content: "hi"), (item:2, content: "hello") 이면 {content: "프로젝트 경험: hi\n업무경험: hello" }
1. (하드코딩)프론트에서도 이력서 항목을 고유번호로 다루면 더 간단할까?
 => 미리 합의한 고유번호 테이블을 만들어놓으면 이미 있는 항목인지 db를 조회할 필요가 없을것 같긴 하다.
2. (확장고려)DB item 테이블을 만들고 우선은 손수 값을 넣어두지만, 나중에 관리자페이지에서 추가, 순서, 삭제를 가능하게 만들기
<img width="1288" alt="image" src="https://user-images.githubusercontent.com/106823684/201878568-a9285912-405c-4f41-a3e8-c89af266c57a.png">


4. 

# 생각거리
- 