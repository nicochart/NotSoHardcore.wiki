# Not So Hardcore Configuration 

The Config file (config/notsohardcore/config.json) allows you to configurate your experience.

<img src="https://github.com/nicochart/NotSoHardcore/blob/main/wiki_images/config/config.png?raw=true" width="700">

At the moment, there is 3 parameters :
- maxLives
- timeToRegainLife
- creativeResetsLifeCount

If you are connected to a dedicated server, it is the configuration of the dedicated server that is used.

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
