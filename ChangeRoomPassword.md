```java
context.command(ChangeRoomPassword.class)
            .password("new pass")
            .owner(user) // optional
            .room(room)
            .execute();
```