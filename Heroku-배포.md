## 하위 디렉토리에 있는 프로젝트 배포
우리 레포지토리의 구조는 루트 디렉토리가 아닌 하위 디렉토리에 서버 프로젝트가 있다.
이 경우, Heroku에 배포를 할 때 추가적인 작업을 해줘야 하는데 이번에는 `git subtree` 기능을 사용했다.

``` bash
git subtree push --prefix server heroku main
```
위처럼 우리의 spring boot 서버가 있는 `server` 디렉토리만 subtree라는 git의 기능을 사용하여 배포할 수 있다.

## 스프링 부트에서 실행할 Profile 선택
``` bash
java -jar -Dspring.profiles.active=prod build/libs/til.jar
```
Spring 및 Spring Boot에서는 Profile을 통해 각각의 실행환경마다 서로 다른 설정을 적용할 수 있다.  
즉, 로컬에서는 Dev 환경으로 디버그 옵션들을 켜놓고, Production 환경에서는 이를 끄는 방식으로 적용할 수 있다.  
프로필 설정은 애플리케이션을 실행할 때 `-Dspring.profiles.active` 옵션을 주어 변경할 수 있다. 위 예시에서는 prod 프로필로 빌드를 진행하였다.

### Heroku에서의 적용
``` bash
web: java -jar -Dspring.profiles.active=prod build/libs/til.jar
```
Heroku에서는 Procfile을 통해 서버를 배포할 때, 실행할 명령을 정해줄 수 있다.  
여기서도 Profile을 prod로 설정해주어 불필요한 디버그 코드를 제거할 수 있다.

## system.properties
``` text
# system.properties
java.runtime.version=11
```
Heroku에서 기본적으로 빌드할 때 사용하는 자바는 1.8 버전이다. 그래서 OpenJDK를 사용한 11버전을 사용할 경우, `system.properties`에 자바 버전을 명시해주어야 한다.

## 참조
[git repository 하위폴더에서 heroku 배포하기](https://intrepidgeeks.com/tutorial/deploy-heroku-from-git-repository-subfolder)  
<https://wonit.tistory.com/501>