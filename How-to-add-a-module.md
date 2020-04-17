zHopper is developed to ensure that each functionality is in modules. Which tells you that you will be able to add your own modules very simply.
To create a module you will extend your class of ``Module``, you must then give the priority of your module.

* But what is the priority ?

The priority will make it possible to sort with all the modules and thus to say that it module must be executed before another so as to avoid any inconsistency. For example, the module that will retrieve items that are close to the hopper must be executed before the module that will move items from the hopper to a safe.

Here is an example of a class:
```java
public class ModuleExample extends Module {

	public ModuleExample(String name, int priority) {
		super(name, priority);
		//If your module must interact with the world or with entities then you must set the variable to false 
		this.runAsync = false;
	}

	@Override
	public void execute(Hopper hopper, Level level) {
		if (level.getInteger() >= 3){
			Block block = hopper.getLocation().getBlock().getRelative(BlockFace.UP);
			if (block.getType().equals(Material.AIR)){
				block.setType(Material.DIRT);		
			}			
		}	
	}

	@Override
	public Button getButton() {
		Button button = new Button(5, "§aExample module", 1, 0, "§e");
		return button;
	}

	@Override
	public boolean isCooldown(Hopper hopper, Level level) {
		return super.isCooldown(hopper, "examplekey", 1000);
	}

}
```

So you have the ``execute`` method which will take in parameter a ``Hopper`` and a ``Level``, either the level where the module is used and the Hopper which will use the module.<br>
Then the ``getButton`` method will recover the button that will be used for the module inventory.<br>
The ``isCooldown`` method will allow to execute the ``execute`` method if it returns true, you already have a cooldown system in the plugin so you just have to do ``super.isCooldown (hopper, key, timer)``.

* How to add the module to a Level ?

To add a module you will have to recover the interface as follows:
```java
private HopperManager hopperManager;

@Override
public void onEnable() {

	RegisteredServiceProvider<HopperManager> provider = getServer().getServicesManager()
			.getRegistration(HopperManager.class);
	hopperManager = provider.getProvider();

}
``` 

You then have the choice of adding a module either for all the levels or for just one.
```java
//The module will be added for all levels
hopperManager.addModule(new ModuleExample("example", 5));

//You can recover a certain level then add the module
Level level = hopperManager.getLevel(3);
level.addModule(new ModuleExample("example", 5));
```