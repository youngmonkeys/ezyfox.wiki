```java
context.command(AddBuddy.class)
            .buddy("my_buddy_name")
            .owner(user)
            .temp(false)
            .zone(zone)
            .execute();
```