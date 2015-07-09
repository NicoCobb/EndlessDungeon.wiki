Welcome to the EndlessDungeon wiki!

Endless Dungeon
================
*= may not be in MVP  
##OBJECTIVE  
You control a knight running through an endless dungeon made up of rooms. You will try to get as far as you can without dying. You must gauge your own ability to play, as you will need to exit the dungeon to maintain any of your supplies.  

##GAMEPLAY MECHANICS
###CORE LOOP:  
play game -> get as far as you can -> collect coins  
Use coins in shop -> get upgrades -> play game

* Fight mechanics
* Door mechanics
    * 2-3 doors at the end of every room
    * Able to loop back to first room to backtrack?
    * Top door goes to next room?
    * Bottom door goes to older room?
    * Possible 3rd door where you get to keep everything you’ve collected
        * If you die without exiting here, you don’t keep anything for the shop
    * Move into different areas as you move further on, but still in the “dungeon”
        * Castle
        * *Field/grass
        * *Water/beach
        * *Sky/clouds
        * *Fire/lava/volcano
        * *Mountain
    * Special doors may come up leading into rooms with different mechanics
        * Doors could be noted by color
        * May also be hidden?
        * *Heal room: pink
        * *Coin room: gold
        * *High Speed room: light blue
        * *One hit/hard mode room: red
        * *Boss? : Black w/ skull (Could be on interval i.e every 10th, or random)
* Shop
    * Stat upgrades
    * Armor/weapons
    * *New attributes?



##LEVEL DESIGN
* Randomly select which room comes next (within constraints based on room #)
* Rooms will start/end in a generally straight line
* Platforms

##TECHNICAL
* CONTROLS
    * Move left/right
    * Jump
    * Attack
    * Special
* SCENES
    * Main Scene
        * Start
        * Shop
    * Gameplay
    * Shop
    * *Character Select
* CLASSES/CCBS
    * Hero
        * *Knight1, Knight2, etc (when characterSelect implemented)
    * Enemy
        * EnemyKnight
        * EnemyBat
        * *EnemyTurret
        * EnemyFlamie
    * Level

##MVP MILESTONES


 
##GENERAL/ADDITIONAL NOTES

