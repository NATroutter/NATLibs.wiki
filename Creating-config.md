## Creating config
Create your config class and put your configs inside
````java
public class Config {
    public String field1 = "first_config";
    public int field2 = 420;
    public List<String> fiel1 = Arrays.asList("line1", "line2", "line3");
}
````

Then you can access all your configurations like this
````java
public class Example extends JavaPlugin {

    private Config config;

    public Config getConfig() {
        return config;
    }
    
    public void reload() {
        this.config = new ConfigManager(this).load(Config.class);
    }

    @Override
    public void onEnable() {
        reload();
    }
}
````