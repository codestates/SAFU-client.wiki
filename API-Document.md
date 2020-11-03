### `POST` Post Reviews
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
- 404: Not Found
{"message":"Error"}


***

### `POST` Create Reviews
> client에서 보내는 리뷰 내용을 reviews 테이블에 INSERT한다.

`http://localhost:4000/reviews/create`

📥 Request 
- Form Data Parameters
```
users_id: users_id,
bootcamp_id: data.dataValues.id,
githublink: githublink,
active: true,
price: price,
level: level,
recommend: recommend,
curriculum: curriculum,
comment: comment,
```
📤 Response
- 201:OK 
```
active: true
bootcamp_id: 1
comment: "gg"
createdAt: "2020-11-03T02:48:03.144Z"
curriculum: "불만족"
githublink: "https://github.com/Gracechung-sw"
id: 8
level: "쉬움"
price: "10만원 이하"
recommend: "비추천"
updatedAt: "2020-11-03T02:48:03.144Z"
users_id: 1
```
- 401: 
```
'unvalid name'
```
- 500: Internal Server Error
```
'err'
```

***

### `POST` Create Reviews
> 

`http://localhost:4000/reviews/delete`

📥 Request
- Body Parameter :  
```

```
📤 Response

***

### `PUT` Edit Reviews
> 

`http://localhost:4000/reviews/edit`

📥 Request 

***
### `POST` Signup

`http://localhost:4000/users/signup`

📥 Request
```
comment: comment,
bootcampname: bootcampname,
githublink: githublink,
level: level,
price: price,
curriculum: curriculum,
recommend: recommend,
bootcampname_before: bootcampname_before,
```
📤 Response
- 200: OK
```
{
active: true
bootcamp_id: 1
comment: "gg"
createdAt: "2020-11-03T02:48:03.144Z"
curriculum: "불만족"
githublink: "https://github.com/Gracechung-sw"
id: 8
level: "쉬움"
price: "10만원 이하"
recommend: "비추천"
updatedAt: "2020-11-03T02:48:03.144Z"
users_id: 1
}
```
- 500: Internal Server Error
```
'err'
```

***
### `DELETE` Delete Reviews
> 

`http://localhost:4000/reviews/delete`

📥 Request 
```
```

📤 Response
```
```

***

### `POST` Check UserId
> 

`http://localhost:4000/users/signup/checkId`

📥 Request
```
useremail: e.target.value,
```
📤 Response
- 200:OK
```
 if (users테이블의 email 데이터 !== null) {
          createdAt: "2020-11-02T13:07:51.000Z"
          email: "jhjyj5414@naver.com"
          githubId: "Grace"
          id: 1
          password: "qwerty12345"
          updatedAt: "2020-11-02T13:08:49.000Z"
        } else {
          null
        }
```
- 500: Internal Server Error
```
'err'
```
***
### `POST` Login
>

`http://localhost:4000/users/login`

📥 Request
```
useremail: useremail
password: password
```
📤 Response
- 200: OK
```
{ id: 5 }
```
- 401: Unauthorized
```
'unvalid user'
```
- 500: Internal Server Error
```
'err'
```

***
### `POST` Logout
>

`http://localhost:4000/users/logout`

📥 Request

📤 Response
- 200: OK
```
redirect('/');
```
- 400: Bad Request
```
'you are currently not logined'
```
- 500: Internal Server Error
```
'err'
```

***
### `POST` Find UserId
>

`http://localhost:4000/users/login/findId`

📥 Request
```
githubId: githubId
```
📤 Response
- 200: OK
```
useremail
```
- 400: Bad Request
```
'have to apply github Id'
```
- 500: Internal Server Error
```
'err'
```

***

### `POST` Find UserPw
> 정상 요청이 온 거라면 users 테이블에서 useremail과 githubId에 해당하는 row의 password를 찾아서 useremail주소로 보내준 뒤, 응답을 한다. 

`http://localhost:4000/users/login/findpw`

📥 Request
```
 useremail: useremail,
 githubId: githubId,
```
📤 Response
- 200: OK
```
{ success: true }
```
- 400: Bad Request
```
'informations are not matched or have to sign up '
```
- 500: Internal Server Error
```
'err'
```

***


### `GET` Read Mypage
> 서버에서 세션을 확인해서 그에 맞는 회원의 users 테이블 정보와 그 회원이 작성한 reviews를 응답해준다. 

`http://localhost:4000/users/read`

📥 Request
```
```
📤 Response
- 200: OK
```
if(리뷰를 작성한 적이 있는 유저){
{ [{id: 1, email: "jhjyj5414@naver.com", password: "qwerty12345", githubId: "Grace", createdAt: "2020-11-02T13:07:51.000Z", …}, 
  [
    {active: true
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
      useremail: {email: "jhjyj5414@naver.com"}},
      {...}, {...}
   ]
}
}
else{
 {id: 1, email: "jhjyj5414@naver.com", password: "qwerty12345", githubId: "Grace", createdAt: "2020-11-02T13:07:51.000Z", …}
}

```
- 401: 
```
'unvalid name'
```
- 500: Internal Server Error
```
'err'
```

***
### `PUT` Edit UserInfo
> users 테이블의 email데이터 중 useremail에 해당하는 row의 password, githubId을 수정하고 세션도 삭제하여서 로그인 전으로 돌아가게 한다. 

`http://localhost:4000/users/edit`

📥 Request
```
useremail:useremail,
password: password,
githubId: githubId
```
📤 Response
- 200:OK
```
'정보수정 완료'
```
- 400: Bad Request
```
'you are currently not logined'
```
- 500: Internal Server Error
```
'err'
```

***
### `DELETE` Delete UserInfo
> 세션을 확인한 뒤 그에 해당하는 유저의 데이터를 삭제하고 세션도 삭제하여서 로그인 전으로 돌아가게 한다. 

`http://localhost:4000/users/delete`

📥 Request
```
```
📤 Response
- 200:OK
```
session.destroy()
redirect('/')
```
- 500: Internal Server Error
```
'err'
```


