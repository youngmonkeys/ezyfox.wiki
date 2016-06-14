```java
import com.lagente.videopoker.server.VideoPokerUser;
import com.tvd12.ezyfox.core.annotation.ServerEventHandler;
import com.tvd12.ezyfox.core.command.Log;
import com.tvd12.ezyfox.core.config.ServerEvent;
import com.tvd12.ezyfox.core.content.AppContext;

@ServerEventHandler(event = ServerEvent.USER_LOGOUT)
public class UserLogoutHandler {

    public void handle(AppContext context, VideoPokerUser user) {
        // String username = (user != null) ? user.getName() : "unknown"; // check null
        // Your business
    }
    
}
```