# Git Strategy Wiki

## Git Branch Strategy
![git branch flow](https://user-images.githubusercontent.com/23000498/156876601-e7ca409d-ee09-4e70-8b64-77bd30579301.png)  
백엔드 레포지토리에서 서버랑 데이터쪽이 같이 작업할 것이다.  
그래서 메인브렌치에서 server랑 data 브렌치로 나누어, 개발할 때 서로 영향이 적게 가도록 한다.  

server 브렌치와 data 브렌치에서는 각 기능 개발할 때, 기능의 이름 혹은 이슈의 번호를 딴 feature 브렌치를 따서 작업한다.  
이 역시 개발할 때 서로 불필요한 영향을 적게 받도록 하며, 여러 작업을 동시에 진행할 수 있도록 해준다.

## Git Commit Message Convention
TODO: 이야기 해봐용
[참고글 1](https://medium.com/humanscape-tech/%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9D%B8-commit-message-%EC%9E%91%EC%84%B1%EC%9D%84-%EC%9C%84%ED%95%9C-conventional-commits-ae885898e754)과 [참고글 2](https://webruden.tistory.com/486)  
읽어보시면 좋아요. 다만 정답은 없고, 자기만의 방식이 있는 거니 이런게 있구나 정도로만 생각하시면 돼요. 지금처럼 협업할 때는 하나의 통일된 컨벤션을 따르면 보기좋으니, 얘기해보면 좋을 것 같아요

## Git PR Convention
TODO: PR 관련해서도 이야기 해보죠