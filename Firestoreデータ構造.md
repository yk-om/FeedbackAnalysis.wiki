-------------------------------------------
```
User
|
|
accessTokenに対して複数
|
|
User: { 
    accessToken (ユーザーのプロフィールに行くため)
    Image
    Name
    Content
    Birth
    Resistance
    headerImage
    Follow
    Follower
    created_at
}
|
|
Goals
|
|
documentId
|
|
Time(created_atで十分？)
ジャンル
新しく始めたこと 
目標: {
    期待する成果1
    期限1
    期待する成果2
    期限2
    期待する成果3
    期限3
}
達成フラグ
下書きフラグ
// 強み項目識別documentRef(目標を投稿したタイミングで空の強み記入データを作成する)(タイムラインで達成した目標をタップし、その目標から強みに行ける)  ?? 強みは一つのデータとして蓄積すべき？
postImage: {
    Image1:
    Image2:
    Image3:
    Image4:
}
LikeCount
CommentedCount
created_at
|
|
Comment *要検討
|
|
Reply *要検討
```
------------------------------------------------
CloudFunctionによる冗長化(タイムラインとして特定のユーザーの目標を全件取得するため)
```
Goals
|
|
userRef
Time(created_atで十分？)
ジャンル
新しく始めたこと 
目標: {
    期待する成果1
    期限1
    期待する成果2
    期限2
    期待する成果3
    期限3
}
達成フラグ
下書きフラグ
// 強み項目識別documentRef(目標を投稿したタイミングで空の強み記入データを作成する)(タイムラインで達成した目標をタップし、その目標から強みに行ける)  ?? 強みは一つのデータとして蓄積すべき？
postImage: {
    Image1:
    Image2:
    Image3:
    Image4:
}
LikeCount
CommentedCount
created_at
|
|
Comment *要検討
|
|
Reply *要検討
```
-------------------------------------------

考えるべきデータ構造
- [ ] Follow
- [ ] Follower
- [ ] Cant
- [ ] StrongPoint

-------------------------------------------

--------------------------------------------
```
Firestore-root
   |
   --- User (collection)
   |     |
   |     --- uid (documents)
   |          |
   |          --- name: "User Name"
   |          |
   |          --- email: "email@email.com"
   |
   --- Following (collection)
   |      |
   |      --- uid (document)
   |           |
   |           --- userFollowing (collection)
   |                 |
   |                 --- uid (documents)
   |                 |
   |                 --- uid (documents)
   |
   ---Goals (collection)
         |
         --- uid (documents)
              |
              --- userPosts (collection)
                    |
                    --- postId (documents)
                    |     |
                    |     --- title: "Post Title"
                    |     |
                    |     --- date: September 03, 2018 at 6:16:58 PM UTC+3
                    |
                    --- postId (documents)
                          |
                          --- title: "Post Title"
                          |
                          --- date: September 03, 2018 at 6:16:58 PM UTC+3
```
--------------------------------------------