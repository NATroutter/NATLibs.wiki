## Common Utilities

````java
import net.natroutter.natlibs.objects.BaseItem;
import net.natroutter.natlibs.utilities.Utilities;
import org.bukkit.Location;
import org.bukkit.Material;
import org.bukkit.World;

public class Example extends JavaPlugin {

    Utilities utils = new Utilities(this);

    //Format currency wihout symbol;
    String currency = utils.CurrencyFormat(1000000.00);

    //make item glowing (like enchantment)
    public void glint(boolean state) {
        BaseItem item = new BaseItem(Material.IRON_INGOT);
        utils.glint(item, state);
    }

    //Translates player pitch to picht that can be used in playSound
    float SoundPitch = utils.pitchToFloat(player);

    //Convert Location to displayable string
    String loc = utils.locString(player.getLocation());

    //Checks if integer is between two numbers in this case if 3 is between 0 and 100
    boolean isBetween = utils.isBetween(3, 0, 100);

    //Parse player speed integers to useable floats
    float fly_speed = utils.parseSpeed(10, true); // flying speed!
    float Walk_speed = utils.parseSpeed(10, true); // walking speed!
    
    //gets player distance to ground
    int distance = utils.distanceToGround(player.getLocation());
    
    //Serialize location to saveable format
    //The last paramer is character what separates different values u suggest using ^
    String saveThis = utils.serializeLocation(player.getLocation(), '^');
    
    //Saved string location to useable location
    Location loc = utils.deserializeLocation(saveThis, '^');
    
    //Get blocks in radius
    //This example gets a 10 blocks around player
    public void action() {
        for (Block block : utils.getBlocks(p.getLocation(), 10)) {
            
        }
    }
    
    //Check if location is between two locations
    Location loc1 = new Location(p.getLocation.getWorl(), 0, 0, 0);
    Location loc2 = new Location(p.getLocation.getWorl(), 10, 10, 10);
    boolean isInside = utils.inRegion(p.getLocation(), loc1, loc2);
}
````