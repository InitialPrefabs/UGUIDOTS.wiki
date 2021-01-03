# Authoring UI

Authoring UI is aimed to be seamless. You author your UI as usual.
* Create a canvas
* Create children UI elements
* Parent and group elements together

The major difference is where the UI is supposed to live. Instead, the UI lives in a subscene. This is so that the 
GameObjects are converted to their entity format.

## Baking Data

One of the caveats of the using UGUI and Unity's subscenes is that data needs to be embedded into `MonoBehaviour`s. 
Because UGUI needs to always update to keep the data relevant, the data only lives when the subscene is opened. To 
work around this, we bake data to a `ScriptableObject` called the `BakedCanvasData` and we read this data on 
conversion. 

### Creating the `BakedCanvasData` Scriptable Object

Right click in your project view and select **`UGUIDOTS -> BakedCanvasInfomation`** . This will create a ScriptableObject 
where we can register and copy the transform data.

### Baking Transform Data

Add the `BakedCanvasDataProxy` to your Canvas. Drag your Scriptable Object into the `Baked Canvas Data` field.

![baking canvas](images/baked_canvas_data.png)

When first adding the component, you will get a warning stating:

> The Canvas' transform hierarchy has not yet been baked.

Click the **Bake Canvas Hierarchy** button to bake the data to the Scriptable Object. Canvases that are not baked will 
throw a ***warning*** message in the Console stating that conversion will be skipped. All baked canvases will store the 
**Instance ID** at that point in time. This is how each canvas is mapped.

### Updating Baked Information

If your structural hierarchy changes, it's highly recommended that your `BakedCanvasData` is updated with the new 
structure of the hierarchy. In this case, you would click the `Update Baked Canvas` button, so that the representation 
at the **Instance ID** is updated.

### Removing Baked Information

Click the `Remove Baked Canvas` data to remove the baked information from the Scriptable Object. This will set the 
`Instance ID` to 0, which is an invalid ID.
