Welcome to the dcsgroundai wiki!

## Concept:
Create a system that uses inputs and outputs similar to those used in military chains of command to create interesting interactions between ground (AI) and air (player) units in DCS.

```mermaid
graph TD;
Higher_Command_Attack/Defend_Orders --> AI_Commander;
AI_Commander --> Force_Structure;
AI_Commander -- Force_Disposition;
Force_Structure --> Force_Disposition;
Force_Disposition --> Movement_Orders;
AI_Commander --> Movement_Orders;
```

## Resources:

MIST - https://github.com/mrSkortch/MissionScriptingTools

MIST Guide on Hoggit - https://wiki.hoggitworld.com/view/Mission_Scripting_Tools_Documentation

Witchcraft Debugger - https://github.com/jboecker/dcs-witchcraft

Witchcraft requires a new node.js, follow instructions here: https://forum.dcs.world/topic/168575-witchcraft-lua-console/#comment-4154146