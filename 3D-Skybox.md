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

The camera stack list on the base camera determines the order which the overlay cameras should be rendered in (top to buttom). This intuitively means that the furthest away skybox should be the base camera, and that the planets and player should be drawn on top as overlay cameras. This is however not ideal for performance as any stars blocked by a planet, or planets blocked by the player, will be drawn regardless. Therefore, we would like to be able to draw the closer objects first. This is achieved by having a different render pipeline for each camera. Each render pipeline will override the stencil buffer such that the overlaying camera does not draw on top of what is already there.



The player camera is used as normal, except its render type is set to `Overlay` because we want to render the player scene "on top" of the planets and stars. Since the stars are the furthest away, the camera rendering them will have its render type set to `Base`. The `PlanetCam` sits in the middle and therefore its render type is also `Overlay`.
Each of the skybox cameras are moved out the of playable area. 

The two overlay cameras are added to the stack of the base camera, orderes such that the planets are rendered before the player camera:

[[images/3D-Skybox/Stack.png]]

### The Skybox Script

When the player flies around in the space ship, the planets and stars will stand still since their cameras aren't rotating with the player. This can be solved using a simple script which will be put on the skybox cameras. The script will have a reference to the player camera and, each frame, make sure that their rotations align:
`transform.rotation = playerCam.rotation`

Since the position of the skybox cameras is not changing, no parallax will be visible in the skybox when the player moves. To solve this we get the start position of the skybox camera in `start()` and keep it. Using a float variable `proportionality` we set the position of the camera each frame to be `startPos + playerCam.position * proportionality`. The lower the `proportionality` the less that skybox camera moves and the bigger the skybox will seem. In the space example the `proportionality` is 0 for the star camera and 0.0002 for the planet camera. This means that the stars will seem infinitely far away, and the planets will seem 5000 times larger than they actually are in the scene. If a non-zero proportionality is used, it is important to have boundaries for the playable area. Otherwise the player will be able to move up close to (and through) the sky box, breaking the illusion.

[[images/3D-Skybox/Clipping.png]]

In the picture the closer planet is being clipped by the near clipping plane of the planet skybox camera because the player has been allowed to freely move too close to it.