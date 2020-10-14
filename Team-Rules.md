---
### Team role 👷‍♂️ 👷‍♀️ 
* **Client** : 정현정, 문상현
* **Server** : 송현주, 박혜인   

---     
   
### Team rules 📝 
#### 1️⃣　Commit Message Rule
1. Title : **#issue number / :art:(client) or :bulb: (server) / 이슈명 / commit 제목(완료한 기능에 대해 자세하게)**   
2. Body : **완료한 job + if 에러 발생 시 에러 내용(없으면 작성하지 않습니다)**   
3. Sample_commit message

    > #1 / :art: / issue practice / 이슈 작성 연습  
    >   
    > job 1 - 이슈 작성 완료  
 
#### 2️⃣　Branch Rule(기존 작성)
1. Branch name : sprint-number/issue-이슈번호
ex) sprint-1/issue-1
      - 참고1: https://velog.io/@jinuku/Git-%ED%98%91%EC%97%85-%EA%B0%80%EC%9D%B4%EB%93%9C
      - 참고2: https://hyeran-story.tistory.com/99

#### 2️⃣　Branch Making Rule(참고자료 반영안)
1. Feature : **feature / #issue number / 내용**　 ➡️　하위에는 픽스 브랜치만 생성 가능
2. Fix : **fix / #issue number / 내용**　 ➡️　버그 수정 후 해당 상위 브랜치에 병합
3. Release : **release / &lt;version number&gt; / 내용**　 ➡️　하위에는 픽스 브랜치만 생성 가능   
    3-1. version number : 1.1.0(releaseNum.featureNum.fixNum)
4. Sample_branch making

    > feature / #1 / 이슈 작성 연습  
    >   
    > fix / #1 / babel 에러 수정
    >   
    > release / <1.1.0> / 연습용 이슈 배포

 
#### 3️⃣　PR Form
1. Title : **[Client or Server] / #issue number / 내용**   
2. Body : **내용 / 논의사항**   
3. Sample_commit message

    > [Client] / #1 / 연습용 이슈 작성  
    >   
    > job 1 - 이슈 작성 완료  


#### 4️⃣　Issue Template
    ### ISSUE
    - Group:  `client`, `server`, `sr`
    - Type: `bug`, `feature`, `delete` 
    - Detail: fix actions from client redux
    
    ### TODO
    1. [ ] Job1
    2. [ ] Job2
    3. [ ] Job3
    
    ### Estimated time
    ###### `0.5h`, `1h`, `1.5h`, `2h`, `2.5h`, `3h`

### 5️⃣　Labels
- Estimated time: `E: 1h`
- Group : `client`, `server`
- Sprint: `Sprint__NUMBER__`
- Urgency: `High`, `Middle`, `Low`

### 6️⃣　Code Style
   1.  변수 이름 : lowerCamelCase
   2.  파일, 생성자 이름 : PascalCase
   3.  디자인 패턴 : MVC 패턴
   4.  lint : eslint
   -> prettier 기준 / formatOnSave : true로 설정하기
   5.  버전관리
    * Node v
    * NPM v
