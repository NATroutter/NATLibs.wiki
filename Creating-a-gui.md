### Creating a gui
````java
public class Example {

    public void showGUI(Player player) {
        guiBuilder(p).show(p);
    }

    public GUIWindow guiBuilder(Player p) {
        GUIWindow gui = new GUIWindow("§4My first gui!", GUIWindow.Rows.row6, true);
        gui.setItem(new GUIItem(new BaseItem(Material.BLAZE_POWDER), (e) -> {

            e.getWhoClicked().sendMessage("Clicked!");

        }), GUIWindow.Rows.row1, 1);
    }
}