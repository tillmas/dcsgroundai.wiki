Welcome to the dcsgroundai wiki!

## Concept:
Create a system that uses inputs and outputs similar to those used in military chains of command to create interesting interactions between ground (AI) and air (player) units in DCS.

```mermaid
graph TD;
Zone_Priority-->Higher_Command_Orders;
Higher_Command_Orders-->AI_Commander;
AI_Commander-->Force_Disposition;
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

### Zone Priority
At mission start, this function will draw a number of zones for Blue and a number of zones for Red from the list of all zones in the mission.  

### Higher Command Orders
With Zone Priority input, this function will allocate zones to lower tier commanders.  The number of zones allocated per commander will vary based on factors that are TBD (e.g. zone priority, distance from the front line, whether zone is currently blue or red).

### AI Commander
The AI Commander function will be developed to create a force disposition for the forces within its control (provided via the Force Structure table).  This will take zone input from the Higher Command function, as well as parameters to create variability in the way that different commanders respond to similar zone order sets.

### Force Structure
Each AI commander will be provided with a standardized force of a fixed size (notionally a battalion of four companies).

### Force Disposition

### Movement Orders

### Contact Reporting

### Zone Capture




## Resources:

MIST - https://github.com/mrSkortch/MissionScriptingTools

MIST Guide on Hoggit - https://wiki.hoggitworld.com/view/Mission_Scripting_Tools_Documentation

Witchcraft Debugger - https://github.com/jboecker/dcs-witchcraft

Witchcraft requires a new node.js, follow instructions here: https://forum.dcs.world/topic/168575-witchcraft-lua-console/#comment-4154146