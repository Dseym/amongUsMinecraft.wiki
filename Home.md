# Intro
I was asked to make a guide for installing my map into a plugin. Therefore, keep the instructions!
### Attention!!!
Have to work with the source code!

# Instruction
I assume that you have already installed the sources in your IDE.
The worlds config is in the src/game/MapManager class. In the future, I will move all settings to map.yml.
## Cameras
Lines 66-68 - these are camera settings
`java
List<Location> cameras = new ArrayList<Location>();
cameras.addAll(Arrays.asList(*locCam1*, *locCam2*, *locCam3*, *locCam4*, ...));
Cameras camera = new Cameras(*locationButtonCameras*, cameras, game);
`
