### 🕊️ Branch 전략  

gitFlow 변형방식으로 hotfix, realease 브랜치를 제외하여 개발한다.
1. main 브랜치에서 dev 브랜치를 생성한다.
2. 개발하려는 기능이 있다면 dev 브랜치에서 feature브랜치를 생성한다. 
   -ex : git checkout -b feature/positive-word-suggestion   

3. 개발완료된 기능은 dev 브랜치로 머지한다.
4. 스크럼미팅에서 협의 후, main 브랜치로 머지한다.

----
