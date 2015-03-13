### 필명 등록
 * path ```/api/register (post)```
 * param
```
{ "writerId" : "writerId_fromDeviceId", "boardId" : "boardId_fromUser", "penName" : "penName_fromUser" }
```
 * result
```
{ "result" : "success" }
{ "result" : "error", "error" : "duplicated penName" }
{ "result" : "error", "error" : "boardId not found" }
```

### 게시물 목록
 * path ```/api/list/:boardId/:category[/before/:postId] (get)```
 * param
  - category : all | notice | popular
  - boardId : 12
  - postId : (none) | 1234
 * result
  - postid가 없으면 최근 포스팅 20개
  - postid가 있으면 해당 id 이전 포스팅 20개
```
[
  { "postId" : 1234, "writer" : { "id" : 19480815, "penName" : "안익태" }, "time" : 1426237134, "title" : "애국가", "contentsDigest" : "동해물과 백두산이 마르고 닳도록..." },
  ...
]
```

### 글 내용 보기
 * path ```/api/post/:postId (get) ```
 * param
  - postId : 1234
```
{ "postId" : 1234, "writer" : { "id" : 19480815, "penName" : "안익태" }, "time" : 1426237134, "title" : "애국가", "contents" : "동해물과 백두산이 마르고 닳도록 하느님이 보우하사 우리나라 만세" }
```

### 새 글 쓰기
 * path ```/api/post (post) ```
 * param
```
{ "boardId" : 12, "writerId" : 19480815, "title" : "애국가", "contents" : "동해물과 백두산이 마르고 닳도록", "image" : "true" }
```
 * result
```
{ "result" : "success", "postId" : 1234 }
{ "result" : "error", "error" : "boardId not found" }
```

### 글 내용 삭제
 * path ```/api/post/:postId (delete) ```
 * param
  - postId : 1234
 * result
```
{ "result" : "success" }
{ "result" : "error", "error" : "postId not found" }
```

### 글 내용 수정
 * path ```/api/post (put) ```
 * param
```
{ "postId" : 1234, "title" : "애국가", "contents" : "동해물과 백두산이 마르고 닳도록", "image" : "true" }
```
 * result
```
{ "result" : "success" }
{ "result" : "error", "error" : "postId not found" }
```

### 댓글 보기
 * path ```/api/comment/:postId[/before/:commentId] (get) ```
 * param
  - postId : 1234
 * result
```
[
  { "commentId" : 123456, "writer" : { "id" : 19480815, "penName" : "안익태" }, "time" : 1426237134, "contents" : "무궁화 삼천리 화려강산 대한사람 대한으로 길이 보전하세" },
  ...
]
```

### 댓글 쓰기
 * path ```/api/comment (post) ```
 * param
```
{ "postId" : 1234, "writer" : { "id" : 19480815, "penName" : "안익태" }, "time" : 1426237134, "contents" : "무궁화 삼천리 화려강산 대한사람 대한으로 길이 보전하세" },
  ...
```
 * result
```
{ "result" : "success" }
{ "result" : "error", "error" : "postId not found" }
```

### 댓글 삭제
 * path ```/api/comment/:commentId (delete) ```
 * param
  - commentId : 123456
 * result
```
{ "result" : "success" }
{ "result" : "error", "error" : "commentId not found" }
```
