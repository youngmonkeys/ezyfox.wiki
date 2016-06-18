```java
context.command(ChangeRoomCapacity.class)
            .maxSpectators(3)
            .maxUsers(3)
            .owner(user) // optional
            .room(room)
            .execute();
```