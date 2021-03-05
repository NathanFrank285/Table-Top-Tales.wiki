![image](https://user-images.githubusercontent.com/70776780/110047538-ea586400-7d02-11eb-9fcd-647b3639b281.png)
<img src="https://user-images.githubusercontent.com/70776780/110047538-ea586400-7d02-11eb-9fcd-647b3639b281.png" width="500" height="500" />

```
table Users {
  id integer [pk]
  name string
  username string // unique, allowNull: false
  email string  // unique, allowNull: false
  hashedPassword varbinary // allowNull: false
  avatarUrl string // note: url
  createdAt timestamp
  updatedAt timestamp
}

table Comments {
 id integer [pk]
 body text // allowNull: false
 userId integer // allowNull: false
 storyId integer // allowNull: false
 createdAt timestamp
 updatedAt timestamp
 // filter by created at
}

table Stories {
  id integer [pk]
  title varchar(50) // allowNull: false
  body text // allowNull: false
  picture string // note: url
  userId integer // allowNull: false
  createdAt timestamp
  updatedAt timestamp
}

table Likes {
  id integer [pk]
  userId integer // allowNull: false
  storyId integer // this or commentId null
  commentId integer // this or storyId null
  createdAt timestamp
  updatedAt timestamp
  // create a constraint where either userId or storyId must exist
}
// userid, storyId, commentId

table Follows {
  id integer [pk]
  userId integer // allowNull: false
  followerId integer // allowNull: false, cant = userId
  createdAt timestamp
  updatedAt timestamp
  // set a compositeUnique constraint to avoid having multiple of the same follows
  // userId !== followerId
}



Ref: "Follows"."userId" < "Users"."id"

Ref: "Users"."id" < "Follows"."followerId"



Ref: "Likes"."userId" < "Users"."id"

Ref: "Likes"."storyId" < "Stories"."id"

Ref: "Likes"."commentId" < "Comments"."id"

Ref: "Users"."id" < "Stories"."userId"

Ref: "Users"."id" < "Comments"."userId"

Ref: "Stories"."id" < "Comments"."storyId"
```