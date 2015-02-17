This extension uses the LibGDX-controller extension. So if you want to use this, you have to add gdx-controllers to your project. 
All in all you use it the same way, you would use the LibGDX-controller extension. 

### Enumerating Controllers
If you want to query all connected devices, you would use the following:
```java
for(CarbonController controller : CarbonControllers.getControllers()) {
  Gdx.app.log(TAG, controller.getName());
}
```
Like the Controller class from LibGDX, all methods of a controller must be executed in the rendering thread.

## Polling Controller State
Once you have a [CarbonController](http://javadoc.infectedbytes.com/carbon/controller/com/infectedbytes/carbon/controllers/CarbonController.html)
[(code)](https://github.com/InfectedBytes/Carbon/blob/master/controller/src/com/infectedbytes/carbon/controllers/CarbonController.java) instance, you can get it's current state. In contrast to the gdx-controller, there are some differences in the components of a controller. The following components are used by a CarbonController:
* [CarbonKey](http://javadoc.infectedbytes.com/carbon/controller/com/infectedbytes/carbon/controllers/CarbonKey.html): usual buttons, named after the corresponding XBox 360 button. A, B, X, Y, L1, R1, ...
* [CarbonAxis](http://javadoc.infectedbytes.com/carbon/controller/com/infectedbytes/carbon/controllers/CarbonAxis.html): usually provided via analogsticks and triggers. The value of the triggers (LT and RT) are in range [0, 1], while all other axes are in range [-1, 1]
* a single POV: provide discrete directional state, like north, south, etc.
* [CarbonVector](http://javadoc.infectedbytes.com/carbon/controller/com/infectedbytes/carbon/controllers/CarbonVector.html): most controllers don't have this, but some may use this for motion sensing, like acceleration. 

Many controllers are using the same button names as the XBox 360 controller does. Because of this CarbonControllers are using the same names. 

Polling for the state of a component is as simple as it is in the gdx-controller extension. But instead of using some magic integer values, you just use an enumeration.
```java
boolean buttonPressed = controller.getButton(CarbonKey.A);
float axis = controller.getAxis(CarbonAxis.LX);
PovDirection pov = controller.getPov();
Vector3 acc = controller.getVector(CarbonVector.ACCELEROMETER);
```
Each component has its own code. This code is controller specific, but this extension hides that from the user, so CarbonKey.A will always be the same button (A on XBox, Cross on Playstation and so on).

## Event based Controller Input
When polling a controller, you might lose some input events. For some tasks, event based input is also more suited than polling based input. You can either register your listener globally (to match every controller) or to a specific controller. The interface you have to implement is called [CarbonControllerListener](http://javadoc.infectedbytes.com/carbon/controller/com/infectedbytes/carbon/controllers/CarbonControllerListener.html).
```
public interface CarbonControllerListener {
	public void connected(CarbonController controller);
	public void disconnected(CarbonController controller);
	public boolean buttonDown(CarbonController controller, CarbonKey key);
	public boolean buttonUp(CarbonController controller, CarbonKey key);
	public boolean axisMoved(CarbonController controller, CarbonAxis axis, float value);
	public boolean povMoved(CarbonController controller, PovDirection value);
	public boolean vectorChanged(CarbonController controller, CarbonVector vector, Vector3 newVector);
}
```
