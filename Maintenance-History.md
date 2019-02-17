# Upcoming Maintenance 
Come join us in [Discord](https://discord.gg/SSU3HMq) for future announcements. 

## Maintenance History 
This is a record of the past Maintenance schedule and some basic info on what was worked on. All past patch notes and updates can be found on Discord however. 

[Patch Notes from 2019](#2019) || [Patch Notes from 2018](#2018) 

---

## 2019

### FEB-17-2019

* Job Updates:
  * Dragon Killer II, Smite I and II were added to DRG wyverns
  * Add Conserve TP trait was updated

* Monsters / NMs / Custom NMs: 
  * Castle Oztroja Fishing Hole has been fixed. All PLDs will rejoice as they can trigger their AF quest without fishing. 
  * MagiPug and DragonPug Gyara's loot pools were updated and now include steal items (more fish scales?)
  * Talking Tree loot has joined the SQL loot train (see Server section).
  * Zoredonite has an additional item added to the loot pool: Harajnite. Igqira huaraches hype! 
  * 2 Hour adjustment for Goblins has been updated
    * The change was from old code to new code that has the identical behavior, for -every- custom NM
  * Code for Steelfleece Baldarich & Bloodtear Baldurf was updated. 
  * Gerwitz's scythe update: 2hr and AE


* NPC (Jeuno)
  * Chenokih now sells listed socks instead of socks that are only fit for an emperor

* HELM
  * Custom NMs have had their 1/2-Hours reverted from a recent DSP update
  * Orcish Mudder and MegaloCordyceps has been updated to SQL. 
    * Drop rates have marginally raised as a result. 
  * Orichalcum Ore was added Phantom worms loot pool and blatantly advertise it into our Discord by way of commit message 
  * Luminium Ore to Yughott Grotto mining possibilities
  * Change to where the Excavated chests will spawn. They are at the player and not on the node. 
  * HELM NM damage:level calculations were updated 

* AH BOT / Items:
  * Imperial Flour was added to AH at retail NPC price
  * Red Moko Grass stack totals were updated to be less silly

* LUA Zones Updates
  * Maze of Shakhrami 
  * Middle Delkfutt
  * Meriphataud Mountains

* Server Update:
  * The aforementioned scripted drops are being added to SQL in order to allow for a future tool to allow for item lookups to see what drops them and where when you do an Item search. 

---

### JAN-26-2019
* Bug Fixes:
  * Fixed spawn error with custom NM
* Custom Content: 
  * The first custom augmented loot has arrived!
  * More than 20 new NMs added. No cooldowns!
  * Gale Spikes (wind), Clod spikes (earth), and Deluge Spikes (water) now exist on select monsters and items.
* HELM: 
  * New goodies added to Harvesting/Excavation/Logging/Mining
* Renamer list has been updated
* Server Related: 
  * New Commands - !slowmo and !hardcore are now available. 
    * !slowmo = to self-nerf your speed 
    * !hardcore = to self-nerf exp.  Note that hardcore mode will have additional custom content in the future.
  * Caught up with Darkstar revision da69643a85dce2f6a93fe3479b86d058ccc0b2f3


## 2018

### JUNE-28-2018
* Bug Fixes:
  * Fixed spawn error with custom NM
* Renamer list has been updated

***

### JUNE-23-2018 - Hotfix
* Bomb Toss modified to account for goblins having greater stats than in stock DSP from boosted subjob.

***

### JUNE-9-2018
* Bug Fixes:
  * Removed Tufa from goldsmith guild purchase list to prevent maintenance time gil printing press.
  * Repaired 3 mages gain for what must be the hundredth time.
  * NM Fixes: 
    * Fixed ADAMANTOISE server restart timer, he was missing for awhile at server start.
    * Fixed error preventing Orcish Mudder from spawning.
    * Fixed coordinates of a Talking Treant in Jugner Forest that fell below the map.
* Custom Content: 
  * Aern's Elementals in The_Garden_of_RuHmet and Grand_Palace_of_HuXzoi will now drop spirit pacts
  * Move from using Battle_cap_tweak setting to manually modding BCNM as needed. We can discuss specific BCNM's in #general chat (Discord)
* Server Related:
  * Laid some prep work for future BCNM customizations including new non retail BCNM's
  * Updated to Darkstar Revision 60743063f9765b5af3cc097f30e7026bbe7e3ccd
  * Expected Client Version updated to 30180604_0

***

### MAY-29-2018
* Bug Fixes: 
  * Synthesis bugs locking inventory items should be all taken care of now
  * Tufa removed from goldsmithing guild purchase list
* NM and Zone Wide Monster Updates:
  * Mob levels in Inner Horototo Ruins and Maze of Shakhrami deleveled
  * NM added to Yuhtunga Jungle.
    * Fixed DragonPug Gyara so he spawns now. Added Enwater II and Enblizzard II to his loot pool
  * Yagudo's, Tonberry's, and Demon's Elementals in dungeon type zones now have a chance to drop the Spirit Pact matching their element. Treasure Hunter does apply.
  * Reduced levels of mobs that were lv80+ in several zones. See issue #5 on github for progress on this.
* NPC Updates:
  * [NPC] Macchi Gazlitah in Ru'Lude Gardens can now sell tier 2 enspell scrolls to high ranked wealthy players
  * [NPC] Dabih Jajalioh in Ru'Lude Gardens can now sell additional goods including reraise 3 and spirit pact scrolls to high ranked wealthy players.
* Event Updates: Fishy Mithra Event _(Event runs May 20th through August 20th)_
  * Fishy Mithra loot updated 
*Server/Client Update:
  * Caught up to Darkstar revision d33afb2affc98aed8e346fcb7ad360c41d67a57d
  * Updated Client Version
  * Updated/New Content **Code Prepwork**: 
    * Added a work in Progress script for Mog Gardening
    * Prepwork to enable things like Goblin MysteryBox and daily logon points, any any other daily events.
  * Created experimental "Never agro" mobMod. DeathWatch beetle gets to be our test subject.
  * Experimental attempt to prevent a packet from being sent too soon when player dies, in an attempt to avoid auto-homepointing the player

***

### APR-26-2018 
* Korroloka Tunnels Related Changes:
  * Some monster's levels in Korroloka Tunnels have been humbled and are no longer over level 75.
    * The Ground Tome pages have been updated according to the new levels of the mobs that were de-leveled. 
      * "0 Spool Leeches" is normal and intended. You only have to kill the Lacerators. 
* NM News and Changes: 
  * A new NM was added to Ghelsba Outpost
  * Placeholders for a future NM were added to Yuhtunga Jungle
  * Mega Fungus was renamed to MegaloCordyceps (its a parasitic fungus)
* Server Related:
  * Caught up to Darkstar revision 820c79ef5d05c0b496cbfdecdf6e52742542ba64
  * Updated Windows and Visual Studio
  * Rebooted server after quite a long uptime 

***

### APR-9-2018 
* Type: Updates and fixes 
* Reason:
  * Auction duration is now 10 days, up from 4 days previously. 
  * New mobs have been added to Jugner Forest, Rivern Sites A and B, Dragon's Aery.
  * Some synthesis material shortages have been addressed via more than 50 new monster's
  * Expected Client Version is 30180329_1
  * A suspicious Mithra will spawn in starting march 20th in West Ronfaure, East Ronfaure, North Gustaberg, South Gustaberg, West Sarutabaruta, East Sarutabaruta. Is she the leader of a gang of Cyborg Samurai Pirate Fomors here to steal the Gengi Armor? Stop whatever her nefarious plans are (and take her stuff, yo ho fiddle dee dee)


***

### MAR-26-2018 
* Time: ~4:30 PM (Pacific)
* Type: Updates and fixes
* Reason: 
  * Fixed magic burst multiplier defaulting to 0
  * Adjustments made for mob magic evasion; some mobs basically had no magic evasion at all
  * Subjob QoL; A default subjob was added for all newly created characters. Stop by a Moogle to change the sub to something else. 


***

### MAR-17-2018 
* Time: 2pm (Eastern)
* Type: Hardware Upgrade
* Reason: Our server host will be doing stuff and things. 
  * Hard Drive the server is on was upgraded
