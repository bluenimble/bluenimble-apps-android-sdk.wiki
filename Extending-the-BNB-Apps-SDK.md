This wiki intends to show you how to extend the BlueNimble Apps SDK.

## Components:
Here is how to create your own:
```
public class AwesomeComponentFactory extends AbstractComponentFactory {
	
	private static final String Id = "awesomeComponent";
	
	public AwesomeComponentFactory () {
		supportEvent (EventListener.Event.press);
		supportEvent (EventListener.Event.longPress);
		// add additional events you want to support or other initialization
	}
	
	@Override
	public String id () {
		return Id;
	}
	
	@Override
	public View create (UIActivity activity, ViewGroup group, LayerSpec layer, ComponentSpec spec, DataHolder dh) {
		
		AwesomeComponent component = new AwesomeComponent (); // could be anything android built-in or yours.
		return applyStyle (group, component, spec, dh);
	}
	
	@Override
	public void bind (ComponentSpec.Binding binding, View view, ApplicationSpec application, ComponentSpec spec, DataHolder dh) {
		// Your data binding logic
	}
	
	@Override
	public void addEvent (UIActivity activity, View view, ApplicationSpec applicationSpec, ComponentSpec component, String eventName, JsonObject eventSpec) {
		// your events attachments
	}
}
```

Then register your awesome component on <a href="https://github.com/bluenimble/bluenimble-apps-android-sdk/blob/master/sdk/src/main/java/com/bluenimble/apps/sdk/ui/components/impls/DefaultComponentsRegistry.java">DefaultComponentsRegistry</a> by simply writing:

`register (new AwesomeComponentFactory ());`

For concrete examples check <a href="https://github.com/bluenimble/bluenimble-apps-android-sdk/tree/master/sdk/src/main/java/com/bluenimble/apps/sdk/ui/components/impls">Default BNB-Apps-SDK Components</a>


## Services:
Here is how to create your own:
```
public class AwesomeService implements Service {

	private static final long serialVersionUID = 2077148821012512850L;

	public interface Spec {
		// your specs (how you want your service to be defined)
	}

	private enum Verb {
		GET,
		POST,
		DELETE 
		// Other verbs or less
	}

	@Override
	public void execute (String id, JsonObject masterSpec, ApplicationSpec application, DataHolder dh, Context appContext) throws Exception {
		// Your service logic 
	}
}
```

Then register your awesome service on <a href="https://github.com/bluenimble/bluenimble-apps-android-sdk/blob/master/sdk/src/main/java/com/bluenimble/apps/sdk/backend/impls/DefaultBackend.java">DefaultBackend</a> by simply writing:

`register ("awesomeService", new AwesomeService ());`

For concrete examples check <a href="https://github.com/bluenimble/bluenimble-apps-android-sdk/tree/master/sdk/src/main/java/com/bluenimble/apps/sdk/backend/impls">Default BNB-Apps-SDK Services</a>


## Effects:
Here is how to create your own:
```
public class AwesomeEffect implements Effect {

	private static final long serialVersionUID = 3783743185246914342L;

	private static final String Id = "awesome";

	@Override
	public String id () {
		return Id;
	}

	@Override
	public void apply (UIActivity activity, ApplicationSpec application, PageSpec page, Object spec, View origin, DataHolder dh) {
		// your effect logic
	}
}
```

Then register your awesome effect on <a href="https://github.com/bluenimble/bluenimble-apps-android-sdk/blob/master/sdk/src/main/java/com/bluenimble/apps/sdk/ui/effects/DefaultEffectsRegistry.java">DefaultEffectsRegistry</a> by simply writing:

`register (new AwesomeEffect ());`

For concrete examples check <a href="https://github.com/bluenimble/bluenimble-apps-android-sdk/tree/master/sdk/src/main/java/com/bluenimble/apps/sdk/ui/effects/impls">Default BNB-Apps-SDK Effects.</a>


----
For more customization, we strongly encourage you to take a look at the source code.