```java
context.command(BanUser.class)
                .byName()
                //.byAddress()
                .duration(3) // 3 minutes
                .delay(3) // 3 second
                .message("hack")
                .user(user)
                .modUser("admin") // optional
                .execute();
```