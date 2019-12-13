This demo showcases how Camera Stacking can be used to draw a 3-Dimensional Skybox which is used to improve visual fidelity of the unreachable areas of a scene.



A 3D Skybox is a miniature "subscene" residing outside the bounds of the playable area. It is rendered behind the playable are to create the illusion that the game world is much larger than it actually is. Compared to only having a 2D skybox, the 3D skybox has the advantage of being rendered in real time and can therefore contain animations, particles etc.

- Can be found at `_WipDemos/3DSkybox/3DSkybox.unity`

## The Setup
The scene has one player camera, and one camera for each 3D skybox. In the common case, a single 3D skybox is enough to achieve the desired effect. In the space scene example however, since distances are so big, an additional camera has been created to render a 3D skybox with objects that are very far away (stars). This gives three cameras. One for rendering the player, one for rendering the planets, and one for rendering both the stars and a 2D skybox. 

The player camera is used as normal, except its render type is set to `Overlay` because we want to render the player scene "on top" of the planets and stars. Each of the skybox cameras are moved well out the of playable area. Since the stars are the furthest away, the camera rendering them will be the base camera. The planet camera sits in between the player camera and the star camera.

When the player flies around in the space ship, the planets and stars will stand still since their cameras aren't moving. This can be solved using a simple script which will be put on the skybox cameras. The script will carry a reference to the player camera and each frame make sure that their rotations align:
`transform.rotation = playerCam.rotation;`
Since the position of the skybox cameras is not changing no parallax will be visible in them. Moving the camera with the player will break the illusion that the skybox is small. Instead we define a variable ``