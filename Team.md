# Team role & rule
## Team role
* 프론트 : 정현정, 문상현
* 백엔드 : 송현주, 박혜인

## Team rule
 * commit message 규칙 - 영문 작성? 국문 작성?  
-> 국문기본으로 하고 필요시 영문(이슈명이나 에러 발생시)작성
 1. commit 제목 : 이슈번호/:art:(client) or :bulb: (server)/이슈명/commit 제목(완료한 기능에 대해 자세하게)
 2. commit 본문 : 완료한 태스크(완료한 job)/에러발생시 에러에 대해 
-> 제목과 본문사이에 엔터 두 번 
ex)제목 : #1/:art:/issue practice/이슈 연습하기용  
   본문 : job 1 완료/babel에러발생
[[2020.06.13] 더 좋은 커밋 메시지를 남기자](https://helloinyong.tistory.com/277)

* branch 규칙
-> 이슈 기준으로 브랜치 만들기
-> branch 명 : sprint-스프린트번호/issue-이슈번호
ex) sprint-1/issue-1
      - 참고1: https://velog.io/@jinuku/Git-%ED%98%91%EC%97%85-%EA%B0%80%EC%9D%B4%EB%93%9C
      - 참고2: https://hyeran-story.tistory.com/99

* PR 관리
 -> PR 제목 : [Client or Server] / 이슈번호 / 수정 및 추가사항
    PR 본문 : 구현한 기능 / 논의해야할 사항(코드리뷰 때)

* 이슈 관리
### ISSUE
- Group:  `client`, `server`, `sr`
- Type: `bug`, `feature`, `delete` 
- Detail: fix actions from client redux

### TODO
1. [ ] Job1
2. [ ] Job2
3. [ ] Job3

### Estimated time
> Pick one
#### `0.5h`
#### `1h`
#### `1.5h`
#### `2h`
#### `2.5h`
#### `3h`

### Labels
- Estimated time: `E: 1h`
- Group : `client`, `server`
- Sprint: `Sprint__NUMBER__`
- Urgency: `High`, `Middle`, `Low`

* 코딩 스타일
   1.  변수 이름 : Camel-case
   2.  파일, 생성자 이름 : Pascal-case
   3.  디자인 패턴 : MVC 패턴
   4.  lint : eslint
   -> prettier 기준 / formatOnSave : true로 설정하기
   5.  버전관리
    * Node v
    * NPM v
