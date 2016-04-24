# Design

Heavily inspired by C#.

Output is expressed in [MrGuarreto's command combiner format](https://mrgarretto.com/cmdcombiner).

**NOTE**: output is not yet tested, test and open an issue in case there is a problem.

**NOTE**: namespaces are used to help isolate modules so ids and such won't conflict or collide. namescpaces are used in scoreboards objectives, custom names ... etc (any others open an issue)

## Example 1 (Simpler Commands)
Code:

```SWIFT
import Minecraft.Core.*;
import Minecraft.Materials.Stone;
import Minecraft.Entities.ArmorStand;

namespace mrboo;

// This is a comment

Block.Set(Stone) on each ArmorStand where name == "stones";
```

Output:

```APL
INIT: execute @e[type=ArmorStand, name=mrboo_stones] ~ ~ ~ setblock ~ ~ ~ minecraft:stone
```

## Example 2 (Sequence)

```SWIFT
import Minecraft.Core.*;
import Minecraft.Entities.Player;
import Minecraft.Utils.GameMode;

namespace mrboo;

Dialog.Say("Welcome !") to each Player where Mode == GameMode.Survival;
Dialog.Say("Hi again !") to each Player where Mode == GameMode.Survival && Level >= 20;
```

Output:

```APL
INIT: execute @p[m=0] tellraw {text:"Welcome !"}
INIT: execute @p[m=0, lm=20] tellraw {text:"Hi again !"}
```

## Example 3 (Variables)

```SWIFT
import Minecraft.Core.*;
import Minecraft.Materials.Gold;
import Minecraft.Entities.ArmorStand;
import Minecraft.Utils.GameMode;
import Minecraft.Utils.Position;

namespace mrboo;

let y = 10;
double z = 15;

let pos = new Position();

Block.Set(Gold, pos) on each ArmorStand where Name == "golden";
```

Output:

```APL
INIT: execute @e[type=ArmorStand, name=mrboo_golden] ~ ~ ~ setblock ~ ~ ~ minecraft:gold_block
```

## Example 4 (Actions, inline Actions, NBT, Recipes)

In `Warps.gm5`

```SWIFT
import Minecraft.Core.*;
import Minecraft.Entities.Player;
import Minecraft.Utils.Position;
import Minecraft.Utils.Direction;
import System.Collection.Dictionary;

namespace mrboo;

let warps = new Dictionary {
    "Town": new Position(0, 100, 0),
    // Under construction not ready yet !
    "Library": new Position(50, 113, 50),
    "Shop": new Position(90, 91, 14),
    "Iron Golem": new Position(90, 91, 14)
};

action Warp(string dest) {
    Misc.Teleport(Player.Current, warps[dest]);
}

action Warp(string dest, Direction dir) {
    Misc.Teleport(Player.Current, warps[dest], dir);
}
```

In some other file.

```SWIFT
namespace mrboo;

import Minecraft.Items.Book;
import Minecraft.Utils.Page;
import Minecraft.Utils.Text;
import Minecraft.Utils.Text.Command;
import Minecraft.Utils.Text.Tooltip;
import Minecraft.Utils.Text.Format;
import Minecraft.Utils.Text.Color;
import Minecraft.Items.EnderPearl;
import MrGuarretto.Floor;

EnderBook : Book {
    Pages: [
        new Page(
            "   ",
            Format.Underline,
            Format.Bold,
            Color.Teal,
            "The Ender Book",
            Format.Reset,
            Text.NewLine,
            Text.NewLine,
            new Tooltip(
                "Go to the town center !",
                new Command(
                    -> Warps.Warp("Town"),
                    "Town Center")),
            Text.NewLine,
            Text.NewLine,
            "More places coming soon ..."
    ],
    Title: "EnderBook",
    Author: "TheXDServer01234"
}

Floor.AddRecipe(ingredients: [ Book, EnderPearl ], result: EnderBook);
```

Output:

```APL
FloorCrafting: book 0 {} ender_pearl 0 {} RES:written_book 0 {pages:["[\"\",{\"text\":\"    \"},{\"text\":\"The Ender Book\",\"bold\":true,\"underlined\":true,\"color\":\"dark_aqua\"},{\"text\":\"\n\n\n\",\"color\":\"reset\"},{\"text\":\"Town Center\",\"clickEvent\":{\"action\":\"run_command\",\"value\":\"tp @p 0 100 0\"},\"hoverEvent\":{\"action\":\"show_text\",\"value\":\"Go to the town center !\"}},{\"text\":\"\n \"}]"],title:"My book", author:"TheXDServer01234"}
```