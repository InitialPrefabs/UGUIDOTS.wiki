# Authoring UI

Authoring UI is aimed to be seamless. You author your UI as usual.
* Create a canvas
* Create children UI elements
* Parent and group elements together

The major difference is where the UI is supposed to live. Instead, the UI lives in a subscene. This is so that the GameObjects are converted to their entity format.

## Baking Data

One of the caveats of the using UGUI and Unity's subscenes is that data needs to be embedded into `MonoBehaviour`s. Because UGUI needs to always update to keep the data relevant, the data only lives when the subscene is opened. To work around this, we bake data to a `ScriptableObject` called the `BakedCanvasData` and we read this data on conversion. 

### Creating the `BakedCanvasData` Scriptable Object

Right click in your project view and select **`UGUIDOTS -> BakedCanvasInfomation`** . This will create a ScriptableObject where we can register and copy the transform data.

### Baking Transform Data

Add the `BakedCanvasDataProxy` to your Canvas. Drag your Scriptable Object into the `Baked Canvas Data` field.