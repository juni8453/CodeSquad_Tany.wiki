### Git을 위한 ***Page*** 
- 사용 중 특이점 있다면 바로 기록 예정

>#### New Repository 생성
- 새로 Reprsitory를 생성하고 clone을 위해 주소를 복사한다.
- ***$ git clone 명령어*** 로 원하는 로컬 저장소 위치에 Repository를 clone 한다.
  - 이렇게 clone 했을 때 .git 파일이 생성되었기 때문에 따로 $ git init 명령어로 생성할 필요는 없다 !

---

>#### 원격 저장소 연결
- ***$ git remote -v 명령어*** 로 원격 저장소와 연결되어 있는지 확인한다.
- 저장소가 연결되있지 않다면, ***$ git remote add origin(원격 저장소 별명) https://github.com/juni8453/gitTest.git (Repository 주소)***
- ***$ git branch 명령어*** 로 브랜치 이름을 확인할 수 있고, ***$ git branch -M main 명령어*** 로 Master branch 를 Main branch 로 이름을 바꿀 수 있다 !
  - commit 이후에 바꾸자 ~

---

>#### Commit 전 Add 하기
- 파일을 수정하고 ***$ git status 명령어*** 로 수정된 파일을 확인한다.
- 이후 ***$ git add 명령어*** 로 commit 하고 싶은 파일을 add 해준다.

---

>#### Add 후 Commit 하기
- ***$ git commit 명령어*** 로 commit 메세지를 작성한다.
- ***$ git commit -m (message) 명령어*** 로 다이렉트로 commit 메세지를 작성할 수 있다.

---

>#### 연결시켜 둔 원격 저장소로 Push 하기
- 지금까지 한 add와 commit은 모두 내 컴퓨터(로컬 저장소)에서 이루어진 활동이다 !
- ***$ git push -u origin main 명령어*** 로 push 하면 끝.
- 이후 Github Repository에서 Commit 한 파일들을 확인 할 수 있다.

---

>#### git status 에 deleted 된 파일들 한번에 지우고 반영하기
- ***prompt> git add -u***    --> -u 옵션의 의미는 update tracked files
- ***prompt> git commit -m "Message"***
- ***prompt> git push***
  - 이렇게 하면, 한 번에 삭제된 모든 파일을 스테이징에 올리고 저장소에 반영할 수 있다!