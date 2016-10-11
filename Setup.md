## RaceKitComponent
The first step is to add the Race Kit Component to your racer of choice.  Since this is an actor component you can add it to any kind of character, vehicle, plane, boat, etc!  By default the component calls a function called Setup for Race that sets itself up for a race in the map, and you can call this function at any point on the component in order to setup for a different race.

**Front** - If you have racers of different sizes you may want to set this vector variable to where the "nose" of your racer is.  An easy way to accomplish this is to create a new vector variable on your racer actor and enable the Show 3D Widget option. Then you can put the racer in your map and click and drag the 3D gizmo where the front is and copy these values into the Race Kit Component's Front variable.  Currently there is a bug where the 3D gizmo won't show up on an actor component so this work around is the most intuitive way of setting this variable.

**RaceID** - This int is the ID of the race that the component will setup with.  To setup for a different race, change this variable to the ID of the new race and call the Setup for Race function on the Race Kit Component.

## RaceKitCheckPoint
Next is to drag Race Kit Checkpoints around the race path. 

**CheckPoint** - The most important instruction with the checkpoints is to start with a 0 checkpoint and then increase this by 1 for every checkpoint added in the map.  Each checkpoint must have a unique number.

**DebugCheckPoint** - Enable this to show a text render that shows the CheckPoint number on the front.  This allows easy checking of the order of checkpoints.

**RaceID** - The ID of the race this checkpoint will be associated with. 

**CheckPointSize** - A vector variable to set the box extents of the volume.  Size the checkpoint across the track to where you want your racers to be able to hit it.

## RaceKitManager
The Final core step is to drag a Race Kit Manager into the map. If your checkpoints are already setup the manager will automatically find them and save them in order. If you end up changing your checkpoints just give the manager a wiggle in the map and it will setup the checkpoints again.

**RaceMode** - This enum allows you to set the race as Straight or Lap.  A straight race is an end to end race that has one lap and ends for a racer when it hits the last checkpoint.  A lap race moves to the next lap when a racer hits the 0 checkpoint and ends when the racer hits the 0 checkpoint on the last lap.

**RaceID** - The ID of the race this manager operates.  A map can have as many races as you want and must have a unique RaceID.