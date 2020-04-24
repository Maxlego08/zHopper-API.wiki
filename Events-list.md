# HopperEvent:

* **HopperCreateEvent** is called when a hopper is created
* **HopperSoftDestroyEvent** is called when a hopper is break by player
* **HopperDestroyEvent** is called when a hopper is destroy by player
* **HopperLinkEvent** is called when a chest is link to a hopper
* **HopperModuleRegisterEvent** is called when list of module is register in level
* **HopperModuleRunEvent** is called when module is run
* **HopperUpgradeEvent** is called when a hopper is upgrade
* **HopperOpenConfigurationEvent** is called when player open hopper configuration
* **HopperPreCreateEvent** is called when a hopper is to be created, only called if the useLevelForEveryHopper option is false
* **HopperGiveEvent** is called when a hopper is given from the /zhopper give command

# Example
```java
public class HopperListener implements Listener {
	
	@EventHandler
	public void onRun(HopperModuleRunEvent event){
		
		Hopper hopper = event.getHopper();
		Level level = event.getLevel();
		Module module = event.getModule();
		
	}

}
```