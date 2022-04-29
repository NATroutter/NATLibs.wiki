## MojangAPI

````java
import java.util.UUID;

public class Example extends JavaPlugin {

    MojangAPI api = new MojangAPI(this);

    //get player name from uniqueid
    String name = api.getName(p.getUniqueId());

    //get player uuid from name
    UUID uuid = api.getUUID(p.getName());


}
````
