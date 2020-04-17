zHopper est développé pour faire en sorte que chaque fonctionnalité soit dans des modules. Ce qui vous dire que vous allez pouvoir ajouter vos propres modules très simplement.
Pour créer un module vous allez étendre votre class de ``Module``, vous devez ensuite donner la priorité de votre module.


* Mais qu'est-ce que la priorité ?

La priorité va permettre de faire un tri avec tous les modules et ainsi de dire qu'elle module doit s’exécuter avant un autre pour ainsi éviter toute incohérence. Par exemple, le module qui va récupérer les items qui sont proches du hopper doit être exécuté avant le module qui va déplacer les items du hopper à un coffre.

Voici un exemple de class:
```java
public class ModuleExample extends Module {

	public ModuleExample(String name, int priority) {
		super(name, priority);
		//If you need to interact with world or entity you need to set this at false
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

* Comment ajouter le module à un Level ?

Pour ajouter un level vous allez devoir écouter l’événement ``HopperModuleRegisterEvent``, cet événement sera appelé lorsque le plugin zHopper va être changé.

Vous pouvez ajouter un Module de cette manière
```java
@EventHandler
public void onModule(HopperModuleRegisterEvent event) {

	List<Module> modules = event.getModules();
	modules.add(new CustomModule(5));

}
```
Vous pouvez ensuite faire vos propres vérifications pour ajouter le Module en fonction d'un certain level.