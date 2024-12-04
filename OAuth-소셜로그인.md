<img width="729" alt="스크린샷 2024-11-13 오전 1 14 17" src="https://github.com/user-attachments/assets/b82ef7dd-bedd-4430-b8b4-4cc4153b3f96">

먼저 용어정리부터 해보자

- Resource Owner : 웹 서비스를 이용하려는 사용자.
- Client : 애플리케이션 서버. `프론트엔드 XXX`
- Authorization Server : 권한을 부여해주는 서버.
    - 사용자는 ID, PW를 넘겨 Authorization Code 발급
    - Client는 Authorization Code를 넘겨 Token 발급
- Resource Server : 사용자의 개인정보를 가지고 있는 회사 서버 (Google, Naver, Github, …)
    - Client는 Token을 이 서버로 넘겨 개인정보를 응답받을수있음
- Access Token : 자원에 대한 접근 권한을 Resource Owner가 인가했음을 나타내는 자격증명
    - 만료기간이 짧음
- Refresh Token : refresh 토큰이 있으면 access 토큰이 만료될 때 access 토큰을 재발급받아 재로그인 할 필요 없게 함
    - 만료기간이 김

![image](https://github.com/user-attachments/assets/a02717d5-ff88-4e61-b2e1-74481c3493da)

그리고 애플리케이션 등록을 해줘야함

이름 지어주고, scope 설정 (이름, 이메일, 프로필사진 등 어떤거 쓸건지)

- homepage url : localhost:3000, [[lico.digital](http://lico.digital/)](http://lico.digital) 등 서비스 url
- callback url, redirect url : 구글, 네이버 등 로그인 창에서 로그인 한 다음에 어디로 리다이렉트 시킬건지? client ↔ resource server 유효성 검사에서 이거 안맞으면 해당 client 아니라고 판단
- client id : 어플리케이션(서비스) 식별하는 id.
- client secret : 이 id에 대한 비밀번호. 노출되면 안됨

그럼 위의 그림 순서대로 따라가보자

1,2는 클라이언트에서 환경변수로 가지고있기때문에 필요없음

3,4. 

<img width="487" alt="스크린샷 2024-11-13 오전 1 26 06" src="https://github.com/user-attachments/assets/c3bb5003-eabe-4a05-9026-36e6c456b837">

사용자가 로그인 버튼을 누르고 로그인 페이지를 요청

<img width="603" alt="스크린샷 2024-11-13 오전 2 16 22" src="https://github.com/user-attachments/assets/d9f2e94e-0cd4-4775-9e51-48fe15c7d94f">

- 여기서 환경변수로 clientId, redirectUrl 받고 scope는 적힌대로 넣어서

<img width="296" alt="스크린샷 2024-11-13 오전 2 16 33" src="https://github.com/user-attachments/assets/1d53bdfa-cce0-45ba-b08a-50f7ff88012c">

- 소셜 로그인 창을 연다
- 사용자가 보낸 clientID, redirectURI 비교해서 이거랑 일치하는 어플리케이션 로그인 창 사용자에게 보여줌

5,6,7. 

ID,PW를 적어서 로그인을 하게 되면 client (다시 말하지만 서버임)가 사용하려는 기능 (scope)에 대해 Resource Owner의 승인을 요청함

(카카오 로그인하면 프로필, 이름, 성별 이런거 동의하냐고 오는 창)

Resource Owner(사용자)가 승인하면 Resource Server에 권한 위임했다는 승인 전달

→ Resource Server는 client id, client secret, redirect url, user id, scope 정보를 가짐

이제 승인되었다고 Authorization code를 Redirection URL을 통해 사용자에게 응답

<img width="445" alt="스크린샷 2024-11-13 오전 2 27 41" src="https://github.com/user-attachments/assets/8b198377-01f1-4c8f-b1c2-b75c246f197d">

→ 이게 authorization code (구글)

8,9,10. 

<img width="459" alt="스크린샷 2024-11-13 오전 2 29 50" src="https://github.com/user-attachments/assets/cd0b95b2-47cb-450b-969e-6e7f69c86538">
<br>
<img width="588" alt="스크린샷 2024-11-13 오전 2 30 01" src="https://github.com/user-attachments/assets/19711a33-d5fc-4a1d-b4ea-f264f2157ec7">

사용자는 다시 받은 code(+state)를 client에게 보냄

다음 client가 resource server에게 직접 url(클라이언트 id, 비번, 인증코드 등..) 을 보냄

그럼 resource server는 client가 전달한 정보들을 비교해서 일치한다면 `Access Token`을 발급하고 필요없어진 Authorization Token은 지움

<img width="477" alt="스크린샷 2024-11-13 오전 2 36 56" src="https://github.com/user-attachments/assets/f8cf07ea-d32c-4789-a893-c7fa4685908b">

그렇게 토큰을 받은 Client는 사용자에게 로그인 완료되었다고 응답하고 클라이언트는 ID나 프로필 정보 등을 사용할 수 있게 됨 → zustand 스토어에 토큰, 유저정보 저장

---

### 토큰 전달방식

1. HTTP 쿠키

```jsx
res.cookie('accessToken', token, {
    httpOnly: true,  
    secure: true,   
    sameSite: 'strict', 
    maxAge: 24 * 60 * 60 * 1000  
});
```

- httpOnly 설정 시 XSS 공격으로부터 안전
- 자동으로 요청에 포함
- CSRF 공격 방지 (sameSite 설정)
- 도메인 제한
1. Authorization 헤더

```jsx
const authMiddleware = (req, res, next) => {
    const authHeader = req.headers.authorization;
    if (!authHeader) return res.status(401).json({ message: '인증 필요' });
    
    const token = authHeader.split(' ')[1];
    next();
};
```

- 도메인 제한 없음
- 모든 요청에 수동으로 헤더 추가 필요
- XSS 취약
1. LocalStorage/SessionStorage
- 사용 편리
- XSS 취약

→ Access 토큰은 Authorization 헤더로 전송, Refresh 토큰은 HTTP Only 쿠키로 관리

- 클라이언트에서 소셜 로그인 요청
- 서버에서 콜백 처리
    - 콜백 URL에서 code, state 추출
    - 액세스 토큰 요청, 사용자 정보 요청
- 인증 토큰 발급
    - JWT 토큰 생성
    - access token은 JSON 응답, refresh token은 쿠키로 설정
---

### 인증방식

<img width="291" alt="스크린샷 2024-12-04 오전 10 32 49" src="https://github.com/user-attachments/assets/c193a4c4-d274-412f-b259-b1ec3e3096b6">

- 기본 설정
    - withCredentials: true - 쿠키 사용 허용
<img width="431" alt="스크린샷 2024-12-04 오전 10 33 02" src="https://github.com/user-attachments/assets/8f76c8fd-03e8-42e1-a162-197e93acd254">

- 토큰 자동 첨부 : 모든 api 요청에 토큰을 첨부하여 인증 확인
<img width="868" alt="스크린샷 2024-12-04 오전 10 33 20" src="https://github.com/user-attachments/assets/aae11692-76d2-4531-ad6e-eccbfcfc560b">

<img width="531" alt="스크린샷 2024-12-04 오전 10 36 38" src="https://github.com/user-attachments/assets/1856bd45-8b43-4548-9292-35baf334fd39">


- 토큰 갱신 : AccessToken이 만료되었을 때 자동으로 새로운 토큰 발급
- 인증 실패 처리 : 자동으로 로그인 페이지로 이동