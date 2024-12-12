# Executive Summary

## Concept
A sentient ball of yarn with the ability to change its state when rolling over or touching pools of some magical substance. You must stop the evil that turned the main character into this ball of yarn to save his kingdom.

<br />

## The Name of the game
### **Rolling Knight**

<br />

## Genre Info
| Categories      | Description                                                                                                                             |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Gameplay        | Puzzle                                                                                                                                  |
| Style           | Adventure/Action,Platformer,Puzzle                                                                                                      |
| Purpose         | Entertainment                                                                                                                           |
| Target audience | Everyone                                                                                                                                |
| Presentation    | 2D                                                                                                                                      |
| Artistic style  | Retro                                                                                                                                   |
| Temporal aspect | Real-Time, Timed Actions                                                                                                                |
| Point of view   | Orthogonal Side View                                                                                                                    |
| Theme           | Adventure, Magical Beings and Environments                                                                                              |
| Setting         | Fantasy Kingdom Surrounded by different environmental biomes and other Kingdoms. Biomes like Forest, Land of Ice, Land of Darkness, etc |
| Mood/Affect     | Light-hearted, Comedic, Quirky                                                                                                          |
| Type of Ending  | Finite                                                                                                                                  |

<br />

# Product Specification

## Production Team
* Various experiences from 1-10 years in programming
* 1-4 years of art software tools
* years of experience playing a variety of games

<br />

## Target

ESRB rating of E for everyone. The game is meant to be on the lighter side of things visually

<br />

## Expected Shelf Life

The game has one ending and multiple side quest. We would expect the game to be beaten within 4-8 hours

## Target Platform

Windows and Linux operating systems. Could support other platforms as the graphics are not particularly intense and pushing the bouundry of realism

## Schedule/Milestones

* Camera / World Transition Effect
* interface
  * user interface
  * game start interface
  * game play interface

* Character Movement
  * player character
    * character can move left/right
    * character can jump
    * character can attack either on ground or in air
    * character can dash on the ground
    * character can shoot when they have element
    * character can change elements
  * Enemy Characters
    * Crows
      * can attack by running into the player
    * Cats
      * Can attack by attacking with a sword
    * Wizard
      * Can attack by firing a homing projectile

* level / scene /area design
  * This isn't a typical level based game but the game can be cut into sections
    * section biome
    * section cave

* story telling scenes

* health system
  * A system like how the "legend of zelda works"
    * An health point system where it takes 3 hits for the player to die
    * Get knocked back when hit and become invincible like zelda games

* weapons / abilities
  * There are magical puddles that are placed in a way to help solve going through an area
    * The abilities have a time limit
    * the abilities consist of the elements: Fire, Water, Earth, and Wind
      * We only have time for Fire and Ice elements
        * Fire: Allows the player to attack with a fire projectile, capable of burning certain objects
        * Ice: Allows the player to attack with an ice projectile, capable of freezing certain objects and allowing the player to move them

  * Nam Nguyen: 
    * He can use thread to attack
    * He can roll his threads/yarn into a smaller ball to attack. Or he can use thread as weapon
    * He roll in to fire (torch), then he can use fire to burn his "small ball of yarn" to enemy (30s duration)
    * Player will move and dash faster
    ![A yarn of ball shoots out mini flaming balls](Images/yarn_of_ball_shoots_mini_flaming_balls.webp)
    <br />

    * He roll into vibes sprout which make him bigger so he can attack enemy by rolling over them (like mario becomes bigger when eats mushroom) (30s duration)

    ![A yarn of ball made of roots, vibes, the size is bigger](Images/sprout_of_ball.webp)
    <br />
    * He roll into ice crystal, he will be frozen and can roll over the traps without damage or he takes less damages from enemy (30s duration), but can not jump or bounce, move faster
    * Freeze enemy
      * allows the player to treat enemies as platforms
      * There's a time limit for how long this will last and the enemy shall die when the time limit is reached
    * Crush
      * The player (in the air) can pound hard onto the ground which will allow weak structures to be broken through
    * Melt
      * Allow the player to melt itself in this form allowing the player to be able to fit through small holes in the walls, etc

    ![A frozen yarn of ball](Images/frozen_yarn_of_ball.webp)
    * He roll into toxic chemical, he will roll very slow but kill the enemy if they touch him (30s duration)

* boss fights
  * Nam Nguyen:
    * The boss can cast spell:
      * Fire balls
      * Freeze the target (make the ball can not jump)
      * Toxic the target (make the ball move slowly)
    * Immune with toxic
    * Can fly/teleport
    * Was not implemented in the demo but the idea of the boss fight is for the actual game

* Sound / Music
 * Need sounds when characters take action
 * Sounds unique to enemies to let the player know what enemy might be around
   * The sound may only happen within 10ft (3.232 meters) of the character
 
## Localization's

* English, Spanish, etc

## Production Tools

* Unity 6 (6000.0.24)
* Visual Studio
* Rider
* Photoshop / Krita / Blender (?)
* Microsoft Word
* Microsoft Excel
* <more tools to add>



# Game Specification

* The game plays like a mix between games like Kirby, Fez, Tunic.

* TODO: interface mockup

* Story line
  * Character kingdom invaded and gets turned into a ball of yarn
  * Major Goals
    * Revenge against those involved in the invasion
    * Remove the spell / curse
  * Minor Goals
    * Help neighboring citizens (optional)
    * Collect optional abilities (still in discussion)

<br />  

* Scripts
  * The invasion
  * After the invasion
  * Looking for information
  * A lead is found
  * Saving minor character (optional). This optional areas do give the player something good as a reward for doing so
  * Finding lead has gone cold as the information has died
  * Chase another lead
  * \<will add more\>

<br />

* Character Profiles
  * [main character](https://github.com/AhmadAlkadi/RollingKnight/wiki/Character-Profiles)
  * [enemy](https://github.com/AhmadAlkadi/RollingKnight/wiki/Character-Profiles)
  * more in the future

<br />

# Art Specification

* 2D Retro look (subject to change on discussion)
  * Genopanic (https://www.youtube.com/watch?v=GRMibWbrZxs)
  * Fez (https://www.youtube.com/watch?v=tfpKTclOnfI)

<br />

* Animation frames are from 2-6 frames
* Characters should all have their own sprite sheet
* The flora/fona can have some animated pieces to make the world feel alive
* particle effects will be dealt with in the engine and probably won't have many frames of animation
* we will try and persue some parallax scrolling in the backgroud
  ** so we have the concept of foreground and background
