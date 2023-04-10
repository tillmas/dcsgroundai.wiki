Welcome to the dcsgroundai wiki!

## Concept:
Create a system that uses inputs and outputs similar to those used in military chains of command to create interesting interactions between ground (AI) and air (player) units in DCS.

```mermaid
graph TD;
Higher Command Attack/Defend Orders --> AI Commander;
AI Commander --> Force Structure;
AI Commander -- Force Disposition;
Force Structure --> Force Disposition;
Force Disposition --> Movement Orders;
AI Commander --> Movement Orders;
```

Here is a simple flow chart:

```mermaid
graph TD;
    'Higher Command'-->'AI Commander';
    A-->C;
    B-->D;
    C-->D;
```


## Resources:

MIST - https://github.com/mrSkortch/MissionScriptingTools

MIST Guide on Hoggit - https://wiki.hoggitworld.com/view/Mission_Scripting_Tools_Documentation

Witchcraft Debugger - https://github.com/jboecker/dcs-witchcraft

Witchcraft requires a new node.js, follow instructions here: https://forum.dcs.world/topic/168575-witchcraft-lua-console/#comment-4154146