```java
import com.lagente.videopoker.server.GameApplication;
import com.lagente.videopoker.server.VideoPokerUser;
import com.tvd12.ezyfox.core.annotation.ServerEventHandler;
import com.tvd12.ezyfox.core.config.ServerEvent;
import com.tvd12.ezyfox.core.content.AppContext;
import com.tvd12.ezyfox.db.SessionFactoryProvider;

@ServerEventHandler(event = ServerEvent.SERVER_INITIALIZING)
public class ServerInitializingHandler {

    public void handle(AppContext context) {
        // your business
    }
    
}
```