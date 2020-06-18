Welcome to the step-by-step guide on setting up your world for Hex-Assist!

First things first, you will need to install the module and enable it in your world:
![Install Module](https://imgur.com/sxCieLN.gif)

![Enable Module](https://imgur.com/98s7TMS.gif)

You will also need to enable the module "The Furnace" in the same way. This allows us to run macros asynchronously.

Once that is done, you will notice an error displayed at the top. These are the rollable tables that you will need to make, or reconfigure to use your own:  
![Rollable Tables](https://imgur.com/0Wxo8UY.png)

If you would like to use the default table names these are:  
Coast,Jungle: No Undead,Jungle: Lesser Undead,Jungle: Greater Undead,Mountains,River,Ruins,Swamp,Wasteland  

If you want to use your own, you can put a comma separated list of encounter tables you already have in the module settings. For example:  
Exotic Beasts,Farm Animals,Friendly Crabs,Common Snow Beasts  

Just make sure whatever you put in the settings matches up with the names of your tables!

These are encounter tables that you will have to provide. Someday I might make some basic encounter tables to include in this module, but I don't have the time right now to come up with SRD encounter tables. All tables will need to be made in the tables tab:  
![Tables in Tab](https://imgur.com/jiZQf6P.png)

When you make your roll table, you can put the DC for the survival check in the description (make sure to only include a number) or it will just default to 10. Roll tables are pretty simple to make:  
![Rolltable creation](https://imgur.com/T3zxJ6z.png)

After all your tables are setup you need to refresh the page. If no errors appear about rolltables then you are good to move on to the next step!

Create a new scene. You can use any type of hex grid. I like Hexagonal Columns, but that's just my preference:  
![Create Scene](https://imgur.com/AjhwjQB.gif)

You will then need to have a few actors. I make them NPCs, but it doesn't really matter. They are just going to be map markers and the stats aren't going to matter. Drag them to the scene, making the "Actual Location" hidden from the players and in the same place as the "Player Location":  
![Tokens](https://imgur.com/jzY4n4b.gif)

You will also need to have tokens for your party members accessible to you on the board. I just keep them nearby and hidden so I can select them when I need to make a check:  
![Player Tokens](https://imgur.com/wjScyO6.png)

The Hex Crawler macros will need to be moved from the compendium into your macro bar for you to be able to use them:  
![Macros](https://imgur.com/09rXZLK.gif)

If you want to hide some of your map. You can make a hex tile to cover the map and put it on the tile layer. You can then duplicate it and put a bunch of them covering all the areas you want to hide from your players to be discovered later:  
![Hex Covers](https://imgur.com/6uzZLYd.gif)

by default this tile needs to be named tile.png, but you can configure that in the settings. All the names of everything else can be configured there as well!  
![Module Settings](https://imgur.com/6GqZDr3.gif)

This makes it so when the "Player Location" is touching one of the hexes with a cover it unhides it for you!  
![Tiles: Uncovered](https://imgur.com/5LeB1tb.gif)

Now that everything is setup you are ready to begin! Select a player token to do your checks, click the macro button, and make your selections: (Note, I did forget to select my navigator again in this gif, so it ended up using the survival of the location marker which was +0)  
![Crawl!](https://imgur.com/yFLxDTf.gif)

If the party "Get's lost" the "Actual Location" Marker will go off on it's own until a survival check is made that beats the area's DC. At that point, they will sync back up, but the direction moved will be calculated from the "Actual Location" marker.  

If your party has decided that they always want a specific person to make all their navigation checks, you can put that actors name in the Default Navigator Name setting and the macro will always try to use that actor as long as it exists:  
![Navigator](https://imgur.com/qXXQgUc.png)

If you want to define exotic weather conditions, you can do so by making another roll table, and naming it "Weather" (configurable in settings) to put whatever you want in there.