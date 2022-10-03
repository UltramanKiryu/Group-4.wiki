## **User Class Diagram**
| User |
| --- |
| #name <br> #username <br> #email <br> #password <br> #friends <br> #timeline |
| +getName() <br> +setName() <br> +getUsername() <br> +getEmail() <br> +setEmail() <br> #getPass() <br> +changePass() <br> +getFriends() <br> +addFriend() <br> +removeFriend() <br> +createPost() <br> +editPost() <br> +deletePost() |

| Admin(User) |
| --- |
| #employeeID |
| +getID() |

## **Post Class Diagram**
| Post |
| --- |
| -poster <br> -caption <br> -likes <br> -comments |
| +getCaption() <br> +setCaption() <br> +addLike() <br> +addComment() |