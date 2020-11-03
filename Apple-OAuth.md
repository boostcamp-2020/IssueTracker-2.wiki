> 2020.10.31 토요일
#### Apple에서 로그인에 제공해 주는 UI와 기능들이 존재
- `AuthenticationServices`
    1. `Project Target` -> `Signing & Capabilities` -> `+ Capability` click -> `Sign in with Apple` 추가
    2. Button 생성
        ```swift
        lazy var signInButton: ASAuthorizationAppleIDButton = {
          let button = ASAuthorizationAppleIDButton()
          return button
        }()
        ```
    3. Button에 Action을 추가
        ```swift
        //MARK:- configureSignInButton()
        signInButton.addTarget(self, action: #selector(signUpButtonTouched), for: .touchUpInside)
        
        @objc private func signUpButtonTouched() {
          let appleIDProvider = ASAuthorizationAppleIDProvider()
          let request = appleIDProvider.createRequest()
          request.requestedScopes = [.fullName, .email]
    
          let authorizationController = ASAuthorizationController(authorizationRequests: [request])
          authorizationController.delegate = self
          authorizationController.presentationContextProvider = self
          authorizationController.performRequests()
        }
        ```
    4. `ASAuthorizationControllerDelegate` 설정
        - `didCompleteWithAuthorization`: 성공했을 경우
            - `authorization`를 통해 사용자의 정보를 받아올 수 있다.
            ```swift
            if let appleIDToken = authorization.credential as? ASAuthorizationAppleIDCredential {
              ... 생략 ...
            }
            ```
        - `didCompleteWithError`: 실패했을 경우

        <br>

        > **주의사항
        > 처음 로그인 시에만 fullName, email 변수를 받아올 수 있고 이 후 로그인 시에는 nil값을 받아오기 때문에 처음 로그인 할 경우 fullName, email 값을 따로 저장해 두어야 한다. keychain에 저장하라고 하는데 정확히는 모르겠다...
        
    5. `ASAuthorizationControllerPresentationContextProviding` 설정
        - `presentationAnchor()` : 로그인 뷰를 띄우는 곳을 설정?
        ```swift
        func presentationAnchor(for controller: ASAuthorizationController) -> ASPresentationAnchor {
          guard let window = view.window else { return ASPresentationAnchor() }
          return window
        }
        ```
  - reference
    - [HIG](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple/overview/buttons/)
    - [Tutorial](https://sarunw.com/posts/sign-in-with-apple-1/)

<br>