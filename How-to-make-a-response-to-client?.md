#Answer

To make a response to client, use command `Response`, example:

```java
context.command(Response.class)
            .command("4")
            .recipient(user)
            .data(game)
            .param("a", "b")
            .execute();
```