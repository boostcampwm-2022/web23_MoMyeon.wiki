# 도메인 구입 및 설정
- 가비아를 사용함
초기 도메인 비용이 저렴하여 선택했습니다. 통상 미끼상품으로 1년간은 저렴하지만 이후 연장시 비싼 경우가 있습니다. 서비스를 지속적으로 제공하고자 한다면, 식별이 용이하고 장기간 보유시 저렴한 도메인을 선택하는 것이 유리합니다.(장기 보유는 `*.com`, `*.co.kr`, `*.net`이 더 저렴) 
## 도메인 구입
1. 로그인 후 원하는 도메인을 검색(_**오타 주의**_)
![image](https://user-images.githubusercontent.com/106823684/203195887-049f87d5-5ec9-4dc6-a2c5-2e34ee81742c.png)
2. 구입을 희망하는 도메인을 선택-신청하기
![image](https://user-images.githubusercontent.com/106823684/203196548-a8c7d485-0bf0-4064-82ba-acaa0cbd0061.png)
3. 신청 정보 입력
- 등록기간을 선택 후 소유자의 정보를 입력
![image](https://user-images.githubusercontent.com/106823684/203196865-6e98c63f-2d30-4c7d-a1ae-529a70f1ce24.png)
- 이메일 인증
![image](https://user-images.githubusercontent.com/106823684/203197090-4bfda5c8-8a01-454a-bbd4-ec5305b34f7f.png)
- 약관확인 후 동의 후 신청하기
![image](https://user-images.githubusercontent.com/106823684/203196903-552bad94-b5c5-4e5f-bfb2-c542fd745c7a.png)
4. 서비스 비용 결제
![image](https://user-images.githubusercontent.com/106823684/203197376-c5297fff-d66b-4751-a9b3-24b585af6b1e.png)
- 결제 방법 선택 및 약관 동의 후 결제하기
![image](https://user-images.githubusercontent.com/106823684/203197693-7840431a-d708-4d32-87bd-c5b93feda1b7.png)
- 결제 과정은 생략(삼성페이 good)
5. 정보확인
![image](https://user-images.githubusercontent.com/106823684/203198019-54613fbc-9375-4c93-9669-9d722195946f.png)
## 도메인 설정
1. my가비아-이용중인 서비스
![image](https://user-images.githubusercontent.com/106823684/203198324-4dfb02d3-f0a6-4bd2-939b-b7fcb9e0a308.png)
2. 해당 도메인 관리 클릭
![image](https://user-images.githubusercontent.com/106823684/203198631-b55be53a-03ad-4fb2-ac35-a6cc5bc22589.png)
3. 아래로 스크롤 후 DNS 정보 - 도메인 연결 [설정]
![image](https://user-images.githubusercontent.com/106823684/203198814-3ff71a93-093d-4590-8ade-3b2e77ba34fb.png)
4. 도메인 명 확인 후 [설정]클릭
![image](https://user-images.githubusercontent.com/106823684/203199170-ea40ebcc-41d8-4331-a48c-9778b4f3c94a.png)
5. DNS 설정 - 레코드 수정
![image](https://user-images.githubusercontent.com/106823684/203199231-1f8e7645-c2bc-4293-81e0-bc0c50a9db0a.png)
6. 레코드 수정 - 레코드 추가
![image](https://user-images.githubusercontent.com/106823684/203199291-ab28967c-e73d-4d0e-a1ee-58ecf42de800.png)
7. 호스트 이름 - IP 주소 - [확인] 
- 호스트 이름: 도메인 앞에 붙는 식별자 ex) `www` `api` `dev`등 
- IP 주소: 연결할 서버의 public IP로 port번호는 제외 ex)
![image](https://user-images.githubusercontent.com/106823684/203199395-7a70e670-04b5-4619-81fb-95d3a3ef799b.png)
8. 등록 완료
![image](https://user-images.githubusercontent.com/106823684/203200062-8756f58e-2c01-434b-86eb-e652698e145d.png)
9. 접속
![image](https://user-images.githubusercontent.com/106823684/203201768-2dc04e2c-76f2-4e11-991d-6e300d14004e.png)

# SSL 적용하기
- 무료인 [SSL For Free(https://manage.sslforfree.com/)](https://manage.sslforfree.com/)를 사용하겠습니다.
1. 회원가입-로그인
![image](https://user-images.githubusercontent.com/106823684/203202387-1b5429e2-a3aa-438f-8d82-915a69249f85.png)
2. NewCertificate
![image](https://user-images.githubusercontent.com/106823684/203202538-50c02306-4bf0-418e-8ae1-5aab483a6ab6.png)
3. Enter Domains - Next Step
![image](https://user-images.githubusercontent.com/106823684/203202712-222223c7-19cd-4896-81b3-6560ce37e4a0.png)
4. 90-Day - Next Step
![image](https://user-images.githubusercontent.com/106823684/203202963-35caa465-d015-45d2-b9f0-3d8249b1e29e.png)
5. CSR & Contact - Next Step
![image](https://user-images.githubusercontent.com/106823684/203203052-2b4642d0-66c4-406d-ab8d-d520d314ef67.png)
6. Finalize Your Order - 무료 - Next Step
![image](https://user-images.githubusercontent.com/106823684/203203542-44c1650f-9544-4a57-88d3-b4e5f1310ca3.png)
7. Verification Method 확인
![image](https://user-images.githubusercontent.com/106823684/203207030-0a4fdf46-2b13-4e05-a6f6-d7d05133184a.png)
8. DNS 레코드 등록
- 레코드 수정 - 레코드 추가 - 타입 `CNAME` 선택 7번의 값 복사-붙여넣기
- 호스트: Name 에서 `_NAME_VALUE.domain.name` 라면 호스트에 ``_NAME_VALUE`만 입력
- 값/위치: Point To의 값에 끝에 `.`을 붙임
- TTL: TTL에 맞춰 설정
[image](https://user-images.githubusercontent.com/106823684/203207476-81e453b8-c491-4306-8011-5c298c6d85d2.png)
9. (5~1-분 후)Verify Domain 클릭
![image](https://user-images.githubusercontent.com/106823684/203208174-2803c202-6fa1-4532-b882-a2a146006d74.png)
(CNAME이 등록이 늦어지면 다음과 같은 안내 출력)
![image](https://user-images.githubusercontent.com/106823684/203208403-44fe6ff9-2d72-4d3c-8f59-005e6b513d27.png)
(인증된 화면)
![image](https://user-images.githubusercontent.com/106823684/203209777-b903d97f-9c9a-4df7-9c14-089c2c3d1bf2.png)
10. Download
![image](https://user-images.githubusercontent.com/106823684/203210003-88b4722e-176a-438b-ba74-6fbf73831193.png)
압축을 풀어주면 인증서와 키가 들어 있다.
- ├── ca_bundle.crt
- ├── certificate.crt
- └── private.key
11. 서버에 접속해 구동하는 서버에서 인증서를 다운받아 적용시키면 된다.
- `momyeon.site` 로 받은 인증서를 `dev.momyeon.site`에 적용 시키면 안전하지 않은 연결로 나오게 된다.
![image](https://user-images.githubusercontent.com/106823684/203213118-a5d587c1-279b-4341-8b1c-edf47945935c.png)
13. `dev.momyeon.site`로 다시 인증을 받고, 인증서를 변경하니, 정상적으로 연결되었다.
![image](https://user-images.githubusercontent.com/106823684/203214260-f79e0815-4715-43eb-b65b-8e77a00a7b39.png)
* 신청하는 호스트 도메인 확인이 필요하다!