### Specification:
* The reference frames are KSS's implementation of floating origin / krakensbane.

* There exists a thing called `Absolute Inertial Reference Frame` (`AIRF`).
* The scene has a reference frame, which is used to convert between AIRF and scene's world space.
* The reference frame can be moving (to implement `krakensbane` part of the system). This transforms the velocities of objects in the scene, making objects moving in a specific direction slower, and opposite faster).
