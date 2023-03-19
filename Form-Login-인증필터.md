## 1. Form Login 인증필터
![image](https://user-images.githubusercontent.com/12728046/226181290-c222b805-8483-4ce9-b39a-b006b07cb5ca.png)

### 1-1. AuthenticationManager 
- 로그인 과정에서 로그인 완료시 “Authentication” 객체가 생성되고 username, password 정보가 저장됨
- AuthenticationManager는 다수의 “AuthenticationProvider”를 가지며 관련한 인증처리를 Provider들에게 위임함
- 인증실패시 “AuthenticationException”을 발생시키며, 해당 Exception은 “UsernamePasswordAuthenticationFilter”에서 throw
    받아 처리함.
### 1-2. AuthenticationProvider
- 인증성공시 Authentication객체(인증객체)에 사용자정보(User + Authorities)를 저장함.
- 사용자 정보를 저장한 인증객체를 AuthenticationManager에게 리턴함
### 1-3. 설명
- 이미지에서 AuthenticationManager까지 도달하기 이전은 인증처리전, 이후는 인증처리후의 프로세스를 나타낸다.
- 인증이 완료되었을 경우, 인증객체를 SecurityContext에 저장하며, 이는 다시 SecurityContextHolder에 저장하여 관리한다.