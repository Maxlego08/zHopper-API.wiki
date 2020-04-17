zHopper est développé pour faire en sorte que chaque fonctionnalité soit dans des modules. Ce qui vous dire que vous allez pouvoir ajouter vos propres modules très simplement.
Pour créer un module vous allez étendre votre class de ``Module``, vous devez ensuite donner la priorité de votre module.


* Mais qu'est-ce que la priorité ?

La priorité va permettre de faire un tri avec tous les modules et ainsi de dire qu'elle module doit s’exécuter avant un autre pour ainsi éviter toute incohérence. Par exemple, le module qui va récupérer les items qui sont proches du hopper doit être exécuté avant le module qui va déplacer les items du hopper à un coffre.

Voici un exemple de class:
```java
public class ModuleExample extends Module {

	public ModuleExample(String name, int priority) {
		super(name, priority);
		//Si votre module doit interagir avec le monde ou des entités alors vous devez mettre la variable en false 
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

Vous avez donc la méthode ``execute`` qui va prendre en paramètre un ``Hopper`` et un ``Level``, soit le niveau ou la module est utilisé et le Hopper qui va utiliser le module.
Ensuite la méthode ``getButton`` va permettre de récupérer le bouton qui sera utiliser pour l'inventaire des modules.
La méthode ``isCooldown`` va permettre de faire exécuter la méthode ``execute`` si elle retourne vrai, vous avez déjà un système de cooldown dans le plugin il vous suffit donc de faire ``super.isCooldown(hopper, key, timer)``.

* Comment ajouter le module à un Level ?

Pour ajouter un module vous allez devoir récupérer l'interface ainsi:
```java
private HopperManager hopperManager;

@Override
public void onEnable() {

	RegisteredServiceProvider<HopperManager> provider = getServer().getServicesManager()
			.getRegistration(HopperManager.class);
	hopperManager = provider.getProvider();

}
``` 

Vous avez le choix ensuite d'ajouter un module soit pour tout les levels soit pour un seul.
```java
//Le module sera ajouter pour tout les levels
hopperManager.addModule(new ModuleExample("example", 5));

//Vous pouvez récupérer un certain level puis ajouter le module
Level level = hopperManager.getLevel(3);
level.addModule(new ModuleExample("example", 5));
```