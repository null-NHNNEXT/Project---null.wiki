### 필명 등록
 * path ```/api/register (post)```
 * param
```
{ "token" : "token_fromDeviceId", "boardId" : "boardId_fromUser", "penName" : "penName_fromUser" }
```
 * result
```
{ "result" : "success" }
{ "result" : "error", "error" : "duplicated penName" }
{ "result" : "error", "error" : "boardId not found" }
```

### 게시물 목록
 * path ```/api/list/:category[/before/:postId] (get)```
 * param
  - category : all | notice | popular
  - postId : (none) | 1234
 * result
  - postid가 없으면 최근 포스팅 20개
  - postid가 있으면 해당 id 이전 포스팅 20개
```
[
  { "postId" : 1234, "writer" : { "id" : 19480815, "penName" : "안익태" }, "title" : "애국가", "contentsDigest" : "동해물과 백두산이 마르고 닳도록..." },
  ...
]
```

### 글 내용 보기
 * path ```/api/post/:postId (get) ```
 * param
  - postId : 1234


### 글 내용 쓰기
 * path ```/api/post (post) ```
 * param
{ "writerId" : 19480815, "title" : "애국가", "contents" : "동해물과 백두산이 마르고 닳도록", "image" : "true" }

### 글 내용 삭제
 * path ```/api/post/:postId (delete) ```
 * param

### 글 내용 수정
 * path ```/api/post (put) ```
 * param
