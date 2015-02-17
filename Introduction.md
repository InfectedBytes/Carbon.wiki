Carbon is a little pack of extensions for the LibGDX framework. Currently there is only one extension: CarbonController

## CarbonController
The LibGDX-controller extension is quite useful, but it's not so easy to use, if you want to handle different controllers with different mappings. In my case i use a XBox 360 controller with my PC and an Ipega bluetooth controller with Android. The XBox controller uses the buttoncode 0 for the A-button, but the Ipega uses the code 96. 
A [CarbonController](http://javadoc.infectedbytes.com/carbon/controller/com/infectedbytes/carbon/controllers/CarbonController.html)
[(code)](https://github.com/InfectedBytes/Carbon/blob/master/controller/src/com/infectedbytes/carbon/controllers/CarbonController.java) checks which kind of controller is used and remaps it, so you can always use the same mapping, independet of the real mapping. Additionally the mappings are represented by enumerations instead of ints. 
In the above example, you could get the state of the A-button by the following:
```java
getButton(CarbonKey.A)
```

### Usage
All in all you use it the same way, you would use the LibGDX-controller extension. 
If you want to query all connected devices, you would use the following:
```java
for(CarbonController controller : CarbonControllers.getControllers()) {
  Gdx.app.log(TAG, controller.getName());
}
```
Like the Controller class from LibGDX, all methods of a controller must be executed in the rendering thread.
