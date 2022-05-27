## 하위 디렉토리에 있는 프로젝트 배포
우리 레포지토리의 구조는 루트 디렉토리가 아닌 하위 디렉토리에 서버 프로젝트가 있다.
이 경우, Heroku에 배포를 할 때 추가적인 작업을 해줘야 하는데 이번에는 `git subtree` 기능을 사용했다.

``` bash
git subtree push --prefix server heroku main
```
위처럼 우리의 spring boot 서버가 있는 `server` 디렉토리만 subtree라는 git의 기능을 사용하여 배포할 수 있다.

## 스프링 부트에서 실행할 Profile 선택
Spring 및 Spring Boot에서는 Profile을 통해 각각의 실행환경마다 서로 다른 설정을 적용할 수 있다.
즉, 로컬에서는 Dev 환경으로 디버그 옵션들을 켜놓고, Production 환경에서는 이를 끄는 방식으로 적용할 수 있다.

``` bash
web: java -jar -Dspring.profiles.active=prod build/libs/til.jar
```
Heroku에서는 Procfile을 통해 서버를 배포할 때 실행할 명령을 정해줄 수 있다. `-Dspring.profiles.active=prod` 옵션을 주어서 prod 프로필을 적용했다.

## 참조
[git repository 하위폴더에서 heroku 배포하기](https://intrepidgeeks.com/tutorial/deploy-heroku-from-git-repository-subfolder)  
<https://wonit.tistory.com/501>