[@민호님](https://github.com/PyoungMinho) 님께서 JWT + OAuth2 로그인 기능을 구현 하신 다음 테스트 코드까지 작성해주셨길래 리뷰를 위해 로컬에서 실행하던 도중 다음과 같은 에러가 발생했다.

## 😱 문제 상황
```shell
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'jwtProvider': Injection of autowired dependencies failed
생략...
Caused by: org.springframework.util.PlaceholderResolutionException: Could not resolve placeholder 'JWT_SECRET' in value "${JWT_SECRET}"
```

이는 ``jwtProvider`` 빈을 주입하는 데 실패했으며, 그 이유는 ``@Value("${JWT_SECRET}")`` 로 환경변수 값을 주입받으려 했지만 해당 키를 찾지 못했다는 의미였다.

### jwtProvider.java
<img src="https://github.com/user-attachments/assets/d6fca106-325f-47fa-ac07-c74959804802" style="margin:0;width:50%;">

우리 프로젝트는 민감한 정보들의 경우 ``.env`` 파일을 프로젝트 루트 경로에 넣어놓고 거기서 환경변수들을 관리하고있다. 물론 깃허브에 안올라가게 ``gitignore`` 
 에도 등록을 해놓았다. JWT_SECRET 의 경우  굉장히 민감한 정보이므로 마찬가지로 ``.env`` 에서 관리를 하고 있었다. 

### .env
<img src="https://github.com/user-attachments/assets/c9511abe-d141-474d-9eca-36b6d6f1f9c3" style="margin:0;width:50%;">

## 🧐 원인 분석

실제 ``main`` 패키지 안에 코드는 잘 동작이 되는데, ``test`` 코드만 실패가 나는 점이 의심스러웠다. 아니나 다를 까 역시 ``.env`` 를 

