## RaceKitSampleMap
The sample map gives you an overview of everything RaceKit offers along with all the sample assets. It's ready to go for multiplayer. 

## CountdownLight
The countdown light is an actor that shows an example of creating a new actor that interacts with RaceKit.  This actor subscribes to the countdown event dispatcher on the manager in the level and when a countdown second is fired it shows and then dims a red light, and then when the race is started it shows and dims a green light

## RaceKitUI / RaceKitUIPlacement
This is a sample UMG UI that shows RaceKit information.  This can work with any racer, no casting needed.  You only need to add the RaceKitUI as the RaceKitUIPlacement is a widget that makes up the active scoreboard.

**Placement enum** - RaceKit uses a zero based position system, that is the racer who is first has a Position value of zero.  This enum is used in the UI to convert that int into standard racing positions (1st, 2nd, 3rd).  