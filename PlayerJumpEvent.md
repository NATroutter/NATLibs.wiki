## PlayerJumpEvent
It's not 100% accurate, but I am working on it

````java
public class Example extends JavaPlugin implements Listener {

    @Override
    public void onEnable() {
        PluginManager pm = Bukkit.getPluginManager();
        pm.registerEvents(this, this);
    }

    @EventHandler
    public void playerJump(PlayerJumpEvent e) {
        Player p = e.getPlayer();
    }
}
````