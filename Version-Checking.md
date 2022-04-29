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

server needs to at least respond this json like this
````json
{
   "success": true,
   "update": false,
   "error": "none",
   "version": "1.0.0",
   "updateURL": "your update url"
}
````
This is a example php script what what u could use!
````php
<?php
header('Content-Type: application/json; charset=utf-8');

$plugins = array(
	"YourPlugin" => "1.0.0",
	"YourSecondPlugin" => "1.0.1"
);

$data = [];

$data["success"] = false;
$data["update"] = false;
$data["error"] = "none";
$data["version"] = "none";
$data["updateURL"] = "https://plugins.nat.gg/plugin/";

if (!isset($_GET['plugin'])) {
	$data["success"] = false;
	$data["error"] = "Invalid plugin argument!";
	$data["version"] = "error";
	echo json_encode($data);
	return;
}
if (!isset($_GET['version'])) {
	$data["success"] = false;
	$data["error"] = "Invalid version argument!";
	$data["version"] = "error";
	echo json_encode($data);
	return;
}
$plugin = htmlspecialchars(strip_tags(trim($_GET['plugin'])));
$version = htmlspecialchars(strip_tags(trim($_GET['version'])));

if (isset($plugin) && strlen($plugin) > 0) {
	if (isset($version) && strlen($version) > 0) {

		$data["success"] = true;
		$data["version"] = "none";

		foreach ($plugins as $key => $value) {
			if (strtolower($key) == strtolower($plugin)) {
				$data["version"] = $value;
				if ($value != $version) {
					$data["update"] = true;
					$data["updateURL"] = $data["updateURL"] . $key . "/";
				}
				echo json_encode($data);
				return;
			}
		}
	} else {
		$data["success"] = false;
		$data["error"] = "Invalid version!";
		$data["version"] = "error";
		echo json_encode($data);
		return;
	}
} else {
	$data["success"] = false;
	$data["error"] = "Invalid plugin!";
	$data["version"] = "error";
	echo json_encode($data);
	return;
}
````