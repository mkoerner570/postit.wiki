![](https://i.imgur.com/1akhdo7.png)


# Code for Schema
```
table users{
  id integer
  username string
  password string
}

table subreddit{
  id integer
  name string
}

table posts{
  id integer
  user_id integer
  sub_id integer
  title string
  body text
  likes integer
}

table comments{
  id integer
  post_id integer
  user_id integer
  body text
  likes integer
}

Ref: "posts"."user_id" < "users"."id"

Ref: "posts"."sub_id" < "subreddit"."id"

Ref: "comments"."post_id" < "posts"."id"

Ref: "comments"."user_id" < "users"."id"
```