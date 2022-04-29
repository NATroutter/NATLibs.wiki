###Checking a licence
This Library implements AdvancedLicences you can use that simply by calling
you can find more about AdvancedLicences [here](https://www.spigotmc.org/resources/advancedlicense.20823/)

````java
public class Example extends JavaPlugin {
    @Override
    public void onEnable() {
        if(!new AdvancedLicense("YourLicense", "http://example.com/License/verify.php", this).register()) return;
    }
}
````
If you want simpler way with nicer looking messages you can do it like this

````java
public class Example extends JavaPlugin {
    @Override
    public void onEnable() {
        Licencing licence = new Licencing(this, "http://example.com/License/verify.php", "LICENCE_KEY", "SECURITY_KEY");
        if (!licence.check()) {return;}
    }
}
````