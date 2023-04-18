Welcome to the dcsgroundai wiki!

## Concept:
Create a system that uses inputs and outputs similar to those used in military chains of command to create interesting interactions between ground (AI) and air (player) units in DCS.

```mermaid
graph TD;
Zone_Priority-->Higher_Command_Orders;
Zone_Priority-->Infantry_Spawning;
Higher_Command_Orders-->AI_Commander;
Higher_Command_Orders-->Mission_Brief;
AI_Commander-->Force_Disposition;
Unit_Type-->Force_Structure
Force_Structure-->Force_Disposition;
Force_Disposition-->Movement_Orders;
AI_Commander-->Movement_Orders;
Movement_Orders-->Zone_Capture;
Force_Disposition-->Contact_Reporting;
Movement_Orders-->Contact_Reporting;
Movement_Orders-->Mission_Recording;
Contact_Reporting-->AI_Commander;
Zone_Capture-->Mission_Recording;
```

## Version 1 Plan:
In order to achieve a basic functionality, only the following structure is planned for v1.

```mermaid
graph TD;
Zone_Priority-->Higher_Command_Orders;
Higher_Command_Orders-->AI_Commander;
AI_Commander-->Force_Disposition;
Force_Structure-->Force_Disposition;
Force_Disposition-->Movement_Orders;
AI_Commander-->Movement_Orders;
```

### Zone Priority
At mission start, this function will draw a number of zones from the list of all zones in the mission.  It will also parse the existing zones into Red and Blue controlled at start, and be capable of ignoring trigger zones placed in the mission for other purposes.

### Infantry Spawning
If desired, infantry can be spawned in the zones selected for conflict.

### Higher Command Orders
With Zone Priority input, this function will allocate zones to lower tier commanders.  The number of zones allocated per commander will vary based on factors that are TBD (e.g. zone priority, distance from the front line, whether zone is currently blue or red).

### Mission Brief
Based on the zone assignments carried out at the high level command, it is desired to output information to the players so that they can understand what the ground battle will look like for the upcoming mission.

### AI Commander
The AI Commander function will be developed to create a force disposition for the forces within its control (provided via the Force Structure table).  This will take zone input from the Higher Command function, as well as parameters to create variability in the way that different commanders respond to similar zone order sets.

### Force Structure
Each AI commander will be provided with a standardized force of a fixed size (notionally a battalion of four companies).

### Force Disposition
Once an AI commander is provided with their Zone capture orders, they disposition their force (based on the standard force structure).  This will detail which of their platoons are assigned to which zone actions.  This will be the primary mechanism by which ground commander "personality" is introduced into the algorithms.

### Movement Orders
Once disposition is complete, it is translated into mission orders.  It may be useful to create some process by which these movement orders are delayed in their execution, so that the entire ground force doesn't start moving at the same moment.

### Contact Reporting
Not for v1

### Zone Capture
Using the MIST FSM for monitoring flags, this system can be used to allow an AI commander to request a new mission once their current mission is complete (not for v1)

### Mission Recording
Not for v1

## Naming Conventions
In development, the following naming conventions will be used.

* All DCS ME placed zones that are to be considered neutral by the algorithm shall have the leading prefix GAZ-x in their name (x is the number of this zone, unique to this group)
* All DCS ME placed zones that are to be considered Red by the algorithm shall have the leading prefix GAZR-y in their name (y is the number of this zone, unique to this group)
* All DCS ME placed zones that are to be considered Blue by the algorithm shall have the leading prefix GAZB-z in their name (z is the number of this zone, unique to this group)
* All units will have the prefix GAZ_A-b in their names.  'A' should identify which AI commander manages them, and 'b' should be their unit number.  This can be used to represent the platoons in a company or the companies in a battalion.

For an example of the proper application of the naming convention, please see the reference mission in the code library.
 



## Resources:

MIST - https://github.com/mrSkortch/MissionScriptingTools

MIST Guide on Hoggit - https://wiki.hoggitworld.com/view/Mission_Scripting_Tools_Documentation

Witchcraft Debugger - https://github.com/jboecker/dcs-witchcraft

Witchcraft requires a new node.js, follow instructions here: https://forum.dcs.world/topic/168575-witchcraft-lua-console/#comment-4154146