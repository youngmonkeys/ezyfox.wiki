```java
import com.tvd12.ezyfox.core.annotation.RequestParam;
import com.tvd12.ezyfox.core.annotation.ResponseParam;
import com.tvd12.ezyfox.core.annotation.ServerEventHandler;
import com.tvd12.ezyfox.core.command.Log;
import com.tvd12.ezyfox.core.config.ServerEvent;
import com.tvd12.ezyfox.core.content.AppContext;

import lombok.Data;

/**
 * @author tavandung12
 *
 */
@Data
@ServerEventHandler(event = ServerEvent.USER_LOGIN)
public class UserLoginHandler {

    @RequestParam("1")
    private String version; // for example
    
    public void handle(AppContext context, String username, String password) throws Exception {
        // your business
        // throw new com.tvd12.ezyfox.core.exception.BadRequestException.BadRequestException() to reject this login transaction

    }
    
}
```