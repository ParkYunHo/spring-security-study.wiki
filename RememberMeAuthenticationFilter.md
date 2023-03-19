## RememberMeAuthenticationFilter
![image](https://user-images.githubusercontent.com/12728046/226181626-5cf5792f-2ac6-46d6-9d8e-6ab8b60c67c9.png)

### 3-1. Filter 동작 조건
  1. 인증객체(Authentication)가 null인 경우
   - 인증객체를 Session에 저장할 경우, Request한 세션의 정보가 없을 경우 발생
  2. Form Login 방식으로 “RememberMe” 옵션을 활성화하여, remember-me 쿠키를 발급받은 경우
### 3-2. RememberMeServices
  - 기능들을 추상화한 interface를 의미하며 2가지 구현체를 가진다.
  - TokenBasedRememberMeServices
    - 메모리(ex. session)에 저장한 토큰과 사용자가 Request시 전달받은 토큰(ex. remember-me 토큰)을 비교하여 인증처리
    - 기본적으로 “14일"의 만료기간이 존재함 (“tokenValiditySeconds()”옵션으로 설정 가능)
  - PersistentTokenBasedRememberMeServices
    - 영구적으로 토큰을 저장할 수 있는 Storage(ex. DB)에서 보관하고 있는 토큰과 Request시 전달받은 토큰(ex. remember-me 토큰)을 비교하여 인증처리
### 3-3. Decode Token
  - 토큰이 정상적인 Format을 가지고 있는지 체크
  - 비정상 토큰일 경우 Exception을 발생시킴
