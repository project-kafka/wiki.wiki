## 기능 목록

(카카오톡 클론코딩)
(로그인, 회원가입은 별도로 하지 않는다.)

[진성]
- 개인톡, 단체톡 기능
  - 전송 가능한 목록 : 텍스트, 이미지([TUS: resumable file upload](https://tus.io/))

[준]
- 간단한 송금 기능, 돈 뿌리기, 더치페이

## 하고 싶은 것

- Gradle multi module (필요하면 하고 아님 말고)
- nGrinder, Pinpoint 활용해서 스트레스 테스트
- 테스트 커버리지 90% 이상(jacoco 활용)
- Github actions + AWS 활용해서 CI/CD 파이프라인 구축
- DB 레플리카 (master, slave)
- 여기저기 비동기 처리
- Flyway 적용
- Jasypt로 프로퍼티 암호화
- soft delete 구현할 때 `@Where`과 `@SQLDelete`를 사용하면 깔끔하게 구현 가능합니다. ([링크](https://hello-backend.tistory.com/m/151))

## 컨벤션

- Code convention : https://google.github.io/styleguide/javaguide.html
- Git commit convention : https://gist.github.com/stephenparish/9941e89d80e2bc58a153
