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
    * slayin/rogue legacy-ish
    * infinite runner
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
* *Platforms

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
        * *EnemyFlamie
    * Level

##MVP MILESTONES
###Week 1
* Character
* 2 rooms
* doors area
* enemy
* exit and continue doors
    * interaction
*controls
    * left, right, jump, attack
* mainScene
    * play
* coins    

###Week 2
* 1-2 more room
* 1-2 more enemy
* tighten control
* difficulty scaling
* randomize/procedural room order    

###Week 3
* store
    * improving character
* art    

###Week 4
* polish
* tutorial    

###Week 5
* publishing things
    * description, ads, etc

 
##GENERAL/ADDITIONAL NOTES
* Possible door mechanic ideas
    * At the end of every room, have 3 door options where you skip a certain number of rooms forward
        * move 1, 3, or 5 rooms forward
        * limit number of rooms you can go through to 20(subject to change)
        * *bosses every set number of rooms (every 10th = 10 bosses, every 20th = 5 bosses, etc)
    * continue/exit doors (see above under Gameplay Mechanics subjection "door mechanics")
