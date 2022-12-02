# web23 모면 :  데모 공유 3주차

![image](https://user-images.githubusercontent.com/106823684/205201693-e154a8fb-4c58-4d12-a9f7-aedea79e2a70.png)

                                                                발표 및 작성: J219 홍순규

## 3주차 한 줄 요약 : webRTC Deepdive

## 프로젝트 소개

![image](https://user-images.githubusercontent.com/106823684/205201743-4229611e-e143-4b9f-a9d6-5eb134db0414.png)

**최대 6명이 한 번에 참여할 수 있는 모의 면접 서비스를 진행할 예정으로, 브라우저 부담이 강한 P2P mesh 방식의 webRTC 구현이 아닌** 

**서버를 사용하는 Sellective Forwarding Unit (SFU) 방식을 사용해 높은 사용자 경험을 갖는 서비스를 제공하고자 합니다.** 

![image](https://user-images.githubusercontent.com/106823684/205201790-d04e615e-1f74-43f2-ae0c-39145184d8b1.png)

## 프로젝트 진행상황

![image](https://user-images.githubusercontent.com/106823684/205201807-4914ee04-72d3-4c39-85d4-7288780ed7af.png)

webRTC는 저희 프로젝트의 핵심 기술인만큼 저희 모두가 이해하고 간다는 마음으로 

프로젝트 서비스 개발을 한 주간 일시정지하고, webRTC 학습 및 데모 개발을 진행했습니다.

저희 서비스에 데모를 이식하고 다양한 기능을 추가하는 것은 다음 주로 기획하고 있습니다. 

```jsx
월/ webRTC 이론 학습, TLS(https), Nginx, 데모 배포 설정

화,수/ webRTC 학습 및 1:1 mesh 구현 

수,목/ mediasoup 공식 문서 읽기 및 예제 들여 보기

/*

대체로 비슷한 학습을 공유했지만, 저의 유능한 팀원들은 저보다 진도가 빠릅니다!

팀원들이 추가로 진행한 부분이 있지만 발표자료는 제 활동 기준입니다.

- turn 서버 구축

- meidasoup N:N 데모 구현

*/
```

## WebRTC API 소개

WebRTC는 플러그인의 도움 없이 브라우저끼리 통신을 주고 받기 위해 설계된 API 입니다. 

![image](https://user-images.githubusercontent.com/106823684/205201862-4a809c20-2b99-4a6c-b08b-d0551e2f080d.png)

[webrtc.org/getting-started/overview](https://webrtc.org/getting-started/overview)

`MeidaStream:` 오디오와 비디오

`RTCDataChannel()`도 있는데요. 이 API는 `MediaStream` 외의 Text, File, Binary Data 등을 전송하는데 사용해요. WebRTC의 의의대로 브라우저 끼리 데이터를 주고 받기 위해서 사용합니다. 

[[WebRTC samples](https://webrtc.github.io/samples/)](https://webrtc.github.io/samples/)

자세한 건 여기서 해보실 수 있습니다.

## 구현 전에 배포부터

webRTC 배포 환경에서는

`MediaStream` 을 만드는 WebRTC API인 `getUserMedia()`에서 TSL(https) 적용이 필요합니다. 

피어간 연결을 담당하는 `RTCPeerConnection()` 에는 turn 서버라는 것을 사용할 수 있는데요. 

turn 서버 유료 구매하지 않고 직접 구축한다면 TSL이 필요합니다.

```jsx
1. ncloud 인스턴스 새로 만들어서 사용

2. 도메인 발급

3. 인증서 발급은 letsenscrpyt, zerossl 등을 사용 

4. https 적용은 nginx를 이용함. 
		
		80(http) -(포트포워딩)> 443(https) -(리버스 프록시)> http://localhost:3000
```

## 1 : 1 WebRTC Tutorial

배포 URL 삭제 -221130

- 배포 후  발견한 버그 목록
    
    
    - 2명 꽉 차면 에러 없이 연결 안 됨
    - 웹캠 없을 때 에러처리 안됨
    - 아이폰 크롬에서 모바일에서 화면 띄우기 불가능, 전송은 됨 ??
    - 구글에서 제공하는 시그널링 서버가 느려짐
        
        → 팀원이 coturn으로 구축한 turn 서버 사용
        
    - **카메라 허용 안한 사람 두 명이 동시에 들어오면 그 방 연결 안 됨**
        
        → 
        
        구현 로직의 문제일까? 
        
        ⇒ 
        
        로직을 잘 짜기 
        
        카메라 허용 확인을 입장하기 전에 받고, 참여하기
        
    

여기까지 webRTC 튜토리얼

## N:N 으로 가기 전에

저희는 N:N 연결을 목표로하는 서비스이고, 최대 인원이 6명인 서비스입니다. 

생각해 본 구현 방법은 아래와 같습니다. 

1. mesh 방식으로 N:N 해보자 

→ 

저희가 1:1로 구현한 방식을 사용해서 확장하거나 

peer.js 같은 라이브러리를 사용할 수도 있습니다.

참고로 peerJS는 → WebRTC의 한 부분인 RTCPeerConnection의 wrapper 라고 하네요

⇒ 

N:N webRTC 프로덕션은 mesh 방식을 사용하지 않고, SFU를 사용한다는 멘토링을 받았습니다.

3,4명만 되도 불안하다는 조금 옛날 자료들을 봤는데, 요즘은 어떨지 모르겠네요 ! 

마침 부스트타운 때 webRTC 구현하신 분 들이 있으니 사용 경험을 듣고 싶습니다.

### SFU
![image](https://user-images.githubusercontent.com/106823684/205202151-1e41c57f-9c00-47a6-bdcd-a112b80b74ad.png)

미디어 서버가 사용자들의 모든 `mediaStream` 을 받고 선별(selective)하여 사용자들에게 전달(forwarding)하는 것입니다. 

 

WebSocket 이랑 뭐가 다른가요 ?

`mediaStream` 을 전달하는게 다릅니다. 또한, mediasoup 라이브러리의 경우에는 내부적으로 `RTCPeerConnection`을 이용한다고 하네요.

WebRTC는 영상 밑 오디오 전달에 적합한 프로토콜로 설계 됐기 때문에, Throughput에서는 큰 차이가 없지만 webRTC를 쓸 때 latency가 개선된다고 하네요.

![image](https://user-images.githubusercontent.com/106823684/205202191-d42be2ef-3781-4742-b9ca-2aff3f1800a0.png)

[[Websocket vs WebRTC for multiple users in same channel?](https://stackoverflow.com/questions/71943205/websocket-vs-webrtc-for-multiple-users-in-same-channel)](https://stackoverflow.com/questions/71943205/websocket-vs-webrtc-for-multiple-users-in-same-channel)

[[WebRTC vs WebSockets Tutorial - Web Real-Time Communication](https://requestum.com/blog/webrtc-vs-websockets/)](https://requestum.com/blog/webrtc-vs-websockets/)

1. SFU 직접 구현해보자 

라이브러리를 학습해서 적용하기도 시간이 부족할 것 같아 기각했습니다.

webRTC 서비스가 사용자 경험이 중요한 서비스인 만큼, 라이브러리를 사용하고 에러처리와 기능 구현에 초점을 맞추기로 했습니다.

1. 그러면 SFU 라이브러리 쓰자

어떤 라이브러리를 쓸 것인가 ?

janus vs mediasoup vs (pion)

![image](https://user-images.githubusercontent.com/106823684/205202230-9781954a-8402-4603-a4bf-5024aab49562.png)

[[The state of WebRTC open source projects](https://bloggeek.me/state-of-webrtc-open-source-projects/)](https://bloggeek.me/state-of-webrtc-open-source-projects/)

선정 당시 Pion은 생각하지 못했고, janus와 mediasoup를 비교를 했었는데요. 

결론적으로 자바스크립트 레퍼런스와 데모가 있고 공식 문서가 어느 정도 잘 돼 있는 mediasoup를 사용하기로 결정했습니다. 

## mediasoup 학습

느낀점: 

레퍼런스가 많지 않다. 

webRTC → P2P mesh 까지는 블로그 글이나 레퍼런스가 어느정도 있는데, 왜 SFU는 없는걸까?

샘플이 있다. 실행해 보자. 와 N:N 잘된다. 코드 이해가 안됨 → 일단 공식문서 보자.

[https://github.com/Dirvann/mediasoup-sfu-webrtc-video-rooms](https://github.com/Dirvann/mediasoup-sfu-webrtc-video-rooms)

공식 문서. 읽고 있지만 어렵네요.

[[mediasoup :: v3](https://mediasoup.org/documentation/v3/)](https://mediasoup.org/documentation/v3/)

유튜브를 보자. 좋은 강의가 있습니다. N:N 코드 구현 기반으로 설명을 해줍니다.

[https://www.youtube.com/watch?v=DOe7GkQgwPo&list=PL_YW-znSZ_dLTN_hcFnVHJP1OxmohuJe7&index=3](https://www.youtube.com/watch?v=DOe7GkQgwPo&list=PL_YW-znSZ_dLTN_hcFnVHJP1OxmohuJe7&index=3)

저는 아직 못봤지만, 팀원들은 도움이 많이 됐다고 하더라고요. 저도 공식문서 읽고 봐야겠습니다.

## 여담

## zoom이 webRTC를 사용하지 않는다는 사실 알고 계셨나요

![image](https://user-images.githubusercontent.com/106823684/205202263-1418a69e-41b0-4c05-8b06-3d509deb0aa2.png)

[[WebRTC Trends for 2022: Proprietary & differentiation are back](https://bloggeek.me/webrtc-trends-for-2022/)](https://bloggeek.me/webrtc-trends-for-2022/)


WebCodec + WebTransport + WebAssembly로 차별화를 둔다고 하네요. 

## 서버비 어떻게 버나요 ?

SFU는 결국 모든 사용자의 `mediaStream` 이 전부 서버를 거칩니다. 그러면 이게 트래픽이 되고 서버가 터질텐데요.

![image](https://user-images.githubusercontent.com/106823684/205202375-11c3afe5-55ab-44dc-afa5-e59a20b16132.png)

CPU도 좋은거 써야 한데요

![ablobblew.gif](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a913b3f4-dbf4-40d3-986b-063a6fd0be85/ablobblew.gif)