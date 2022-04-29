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
SimpleText: "&7Simple text";
subconfig:
  field1: "§4subconfig_field1_value"
````

### Then you need to create mappings for your translations
````java
public enum Translations implements TranslationTemplate {
    PREFIX("Prefix_mapping"),
    TEST("Test_mapping"),
    SimpleText,
    sub_field1("subconfig.field1");

    private String path = null;
    Translations() {}
    Translations(String path) {
        this.path = path;
    }
    
    @Override
    public TranslationKey getKey() {
        if (path == null) {
            return TranslationKey.of(this.name());
        }
        return TranslationKey.of(this.path);
    }

}
````

````java

public class Example extends JavaPlugin implements Listener {

  private langManager lang;
  public langManager getLang() {return lang;}

  @Override
  public void onEnable() {
    Optional<Language> language = Language.getFromKey(LanguageKey.of("fi_fi"));
    this.lang = language.map(value -> new LangManager(instance, value)).orElseGet(() -> {
        console.sendMessage("§4["+instance.getName()+"][Lang] §cLanguage file defined in config not found, Using default!");
        return new LangManager(instance, Language.ENGLISH);
    });
  }

  @EventHandler
  public void onJoin(PlayerJoinEvent e) {
    Player p = e.getPlayer();
    lang.send(p, Translations.PREFIX, Translations.TEST); //send multiple lines to player
    p.sendMessage(lang.get(Translations.TEST)); // send single line to player
  }
}
````