### Hooking other plugins

````java
public class Hooks {

    private Hook placeholderAPI;
    private VaultHook vault;

    public Hook getPlaceholderAPI() {
        return placeholderAPI;
    }

    public VaultHook getVault() {
        return vault;
    }

    public Example(JavaPlugin pl) {
        HookSettings set = new HookSettings();
        set.setHookedMessage("  §8- §9{plugin} §7Hooked succesfully!");
        set.setHookingFailedMessage("  §8- §9{plugin} §7Failed to hook!");
        set.disableWhenFailed();

        //Hook(JavaPlugin, HookSettings, PluginName, IsSoftDependency)
        placeholderAPI = new Hook(pl, set, "PlaceholderAPI", true);
        vault = new VaultHook(pl, set, "Vault", true);
    }

    public class VaultHook extends Hook {
        private Economy eco;

        public VaultHook(JavaPlugin instance, HookSettings settings, String pluginName, boolean soft) {
            super(instance, settings, pluginName, soft);
            if (super.isHooked()) {
                RegisteredServiceProvider<Economy> ecoProvider = Bukkit.getServicesManager().getRegistration(Economy.class);
                if (ecoProvider != null) {
                    eco = ecoProvider.getProvider();
                }
            }
        }

        public Economy getEconomy() {
            return eco;
        }

        @Override
        public boolean isHooked() {
            return super.isHooked() && eco != null;
        }
    }

}
````

````java
public class Example extends JavaPlugin implements Listener {
    public Hooks hooks;

    @Override
    public void onEnable() {
        hooks = new Hooks(this);
    }

    @EventHandler
    public void onJoin(PlayerJoinEvent e) {
        Player p = e.getPlayer();
        if (hooks.getVault().isHooked()) {
            Economy eco = hooks.getVault().getEconomy();
            p.sendMessage(eco.getBalance(p));
        } else {
            p.sendMessage("vault not hooked!");
        }
    }
}
````