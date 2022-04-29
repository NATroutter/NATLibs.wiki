## Creating language config
First you need to create your language configs in your project resource directory  
your resource folder should look something like this
- Resources:
  - plugin.yml 
  - en_us.yml 
  - fi_fi.yml

### language .yml file content
````yml
Prefix_mapping: "&5English Prefix &8§&> "
Test_mapping: "&7Testing message"
subconfig:
  field1: "§4subconfig_field1_value"
````

### Then you need to create mappings for your translations
````java
public enum Translations implements TranslationTemplate {
    PREFIX("Prefix_mapping"),
    TEST("Test_mapping"),
    sub_field1("subconfig.field1");

    private String path;
    Translations(String path) {
        this.path = path;
    }
    
    @Override
    public TranslationKey getKey() {
        return TranslationKey.of(this.path);
    }

}
````

````java
import net.natroutter.natlibs.NATLibs;
import net.natroutter.natlibs.handlers.LangHandler.language.Language;
import net.natroutter.natlibs.handlers.LangHandler.language.langManager;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;
import org.bukkit.plugin.java.JavaPlugin;

public class Example extends JavaPlugin implements Listener {

  private langManager lang;
  public langManager getLang() {return lang;}

  @Override
  public void onEnable() {
    lang = new langManager(this, Language.getFromKey("en_us"));
  }

  @EventHandler
  public void onJoin(PlayerJoinEvent e) {
    Player p = e.getPlayer();
    lang.send(p, Translations.PREFIX, Translations.TEST); //send multiple lines to player
    p.sendMessage(lang.get(Translations.TEST)); // send single line to player
  }
}
````