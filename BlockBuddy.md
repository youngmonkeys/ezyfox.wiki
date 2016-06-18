```java
context.command(BlockBuddy.class)
            .blocked(true) // optional, default true
            .buddy("buddy") // name of buddy (user name)
            .owner(user)
            .fireClientEvent(true) //optional, default true
            .fireServerEvent(true) //optional, default true
            .execute();
```