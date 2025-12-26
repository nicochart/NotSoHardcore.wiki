# Not So Hardcore Commands

The commands allows you to configurate your experience in-game instead of looking for the config file.

<img src="https://github.com/nicochart/NotSoHardcore/blob/main/wiki_images/commands/commands.png?raw=true" width="600">

There is 7 commands and their function are detailed below.

## /nsh info

Displays (in chat) the current parameters.

## /nsh alwaysRenderHardcoreHearts [true / false]

This command enables (true) or disables (false) the render or hardcore hearts instead of normal hearts (in normal game mode).

Note : The vanilla hardcore game mode will still render hardcore hearts even if alwaysRenderHardcoreHearts is false.

## /nsh cooldown [time-unit] [time]

<img src="https://github.com/nicochart/NotSoHardcore/blob/main/wiki_images/commands/cooldown_time_units.png?raw=true" width="400">

Defines the time to regain one life. 20 ticks correspond to 1 second.

You must enter your time unit before entering your time (in the unit you have chosen).

For example, those three commands have the same effect (setting the timeToRegainLife to 1 min = 60 s = 1200 ticks) :
- /nsh cooldown minutes 1
- /nsh cooldown seconds 60
- /nsh cooldown ticks 1200

## /nsh creativeResetsLifeCount [true / false]

This command enables (true) or disables (false) the automatic lives count reset when going into creative mode.

## /nsh maxLives [number]

This defines the maximum number of lives a player can get.

## /nsh useRealtime [true / false]

This command enables (true) or disables (false) the usage of real time (wall-clock) instead of in-game ticks for life-regain time markers.

## /nsh respawn [player]

This command forces the respawn of the targeted player. 

If the target player had 0 remaining life before respawning, his remaining life count will be set to 1. Otherwise, his remaining life count remains the same.

This command only works if the target player is in spectator game mode.

##

For more info about any parameter, checkout the [Configuration page (click here)](https://github.com/nicochart/NotSoHardcore/wiki/Configuration) .