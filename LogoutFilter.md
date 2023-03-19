## LogoutFilter
![image](https://user-images.githubusercontent.com/12728046/226181585-74a55ee7-b957-49cc-87df-4ab9daff1239.png)

### 2-1. SecurityContextLogoutHandler
  - 세션무효화: 세션에 인증정보를 저장하고 있으므로 사용자 세션을 무효화시킨다.
  - 쿠키삭제: 사용자정보를 기억하는 remember-me 등의 쿠키를 삭제함으로써 쿠키를 통한 로그인이 불가하도록 한다.
  - 인증객체 초기화: 인증객체를 저장하고 있는 SecurityContextHolder를 초기화함으로써 인증객체정보를 삭제한다.
