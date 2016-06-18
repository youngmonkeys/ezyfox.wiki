```java
context.command(ChangeRoomName.class)
            .name("new name")
            .owner(user) // optional
            .room(room)
            .execute();
```