![image](https://user-images.githubusercontent.com/70776780/110047538-ea586400-7d02-11eb-9fcd-647b3639b281.png)

table Users {<br />
 > id integer [pk]<br />
 > name string<br />
 > username string // unique, allowNull: false<br />
 > email string  // unique, allowNull: false<br />
 > hashedPassword varbinary // allowNull: false<br />
 > avatarUrl string // note: url<br />
 > createdAt timestamp<br />
 > updatedAt timestamp<br />
}<br />
<br />   
table Comments {<br />
 > `id integer [pk]<br />
 > body text // allowNull: false<br />
 > userId integer // allowNull: false<br />
 > storyId integer // allowNull: false<br />
 > createdAt timestamp<br />
 > updatedAt timestamp<br />
 > // filter by created at<br />
}<br />
<br />
table Stories {<br />
  > id integer [pk]<br />
  > title varchar(50) // allowNull: false<br />
  > body text // allowNull: false<br />
  > picture string // note: url<br />
  > userId integer // allowNull: false<br />
  > createdAt timestamp<br />
  > updatedAt timestamp<br />
}<br />

table Likes {<br />
  > id integer [pk]<br />
  > userId integer // allowNull: false<br />
  > storyId integer // this or commentId null<br />
  > commentId integer // this or storyId null<br />
  > createdAt timestamp<br />
  > updatedAt timestamp<br />
  > // create a constraint where either userId or storyId must exist<br />
}
> // userid, storyId, commentId<br />
<br />
table Follows {<br />
  > id integer [pk]<br />
  > userId integer // allowNull: false<br />
  > followerId integer // allowNull: false, cant = userId<br />
  > createdAt timestamp<br />
  > updatedAt timestamp<br />
  > // set a compositeUnique constraint to avoid having multiple of the same follows<br />
  > // userId !== followerId<br />
}<br />



Ref: "Follows"."userId" < "Users"."id"

Ref: "Users"."id" < "Follows"."followerId"



Ref: "Likes"."userId" < "Users"."id"

Ref: "Likes"."storyId" < "Stories"."id"

Ref: "Likes"."commentId" < "Comments"."id"

Ref: "Users"."id" < "Stories"."userId"

Ref: "Users"."id" < "Comments"."userId"

Ref: "Stories"."id" < "Comments"."storyId"