### Checking a version

````java
public class Example extends JavaPlugin {

    @Override
    public void onEnable() {
        //First %s needs to be plugin name!
        //Second %s needs to be plugin current version!
        String server = "https://example.com/version.php?plugin=%s&version=%s";

        VersionChecker checker = new VersionChecker(server, this);
        if (checker.isSuccess()) {
            if (checker.hasUpdate()) {
                console.sendMessage("§4["+this.getName()+"] §7New update aviable §c" + checker.getNewVersion() + " §8(§7You are using§8: §c"+checker.getCurrentVersion()+"§8)");
            }
        }
    }
}
````