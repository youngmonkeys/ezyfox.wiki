```java
context.command(CreateNPC.class)
            .forceLogin(false) // optional, default false
            .username("npc")
            .zone(zone)
            .execute();
```