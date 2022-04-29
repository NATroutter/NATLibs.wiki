## SkullCreator

````java
public class Example extends JavaPlugin {

    SkullCreator skullCreator = new SkullCreator();

    //Create skull from player name
    BaseItem item = skullCreator.Create(p.getName());
    
    //Create skull from base64 string
    //you can found different skull from here
    //https://minecraft-heads.com/
    
    BaseItem item = skullCreator.Create("Name", "base64");
}
````