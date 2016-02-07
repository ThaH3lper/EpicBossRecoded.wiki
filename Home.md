**Welcome to the EpicBossRecoded Wiki!**
_By ScottTheNovice_

EpicBoss is an awesome boss plugin for Minecraft Servers.
It can be used to make dungeons, EpicBoss fights, or anything you'd like!

This plugin is highly configurable, and overall very fun to use.
You can change the boss types, the names, skills, abilities, and commands.
You can also configure colors in the default command prefix, and change the health status when fighting a boss.
* Fighting a boss would look like this:
* [EpicBoss] Example [100/500]
* [EpicBoss] Example [50/500]
* But you can change it to be like this:
* [EpicBoss] Example [100%]
* [EpicBoss] Example [50%]
* There are many amazing things you can do with this plugin!

How do I create a boss?
1. To create a boss, go to your server's configuration area or FTP File Access. (Or wherever you config)
2. Find the EpicBoss Bosses.yml and open it!
3. The default code for *TestBoss* should look like this:

* Bosses:
*  TestBoss:
*    Type: zombie
*    Health: 500
*    Showhp: true
*    Damage: 5
*    Skills: 
*    - throw 20:2 >0 0.15
*    - swarm pig:3 =300 1
*    - command say_Boss_has_300_hp! =300 1
*    - potion 20:POISON:10:2 =200 1
*    - bossmsg 20:&4$boss_&2I_Warned_YOU! =200 1
*    - potion 20:SPEED:10:1 =100 1
*    - bossmsg 20:&4$boss_&2Ohhh_I_used_wrong_skill! =100 1
*    - bossmsg 25:&3$player_killed_$boss =0 1
*    - command say_Good_Job! =0 1
*    Drops:
*    - 264:0:20 1 $&2Diamonds_for_You!
*    - 35:14:16 1
*    - 276:0:1 1 KNOCKBACK:2,DAMAGE_ALL:5,FIRE_ASPECT:2 $&bPower_Sword

Want to create your own boss now? Here's an explanation of what that config is.

* The main area:
* TestBoss: #This is the bosses name!
*    Type: zombie #This is the bosses mob type, of course
*    Health: 500 #This is the bosses health - I do not recommend going over 15k! It becomes hard and boring for players!
*    Showhp: true #This is a true or false statement saying, "do you want the boss to show it's HP when you're fighting it?"
*    Damage: 5 #This is how much damage it does. This is helpful if you want to give players a challenge.
*    Skills: #Skills - EpicBoss has been created with so many options! Bosses can have many skills and abilities.` 
* This is the skills area, you can add commands, potion effects, boss messages, and abilities!
* Skills: 
*    - throw 20:2 >0 0.15 #Throw the player
*    - swarm pig:3 =300 1 #Swarm 3 pigs at 300 health, one time.
*    - command say_Boss_has_300_hp! =300 1 #Tell the server the Boss has 300 hp at 300 health, once.
*    - potion 20:POISON:10:2 =200 1 #Splash poison on the player who is fighting - at 200 health, once.
*    - bossmsg 20:&4$boss_&2I_Warned_YOU! =200 1 #A spooky boss warning :)
*    - potion 20:SPEED:10:1 =100 1 #Giving the player speed 
*    - bossmsg 20:&4$boss_&2Ohhh_I_used_wrong_skill! =100 1 #Boss message, again
*    - bossmsg 25:&3$player_killed_$boss =0 1 #This says the player killed a boss, when the boss is at 0 health. I recommend * using this!
*    - command say_Good_Job! =0 1 #To finish it off, a nice congratulations to whomever fought it.`
* Last, the LOOT! Also known as drops. I recommend using Codisimus's PhatLoot add-on for EpicBoss!
*    Drops:
*    - 264:0:20 1 $&2Diamonds_for_You! #This will drop diamonds named "Diamonds For You" from the boss!
*    - 35:14:16 1 #This will drop 16 red wool from the boss! Make some carpet! :)
*    - 276:0:1 1 KNOCKBACK:2,DAMAGE_ALL:5,FIRE_ASPECT:2 $&bPower_Sword #This will drop a diamond sword with some nice 
*  enchants on it, named "Power Sword" in light blue.

* Thanks for reading! I'll try to add the boss skills, drops, and types later!