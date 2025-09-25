# Not So Hardcore Configuration 

The Config file (config/notsohardcore/config.json) allows you to configurate your experience.

<img src="https://github.com/nicochart/NotSoHardcore/blob/main/wiki_images/config/config.png?raw=true" width="700">

At the moment, there is 3 parameters :
- maxLives
- timeToRegainLife
- creativeResetsLifeCount
- alwaysRenderHardcoreHearts
- useRealtimeRegain

If you are connected to a dedicated server, it is the configuration of the dedicated server that is used.

If you want to edit the mod configuration **in-game**, checkout the [Commands page (click here)](https://github.com/nicochart/NotSoHardcore/wiki/Configuration)

## maxLives

**Default value** : 3

**Type** : Integer, must be > 1

This defines the maximum number of lives a player can get.

## timeToRegainLife

**Default value** : 72000 

**Type** : Integer

Defines the time (in ticks) to regain one life. 20 ticks correspond to 1 second (so the default value is 1 hour).

If set to -1 (or any other negative number), the lives wont regenerate over time.

## creativeResetsLifeCount

**Default value** : false

**Type** : Boolean

This parameter enables (true) or disables (false) the automatic lives count reset when going into creative mode.

## alwaysRenderHardcoreHearts

**Default value** : true

**Type** : Boolean

This parameter enables (true) or disables (false) the render or hardcore hearts instead of normal hearts (in normal game mode).

Note : The vanilla hardcore game mode will still render hardcore hearts even if alwaysRenderHardcoreHearts is false.

## useRealtimeRegain

**Default value** : false

**Type** : Boolean

This parameter enables (true) or disables (false) the usage of real time (wall-clock) instead of in-game ticks for life-regain time markers.

It is recommended to set it to true if you are playing in singleplayer, or if you are on a dedicated server and prefer to let it pause when it is empty (see below).

# Server configuration

If the mod is running on a server, and a player that is waiting to regain one life disconnects, the life continues to load even if the player is disconnected. His lives number (nbt) will update when he connects.

But (with default server properties), if no player is connected, the server pauses after 60 seconds. If the server is paused, lives won't load if the mod uses tick-based life regain (useRealtimeRegain = false).

So I encourage you to either :
- disable server pausing by setting the "pause-when-empty-seconds" parameter to -1 in server.properties
- or use real-time-based life regain instead of tick-based one (set useRealtimeRegain parameter to true).
