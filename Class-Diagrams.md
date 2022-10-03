## **User Class Diagram**
| User |
| --- |
| #name : String <br> #username : String <br> #email : String <br> #password : String <br> #friends : User*[] <br> #timeline : Post[] |
| +getName() : String <br> +setName(String) : void <br> +getUsername() : String <br> +getEmail() : String <br> +setEmail(String) : void <br> #getPass() : void <br> +changePass(String) : void <br> +getFriends() : User*[] <br> +addFriend(User*) : void <br> +removeFriend(User*) : void <br> +createPost(String) <br> +editPost(Post) : void <br> +deletePost(Post) : void |

| Admin(User) |
| --- |
| #employeeID : String |
| +getID() : String |

## **Post Class Diagram**
| Post |
| --- |
| -poster : User* <br> -caption : String <br> -likes : User*[] <br> -comments : Post*[] |
| +getCaption() : String <br> +setCaption(String) : void <br> +addLike(User*) : void <br> +addComment(Post*) : void |