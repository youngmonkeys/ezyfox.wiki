```java
context.command(DisconnectUser.class)
            .user(user)
            .reasonId((byte)1)
            .user(user)
            .execute();
```