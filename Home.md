Welcome to the DisplayAPI wiki!

## Adding DisplayAPI to your plugin
Adding the DisplayAPI to a plugin is extremely simple and easy to do. First, you must list DisplayAPI as a dependency in your plugins plugin.yml file like so
```java
depend: [DisplayAPI]
```
Then, to get an instance of the DisplayAPI class, use the following code in your plugins main class
```java
DisplayAPI displayAPI = getServer().getServicesManager().load(DisplayAPI.class)
```
    
Here is an example of how to implement DisplayAPI in a simple plugin
```java
package com.example.plugin;

import java.util.logging.Logger;

import org.bukkit.ChatColor;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

import com.eldoggo.displayapi.DisplayAPI;

public class ExamplePlugin extends JavaPlugin {

	private Logger log;
	private DisplayAPI displayAPI;

	@Override
	public void onDisable() {
	}

	@Override
	public void onEnable() {
		log = this.getLogger();

		if (!setupDisplayAPI()) {
			log.warning("Error loading DisplayAPI");
		}
	}

	private boolean setupDisplayAPI() {
		if (getServer().getPluginManager().getPlugin("DisplayAPI") == null) {
			return false;
		}
		displayAPI = getServer().getServicesManager().load(DisplayAPI.class);

		return displayAPI != null;
	}

	public boolean onCommand(CommandSender sender, Command command, String commandLabel, String[] args) {
		if (!(sender instanceof Player)) {
			log.info("Only players can use this command.");
			return true;
		}

		Player player = (Player) sender;
		if (command.getLabel().equals("example")) {
			//Here is where most of the API stuff comes into play
			displayAPI.sendTitle(player, ChatColor.GOLD + "You ran the example", ChatColor.YELLOW + "Good for you!", 10, 40, 10);
			displayAPI.sendActionMessage(player, ChatColor.BOLD + "This actionbar is cool");
			displayAPI.sendTabHeaderFooter(player, "mc.exampleserver.net\nWelcome " + ChatColor.RED + player.getName(), "Have fun!");
			return true;
			
		} else {
			return false;
		}
	}
}

```