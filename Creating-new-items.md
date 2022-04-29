### Creating a new BaseItem
````java
public class Example {

    public BaseItem myFirstItem() {
        BaseItem item = new BaseItem(Material.BLAZE_POWDER);
        item.setDisplayName("super cool item");
        item.setLore("first line", "second line", "thirt line");
        item.setAmount(50);
        item.setUnbreakable(true);
        item.addItemFlags(ItemFlag.values());
        return item;
    }
}
````