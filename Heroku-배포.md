## 하위 디렉토리에 있는 프로젝트 배포
우리 레포지토리의 구조는 루트 디렉토리가 아닌 하위 디렉토리에 서버 프로젝트가 있다.
이 경우, Heroku에 배포를 할 때 추가적인 작업을 해줘야 하는데 이번에는 `git subtree` 기능을 사용했다.

``` bash
git subtree push --prefix server heroku main
```
위처럼 우리의 spring boot 서버가 있는 `server` 디렉토리만 subtree라는 git의 기능을 사용하여 배포할 수 있다.

## 참조
[git repository 하위폴더에서 heroku 배포하기](https://intrepidgeeks.com/tutorial/deploy-heroku-from-git-repository-subfolder)