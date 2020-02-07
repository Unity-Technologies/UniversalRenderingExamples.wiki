This demo showcases how Camera Stacking can be used to draw a 3-Dimensional Skybox which is used to improve visual fidelity of the unreachable areas of a scene.

- Can be found at `_CompletedDemos/3DSkybox/3DSkybox.unity`
- Uses Camera Stacking which is part of the URP Package
- Different cameras for creating the illusion of grand scale

A 3D Skybox is a miniature "subscene" residing outside the bounds of the playable area. It is rendered behind the playable area to create the illusion that the game world is much larger than it actually is. Compared to only having a 2D skybox, the elements in the 3D skybox have the advantage of being rendered in real time and can therefore contain animations, particles etc.

[[images/3D-Skybox/MainGif.gif]]

## The Setup
### Configuring Cameras
The scene has one player camera, and one camera for each 3D skybox. In the common case, a single 3D skybox is enough to achieve the desired effect. In the space scene example however, since distances are so big, an additional camera has been created to render a 3D skybox with objects that are very far away (stars). This gives three cameras. One for rendering the player, one for rendering the planets, and one for rendering both the stars and a 2D skybox:

[[images/3D-Skybox/Cameras.png]]

The camera stack list on the base camera determines the order which the overlay cameras should be rendered in (top to buttom). This intuitively means that the skybox furthest away should be the base camera, and that the planets and player should be drawn on top as overlay cameras. This is however not ideal for performance as any stars blocked by a planet, or planets blocked by the player, will be drawn regardless. Therefore, we would like to be able to draw the closer objects first. This is achieved by having a different render pipeline for each camera. Each render pipeline will override the stencil buffer such that the overlaying camera does not draw on top of what is already there.

The player camera render type is set to `Base` and is assigned the `3dSkyBox_Ship` render pipeline. The background will be drawn by another camera and should be set to `Uninitialized`. The stack is set up such that planets are drawn after the ship, and the stars are drawn last.

[[images/3D-Skybox/Stack.png]]

The `3dSkyBox_Ship` pipeline is set to override stencil and the settings are set such that the value of 1 is written to the buffer at the pixels where the ship is drawn. The ´Default Layer Mask´ can be set here, in order to ensure that the planets are never drawn by this camera.

[[images/3D-Skybox/ShipPipeline.png]]

The planet camera render type is set to `Overlay` and is assigned the `3dSkyBox_Planet` render pipeline. This pipeline also overrides the stencil buffer. We want to discard the pixels that were already drawn (value 1) by the player camera, so we compare with the equals function to the reference value 0. We want to mark these pixels as drawn and do that by inverting the stencil value.

[[images/3D-Skybox/PlanetPipeline.png]]

The star camera render type is also set to `Overlay` and is assigned the `3dSkyBox_StarBox` render pipeline. As the planet camera, this pipeline tests whether the contents of the buffer is equal to zero, which means that nothing has been drawn to the pixel. 

[[images/3D-Skybox/StarPipeline.png]]

Having a 3D Sykbox does not eliminate the need of a 2D skybox. We want the star camera to render a skybox in all remaining pixels but skyboxes are not available to overlay cameras. Therefore we add a render feature to the pipeline which will add a `DrawSkyboxPass`. We want post-processing on all the previouslt drawn pixels which mean that post processing should be enabled on this camera, since it is the last one being drawn.

### The Skybox Script

When the player flies around in the space ship, the planets and stars will stand still since their cameras aren't rotating with the player. This can be solved using a simple script which will be put on the skybox cameras. The script will have a reference to the player camera and, each frame, make sure that their rotations align:
`transform.rotation = playerCam.rotation`

Since the position of the skybox cameras is not changing, no parallax will be visible in the skybox when the player moves. To solve this we get the start position of the skybox camera in `start()` and keep it. Using a float variable `proportionality` we set the position of the camera each frame to be `startPos + playerCam.position * proportionality`. The lower the `proportionality` the less that skybox camera moves and the bigger the skybox will seem. In the space example the `proportionality` is 0 for the star camera and 0.0002 for the planet camera. This means that the stars will seem infinitely far away, and the planets will seem 5000 times larger than they actually are in the scene. If a non-zero proportionality is used, it is important to have boundaries for the playable area. Otherwise the player will be able to move up close to (and through) the sky box, breaking the illusion.

[[images/3D-Skybox/Clipping.png]]

In the picture the closer planet is being clipped by the near clipping plane of the planet skybox camera because the player has been allowed to freely move too close to it.
