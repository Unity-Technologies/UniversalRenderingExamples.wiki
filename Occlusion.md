This demo showcases how Rendering Features can be used to apply a dithering effect to occluded objects. Making occluded objects visible is widely used in games where the player needs positional information. The game might show the location of the player's team mates at all times, or show occluded units in Real Time Strategy games in order to make them selectable.

- Can be found at `_CompletedDemos/UnityOcclusionDemoCompleted/UnityOcclusionDemo.unity`
- Uses the `Render Objects (Experimental)` feature that is provided with the URP Package
- Debth settings overridden to force drawing "character" occluded objects with custom material.
- Render "character" objects last to avoid drawing self occlusion.

## The Setup
The solution needs a material which will override when drawing the occluded objects. This material will apply a screen space dither effect.

Most of the setup is in the renderer asset. The renderer Default Layer Mask will be set to ignore the `Character` layer as it will be handled by the renderer features. Two renderer features will be added:

### Dither Effect
This renderer feature is responsible for drawing the dither effect in the occluded areas. The renderer feature `Render Objects` is perfect for this as it contains options for overriding depth and material. The material is set to the previously mentioned dither material. This material uses a simple unlit shader graph shader. 


### Character

