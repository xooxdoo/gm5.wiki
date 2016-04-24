# Design

Code:

```C#
import Minecraft.Blocks.Air;
import Minecraft.Entities.ArmorStand;

set Air at ~ ~ ~ on each ArmorStand where Id == GM4_Dungeon;
```

[Output][MRG]:

```sh
INIT: execute @e[type=ArmorStand] ~ ~ ~ setblock ~ ~ ~ minecraft:air
```

[MRG]: https://mrgarretto.com/cmdcombiner