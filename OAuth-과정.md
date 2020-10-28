<h1>Github OAuth를 위한 두가지 전략</h1>

<h3>front layer에서 react-github-login 라이브러리 사용</h3>

👉 [npm react-github-login](https://www.npmjs.com/package/react-github-login)

<h3>back layer에서 passport-github 라이브러리 사용</h3>

👉 [npm passport-github](https://www.npmjs.com/package/passport-github)
👉 [passport-github](http://www.passportjs.org/packages/passport-github/)

<h3>🧭 OAuth 흐름</h3> 

이 프로젝트에서는 passport-github을 이용하였다. (passport-github2를 써도 무관)

위의 링크를 참고하여 해당 라이브러리를 사용하기 위한 base 코드를 작성한다.

1️⃣ front에서 깃허브 로그인을 위한 버튼 클릭시 서버/auth/github으로 URL변경

2️⃣ Github의 developer settings의 OAuth Apps를 잘 설정하였다면, Github 인증 화면 제공

3️⃣ Github의 ID, Password를 통해 authorization 하면, 등록한 callbackURL로 라우팅

4️⃣ GitHubStrategy에 등록한 callback함수 실행. 이때 cb는 반드시 (error,user)를 명시해서 return 해주어야 한다.

5️⃣ 4번에서 user를 return해 주기 전에 데이터베이스의 user테이블을 통해 없는 user라면 회원가입 처리 후 return 해준다.

6️⃣ /auth/github/callback에서 등록한 콜백함수의 req로 user가 들어오므로, 토큰처리 하여 front로 보내준다.





