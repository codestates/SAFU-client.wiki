### `POST` POST reviews
> client에서 요청하는 bootcampList의 bootcamp_id에 해당하는 리뷰 중 active:true인 리뷰들을 보내준다. 
> sesssion을 확인하여 로그인 한 유저는 {isLogin:true} 정보를 함께 보내준다. 

`http://localhost:4000/reviews` 

📥 Request 
- Body Parameter :  bootcampList 
```
0: {label: "Code States", bootcamp_id: 1, value: 1}
1: {label: "Fast Campus", bootcamp_id: 2, value: 2}
2: {label: "Wecode", bootcamp_id: 3, value: 3}
3: {label: "Vanilla Coding", bootcamp_id: 4, value: 4}
4: {label: "Sparta Codingclub", bootcamp_id: 5, value: 5}
5: {label: "Dream Coding", bootcamp_id: 6, value: 6}
6: {label: "Nomad Coders", bootcamp_id: 7, value: 7}
7: {label: "Code Lion", bootcamp_id: 8, value: 8}
```
📤 Response
- 200:OK
```
if (!req.session.userid) {
   [{active: true
      bootcamp_id: 1
      bootcampname: {name: "Code States"}
      comment: "진짜 백지부터 프로젝트를 진행 할 수 있는게 좋다. "
      createdAt: "2020-11-03T00:33:20.000Z"
      curriculum: "만족"
      githublink: "https://github.com/Gracechung-sw"
      id: 4
      level: "어려움"
      price: "100만원 이상"
      recommend: "추천"
      updatedAt: "2020-11-03T00:33:20.000Z"
      useremail: {email: "jhjyj5414@naver.com"}},{...}, {...}
   ]}
else{
   [{active: true
      bootcamp_id: 1
      bootcampname: {name: "Code States"}
      comment: "진짜 백지부터 프로젝트를 진행 할 수 있는게 좋다. "
      createdAt: "2020-11-03T00:33:20.000Z"
      curriculum: "만족"
      githublink: "https://github.com/Gracechung-sw"
      id: 4
      level: "어려움"
      price: "100만원 이상"
      recommend: "추천"
      updatedAt: "2020-11-03T00:33:20.000Z"
      useremail: {email: "jhjyj5414@naver.com"}},{...}, {...}
   ], {isLogin:true}
}

```
