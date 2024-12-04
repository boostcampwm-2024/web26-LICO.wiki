<img width="544" alt="스크린샷 2024-11-18 오전 3 57 50" src="https://github.com/user-attachments/assets/46173331-3c04-49ee-877d-54cf2edb3a90">

- 새로고침이나 새 창을 열면 메모리에 있던 `access token`이 사라진다.
- 이때 서버에서 401 에러를 응답하고, axios interceptor 설정으로 쿠키에 있던 `refresh token`을 포함하여 자동으로 post 요청을 무한으로 보낸다.
- 근데 새로고침이나 새 창을열면 쿠키에 있던 `refresh token`은 사라지면 안되는데 사라져있다. 
- 프론트엔드에서
    
    
  <img width="288" alt="스크린샷 2024-11-18 오전 4 06 50" src="https://github.com/user-attachments/assets/03f9b0be-2915-4b8a-ba3f-125058627fcc">

    - **`withCredentials: true`** 옵션은 자동으로 쿠키를 요청 헤더에 포함하는 옵션이다.
    
    
    
  <img width="600" alt="스크린샷 2024-11-18 오전 4 07 55" src="https://github.com/user-attachments/assets/f6ded6eb-bb5d-4040-a2e9-73981f5905a7">

    - refresh 요청도 `401` 이면 다시 refresh 시도 → 계속 `401` 나오니까 무한루프
    
    
    
    <img width="843" alt="스크린샷 2024-11-18 오전 4 08 24" src="https://github.com/user-attachments/assets/f6337760-4438-49cf-964d-098a65c0ee42">

    - (수정) refresh 요청 자체가 `401` 이면 재시도하지 않음
    
    → 무한루프되지 않고 refresh token 없으면 login 페이지로 리다이렉트 되도록 함
    
- 일단 무한루프가 발생하지 않도록은 했다. 근데 왜 새로고침하면 쿠키에 있던 `refresh token` 사라짐 ??
- 백엔드에서
    - 새로고침시 refresh 요청 발생
  <img width="357" alt="스크린샷 2024-11-18 오전 4 22 21" src="https://github.com/user-attachments/assets/dea69213-e1ab-4cbc-951a-e15c531caa9d">

    - 여기서 `sameSite: ‘lax’` 는 기본적으로 같은 도메인만 허용
    - GET 요청, Top-level navigation (주소창 직접 입력, 링크 클릭), 안전한 HTTP 메서드(GET, HEAD, OPTIONS, TRACE) 허용
        
        → 근데 refresh 요청은 POST라서 토큰 전송하지 않음
        
        → 다음 새로고침 시 쿠키가 전송되지 않음
        
    - 따라서 `sameSite: ‘none’` 으로 바꾸면 되지 않을까?
    - + `secure: true`
    - + `httpOnly: true`
    - 로그인 콜백시 쿠키 설정이랑 새로고침시 쿠키 설정이랑도 달라서 이거도 맞춰주자

  <img width="461" alt="스크린샷 2024-11-18 오전 4 19 57" src="https://github.com/user-attachments/assets/184b99b7-685f-4605-8d88-ddb72030b281">
---
## 헷갈리는 CORS/SameSite 등 개념정리
### CORS (Cross-Origin Resource Sharing)

- `CORS`란 `교차 출처 리소스 공유`
- 다음중 하나라도 다른 경우
    - 프로토콜 (http vs https)
    - 도메인 ([example.com](http://example.com/) vs [api.example.com](http://api.example.com/))
    - 포트번호 (3000 vs 8080)

```
현재 웹페이지: https://frontend.com
API 서버: https://api.backend.com
 
→ 이 경우 도메인이 다르므로 교차 출처 요청
```

### 쿠키 설정 SameSite

- `SameSite`는 `동일한 사이트`를 의미
- 쿠키가 어떤 도메인 간에 전송될 수 있는지를 제어하는 보안 속성
- 크로스 사이트 요청 위조(CSRF) 공격을 방지하는데 도움이 됨
- SameSite 판단 기준 : eTLD: Effective Top Level Domain (유효 최상위 도메인) + 1 이 동일해야함
    
    EX )
    
    ```
    - 일반 도메인: example.com
      • TLD: .com
      • eTLD: .com
      • eTLD+1: example.com
    
    - 서브도메인: blog.example.com
      • TLD: .com
      • eTLD: .com
      • eTLD+1: example.com
    ```
    
    ```
    - 영국 도메인: example.co.uk
      • TLD: .uk
      • eTLD: .co.uk  (※ 여기가 중요!)
      • eTLD+1: example.co.uk
    
    - 일본 도메인: example.co.jp
      • TLD: .jp
      • eTLD: .co.jp
      • eTLD+1: example.co.jp
    
    - Github Pages: username.github.io
      • TLD: .io
      • eTLD: github.io  (※ 여기가 중요!)
      • eTLD+1: username.github.io
    ```
    
    ```
    1) 같은 사이트로 판단:
       - app.example.co.uk ↔ api.example.co.uk
       - shop.example.co.jp ↔ blog.example.co.jp
       (eTLD+1이 동일)
    
    2) 다른 사이트로 판단:
       - app.example.co.uk ↔ app.different.co.uk
       - myapp.github.io ↔ otherapp.github.io
       (eTLD+1이 다름)
    ```
    

### CSRF

사이트간 요청 위조.

- 정상적인 상황 :

```
1. 사용자가 은행 사이트에 로그인
2. 은행은 사용자 인증용 쿠키를 브라우저에 저장
3. 이후 사용자가 계좌이체 등의 작업을 할 때 이 쿠키를 통해 인증
```

- CSRF 공격 상황 :

```
1. 사용자가 은행 사이트에 로그인되어 있는 상태
2. 해커가 보낸 이메일의 링크를 클릭하거나 악성 사이트 방문
3. 악성 사이트에 다음과 같은 코드가 숨겨져 있음:
   <form action="https://bank.com/transfer" method="POST" hidden>
     <input type="text" name="to" value="해커계좌" />
     <input type="text" name="amount" value="1000000" />
   </form>
   <script>document.forms[0].submit()</script>
4. 사용자 모르게 자동으로 해커 계좌로 송금 요청이 발생
5. 브라우저는 bank.com에 대한 쿠키를 자동으로 전송
```

### SameSite 옵션

1. **Strict**
    - 가장 엄격한 설정
    - 오직 같은 도메인의 요청에만 쿠키를 전송
    - 높은 보안이 필요한 경우 - 온라인 뱅킹, 결제
2. **Lax (기본값)**
    - 약간 느슨한 설정
    - 같은 도메인 + TOP LEVEL 네비게이션(링크 클릭 등)에서 쿠키 전송 허용
    - GET 요청에만 쿠키 전송
    - 일반적입 웹사이트
3. **None**
    - 가장 느슨한 설정
    - 모든 교차 출처 요청에 쿠키 전송 허용
    - 반드시 Secure 속성과 함께 사용해야 함 (HTTPS 필수)
    - 임베디드 컨텐츠
    - 써드파티 API 통