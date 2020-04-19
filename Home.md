You will be able to recover the HopperManager and thus use all the functions

```java
public class HopperPlugin extends JavaPlugin {

	private HopperManager hopperManager;

	@Override
	public void onEnable() {

		RegisteredServiceProvider<HopperManager> provider = getServer().getServicesManager()
				.getRegistration(HopperManager.class);
		hopperManager = provider.getProvider();

	}

}
```

JavaDoc: http://docs.groupez.xyz/zhopper