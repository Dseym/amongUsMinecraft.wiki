# Intro
I was asked to make a guide for installing my map into a plugin. Therefore, keep the instructions!
### Attention!!!
Have to work with the source code!

# Instruction
I assume that you have already installed the sources in your IDE.
The worlds config is in the src/game/MapManager class. In the future, I will move all settings to map.yml.
## Cameras
##### Line 67 `cameras.addAll(Arrays.asList(*locCam1*, *locCam2*, *locCam3*, *locCam4*, ...));` - camera locations
##### Line 68 `Cameras camera = new Cameras(*locButtonCameras*, cameras, game);` - the button that players must press to switch to camera mode

## Sabotages
##### Line 116, 119, 123, 129 `loc.addAll(Arrays.asList(*locButtonSabotage1*, *locButtonSabotage2*, ...));` - buttons that have been moved to the right place
Each sabotage has its own settings

***
*locTo* - location where the player will be teleported, ATTENTION!!! Location of sabotage / task exit button == locTo.
***

### Reactor
##### Line 117 `... new SabotageReactor(loc, *locTo*, game, *button1*, *button2*)...` - buttons that players should hold down

### Communicate
##### Line 121 `... new SabotageCommunicate(loc, *locTo*, game, *locStartBarInteract*, *locEndBarInteract*, *locStartBarCopy*, *locEndBarCopy*)...` - locations bars, interact - the bar that is moving, copy - the bar after which you want to repeat
green cement - top, red - bottom

### Light
##### Line 126 `checkers.addAll(Arrays.asList(*locChecker1*, *locChecker2*, *locChecker3*, ...));` - the location of the checkers that players should click
##### Line 127 `... new SabotageElectrical(loc, new *locTo*, game, checkers)...`

### Oxygen
##### Line 131 `... new SabotageOxygen(loc, *locTo*, game, *locSignEnterCode*, "locEnteredCode")...` - a sign where the required code is displayed and a sign where the code is entered
Make a dial from the plates where Line2: number. Green Cement - Accept Code.
ATTENTION!!! Do not put unnecessary signs and close the signs from the click, where the codes are indicated.

## Doors
Sabotage the doors.
##### Line 146 `locFrom.addAll(Arrays.asList(*locDoor1Pos2*, *locDoor2Pos2*, ...));`
##### Line 147 `locTo.addAll(Arrays.asList(*locDoor1Pos1*, *locDoor2Pos1*, ...));`
##### Line 148 `...new Door(*idDoor*, locFrom, locTo)...` - it's an id, not a name! You cannot set your own id, use the ones indicated in the code
The door configuration does not differ from each other

## Manholes
Manholes, they are the easiest to set up
##### Line 194 `... new Manhole(*locUpManhole*, *locDownManhole*)...`
and so many manholes...

## Tasks
This is where you set up one-step tasks
