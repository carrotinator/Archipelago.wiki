# Mercay Island
<img width="578" height="486" alt="mercay" src="https://github.com/user-attachments/assets/1cce554e-68ea-44b0-ae0e-88d98087fac2" />

## Useful Info
- The milk bar will heal you and refill your ammo for free
- Opening the Collection Screen and flipping the screen will prime a Warp to Start. Enter any Entrance to warp to Tuzi's House on Mercay Island. There will be messages in the client confirming the warp.
- Leaving Mercay Island requires the SW Sea Chart, unless specified in the Yaml

## Locations
- Mercay Sword Chest
  - In the cave next to Oshus' house, write 7 on the blank sign to access the chest.
- Mercay Clear Rocks
  - Talk to the man in front of the westernmost house on the island and remove all rocks in his coop.
- Mercay Oshus Dig
  - Dig south of the tree next to the sword cave.
- Mercay Cuccoo Chest
  - Grab a cuccoo and jump across the gap west of the island shop.
- Mercay North Bonk Tree
  - Bonk on the northernmost tree next to Freedle Island
- Mercay Geozard Cave Chest
  - Use a bomb on the cracked wall on the path to TotOK. The chest is at the end of the cave.
- Mercay Geozard Cave South Chest West
  - Use your bow to activate the eye at the end of Geozard cave. After crossing the bridge it opens and exiting the cave, stay on the high ground and follow towards the village.
- Mercay Geozard Cave South Chest East
  - Same as above.
- TotOK Phantom Hourglass
  - Go to the Phantom Hourglass pedestal in the lobby of TotOK. Approach it to trigger the cutscene. 
- Mercay Freedle Tunnel Chest
  - Use a bomb on the wall west of the Bonk Tree. There is a secret switch south of the middle part of the bridge, hit it to spawn the chest.
- Mercay Freedle Island Chest
  - East of Freedle.
- Mercay Freedle Gift Item
  - Talk to Freedle once you have the SE Sea Chart.
- Mercay Ojibe (Docks Guy) Item
  - Ojibe sells you an item for 50 rupees if you have the Courage Crest.
- Mercay Shipyard Chest
  - The shipyard opens after beating Temple of Fire.
  - Entering the Shipyard prevents future Ship items from auto-equipping, instead you can freely customize your ship with parts of all Ship items you've found.
- Mercay Oshus Spirit Gem
  - Triggers either off beating Temple of Wind, or having the Phantom Blade + Hourglass.
  - Talk to Oshus in his house.
- Mercay Oshus Phantom Sword
  - Available when you have the Phantom Blade and the Phantom Hourglass.
  - Talk to Oshus in his house

## Mountain Passage
You can enter from the west with either Sword or Explosives. Saving and Quitting will always place you back at the west entrance, and can softlock you if done from the east entrance, forcing a warp to start.
Using the save and quit to enter early is in Glitched Logic only

- Mountain Passage Chest 1
- Mountain Passage Chest 2
- Mountain Passage Key Drop
- Mountain Passage Rat Key

# Shops

Rupee logic expects you to be able to buy everything available for buying anything to be in logic. Minigames and killing phantoms in TotOK are considered sources of infinite treasure, so infinite rupees if you have access to the treasure teller. What complicates things is that the Mercay shop is liniar, and certain items require other items to be bought. 

So if say the island shop locked the sw sea chart, the power gem would be in logic for only 500 rupees. If not, and the bomb bag is not locked behind island shop stuff, you need 500 (Beedle gem) + 1000 (beedle bomb bag) + 50 (cannon) + 500 (island gem) = 2050 to buy the island shop power gem. For the non-linear shops there's a flat multiplier of 0.7, that assumes that buying everything won't be required, inspired by how the shops in the oracles games work. 

The discount from Beedle levels affects the logic for Beedle items. 

Masked Beedle only counts if enabled in the Yaml.

Logic doesn't consider certain low cost locations, like Eddo's checks on Cannon Island or Ojibe.

## Island Shops
Island shops only give new items once you've bought the previous ones, and have the required base item for the capacity upgrades.

- Island Shop Power Gem
  - Costs 500 Rupees
- Island Shop Quiver
  - Costs 1000 Rupees
  - Requires Bow and having bought Island Shop Power Gem
- Island Shop Bombchu Bag
  - Costs 1000 Rupees
  - Requires Bow, Bombchus and having bought Island Shop Power Gem and Island Shop Quiver
- Island Shop Heart Container
  - Costs 2000 Rupees, and all of the above

## Beedle
- Beedle Shop Bomb Bag
- Beedle Shop Wisdom Gem

## Masked Beedle
Masked Beedle appears between 22:00 and 0:00 on weekdays, and between 10:00 and 12:00 on weekends.

- Masked Beedle Heart Container
- Masked Beedle Courage Gem

## Beedle Membership
Membership thresholds are at 1, 20, 50, 100 and 200 points.
In the starting pool you will get two 50 Point items, three 20 Point items and four 10 Point items if enabled in yaml.
Only buying up to Silver Tier is in logic, unless specified in the yaml.

- Beedle Membership Bronze
- Beedle Membership Silver
- Beedle Membership Gold
- Beedle Membership Platinum
- Beedle Membership VIP

# Temple of the Ocean King

## Small Keys
Small keys in TotOK are re-gifted every time you enter TotOK. The first locked door on 1F is permanent though, and permanently uses a key.

The yellow midway warp will save the small keys you had when you reached it, and any TotOK keys found after your first visit to the midway will also be re-gifted upon using the yellow warp.

## Time Logic
The nature of time logic is set in the Yaml
- easy: each check has a time requirement based on walking to each location. Does not take yellow pots into account. Expects you to get everything with ~5 minutes
- beginner: double the time requirement of easy. Expects you to get everything with ~10 minutes
- medium: half of the easy times. Expects you to get everything with ~2.5 minutes
- hard: a quarter of the easy times. Expects you to get everything with ~1.25 minutes
- ph_only_b1: only the phantom hourglass item is required for checks past b1, checks above that are always in logic
- ph_only_b4: only the phantom hourglass item is required for checks past b4, checks above that are always in logic 
- no_logic: Sand of Hours does not effect logic

You can also set the amount of time given by the `Phantom Hourglass`, `Sand of Hours` and how much time `Heart Container`s count for. Another options decides whether the game gives you `Sand of Hours` before acquiring the `Phantom Hourglass`. The heart option considers 2 out of your 3 starting hearts for time.
For the regular time logic options, the game will try to generate two more `Sand of Hours` than you will logically need, with a minimum of 5. It will also cap them if the total time goes above 99:59.

## Locations

- TotOK 1F SW Sea Chart Chest
- TotOK 1F Linebeck Key
- TotOK 1F Empty Chest
- TotOK B1 Small Key
- TotOK B1 Shoot Eye Chest
- TotOK B1 Phantom Chest
- TotOK B2 Bombchu Chest
- TotOK B2 Phantom Chest
- TotOK B2 Small Key
- TotOK B3 Bow Chest
- TotOK B3 Phantom Chest
- TotOK B3 NW Chest
- TotOK B3 SW Chest
- TotOK B3 SE Chest
- TotOK B3 Small Key
- TotOK B3 NW Sea Chart Chest
<img width="500" height="700" alt="image" src="https://github.com/user-attachments/assets/c0927b54-7ad5-4089-8d2f-0fd54001b2be" />

You can skip a key with grappling hook

- TotOK B4 Phantom Eye Chest
- TotOK B4 Phantom Chest
- TotOK B4 Small Key
- TotOK B5 Alt Path Chest
- TotOK B5 Chest
- TotOK B6 Phantom Chest
- TotOK B6 Bow Chest
- TotOK B6 Courage Crest
- TotOK B7 North Chest
- TotOK B7 Peg Chest
- TotOK B7 Phantom Chest
- TotOK B8 2 Crystals Chest
- TotOK B8 Phantom Chest
- TotOK B9 NW Chest
- TotOK B9 Wizzrobe Chest
- TotOK B9 Phantom Chest
- TotOK B9.5 SE Sea Chart Chest
- TotOK B10 Hammer Switch Chest
- TotOK B10 Phantom Chest
- TotOK B10 Phantom Eye Chest
- TotOK B10 Small Key
- TotOK B11 Phantom Eye Chest
- TotOK B11 Phantom Chest
- TotOK B12 NW Chest
- TotOK B12 NE Chest
- TotOK B12 Hammer Chest
- TotOK B12 Kill Everything Chest
- TotOK B12 Phantom Chest
- TotOK B13 NE Sea Chart Chest

# Ocean

## Ocean SW

- Ocean SW Salvage Courage Crest
- Ocean SW Golden Frog X
- Ocean SW Golden Frog Phi
- Ocean SW Nyave Treasure
- Ocean SW Nyave Trade Quest Item

## Ocean NW

- Ocean NW Golden Frog N
- Ocean NW Prince of Red Lion Combat Reward
- Ocean NW Prince of Red Lions Trade Quest Item

## Ocean SE

- Ocean SE Golden Frog Omega
- Ocean SE Golden Frog W
- Ocean Pirate Ambush Item
- Ocean SE Hoiger Howgendoogen Trade Quest Item

## Ocean NE

The man of smiles ship spawns blue chuchus after beating Mutoh's Temple, and may not show up in UT unless you have the requirements for those.

- Ocean NE Golden Frog Square
- Ocean NE Man Of Smiles Item 1
- Ocean NE Man Of Smiles Item 2
- Ocean NE Man of Smiles Prize Postcard
  - You need to reenter the ship and do the fight again to get the postcard check.

# Cannon Island
<img width="992" height="412" alt="cannon" src="https://github.com/user-attachments/assets/510f6b80-cd51-437d-b686-295b039543db" />

- Cannon Island Bee Chest
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/0047f8b9-cb00-4f3a-a42a-615a26d5f7c9" />

Navigate to the west side of the island, there is a path that leads inland that has a treasure chest on it.
- Cannon Island Bee Dig
- Cannon Island Cave Chest
- Cannon Island Cliff Chest
- Cannon Island SE Dig
- Cannon Island Bonk Tree
- Cannon Island East Dig
- Cannon Island Cannon
- Cannon Island Salvage Arm

# Isle of Ember

- Isle of Ember Astrid's Basement Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/d28e6a8f-1392-4a2f-9d2c-ee335c143c86" />

- Isle of Ember Grapple Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/d16408eb-0495-491b-9a3f-14f67f6a7218" />

Grapple the chest from the left
- Isle of Ember Summit Dig
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/8a254f50-b81f-4fda-9526-8200aa6dd5b4" />

Dig up the small flower patch
- Isle of Ember Summit Chest
- Isle of Ember Astrid after Fire Temple

# Temple of Fire
Follow this guide for temple navigation.
https://www.zeldadungeon.net/phantom-hourglass-walkthrough/temple-of-fire/#c2_2
- Temple of Fire 1F Keese Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/1f43ef82-9b90-48af-9898-f772340f8f0c" />

- Temple of Fire 1F Maze Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/f926b6de-b337-4e90-8157-b867d80521f8" />

- Temple of Fire 2F Boomerang Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/09947297-243e-4725-b984-973463de11ac" />

- Temple of Fire 2F Fire Keese Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/b900448d-a237-449a-a19e-2a912615084f" />

Kill all the fire keese in the bottom area of the floor
- Temple of Fire 2F Rat Key
Kill the rat carrying the key, you can see the key on the map.
- Temple of Fire 3F Key Drop
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/bd320892-e7fe-4b2c-915e-3a834310c219" />

Hit the orbs in the order written on the map above
- Temple of Fire 3F Boss Key Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/27436173-bbb5-4d27-8453-7af7e09ad6bb" />

- Temple of Fire Blaaz Heart Container
- Temple of Fire Blaaz Dungeon Reward

# Molida Island

- Molida Island 2nd House Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/b69423bd-6efb-4e9c-ad9f-a07762d4ca05" />

- Molida Island Romanos Tree Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/cc9e02af-34e2-4459-b05c-2ad7503787a4" />

- Molida Cave Wayfarer Hideaway Chest
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/02b08a7e-e146-4615-8bdc-13f4c301c94b" />

Use the shovel to dig up the hole and drop down. Open the treasure chest inside.
- Molida Cave Grapple Chest
- Molida Cave Geozard Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/6334907d-d31e-412a-8f56-39903380c347" />

- Molida Cave Shovel Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/dea2c8bc-d372-4329-abfd-86a495dc5dc9" />

Behind the bombable wall in the same room as the mini-boss, but you have to go though another room to get to the other side of the river
- Molida Cave Shovel Room Dig
Same room as the previous
- Molida Island Cliff Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/70bf342a-42d7-4fce-ac7c-596e3efcadde" />

- Molida Island Cuccoo Grapple Tree Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/49f5ebd4-fe44-40fd-93f6-f15388fdeb12" />

- Molida Island Cuccoo Grapple Small Island Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/d0335e6e-a8f1-4d54-ba05-f448f34bf66c" />

- Molida Island North Dig Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/3b554ce7-87d0-4eb2-a6cb-21c41322ed33" />

Down this hole will be the chest.
- Molida Island North Grapple Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/7dd330e0-19bc-4520-a9a9-b24732e49c9f" />

- Molida Archery 1700
- Molida Archery 2000

# Temple of Courage

- Temple of Courage 1F Bomb Alcove Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/d28bc6c6-8576-4696-8ac2-da9d53a22349" />

- Temple of Courage 1F Raised Platform Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/b38774f1-b875-43d6-9963-a4be51f8976c" />

- Temple of Courage 1F Map Room Chest East
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/f447198d-30bf-4aec-82ad-546512a34cb8" />

- Temple of Courage 1F Map Room Chest West
Same room as above.
- Temple of Courage 1F Pols Voice Key
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/0c60a3b2-f9be-4a72-8b8c-1675ac8a8fce" />

Kill the monster here for the key
- Temple of Courage 2F Beamos Maze Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/503969d5-3e4d-4876-a3c5-0cd1a54054cb" />

Pull the switches in the order Up, Down Right Left
- Temple of Courage B1 Maze Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/fc35b025-4c38-471d-9a77-a3cee539e2ed" />

- Temple of Courage B1 Bow Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/fb187358-2175-4e3c-95aa-7d85dbeb4d3d" />

- Temple of Courage 2F Moving Platform Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/33f499cc-cd7b-4731-b933-dcb8e8988a4b" />

Hit the two eyes to spawn the chest
- Temple of Courage 2F Spike Corridor Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/db3d9d0f-1610-4bc0-911f-e64d8f4eea19" />

- Temple of Courage B1 Torch Room Secret Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/3242665a-3592-46ac-9407-1a7ac1d8febe" />

Hit the arrow redirector to if faces up, then shoot it to spawn the chest
- Temple of Courage 1F Pols Voice Key 2
- Temple of Courage 2F Boss Key Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/3bf642c5-b4b3-43fd-a9f3-bb277e8856f9" />

     Shoot the eyes on the four pilars in the same order as the room on the left
- Temple of Courage 3F Before Boss Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/0ef6cc45-5669-4f72-8a30-b3361ec85299" />

- Temple of Courage Crayk Dungeon Reward
- Temple of Courage Crayk Sand of Hours
- Temple of Courage Heart Container

# Spirit Island

- Spirit Island Outside Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/9f8671ab-3ced-43c2-b485-8b361aeb8c70" />

- Spirit Island Gauntlet Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/c7de361f-3bd7-4ce1-8751-7a7cab9f184c" />

- Spirit Island Power Upgrade Level 1
- Spirit Island Power Upgrade Level 2
- Spirit Island Wisdom Upgrade Level 1
- Spirit Island Wisdom Upgrade Level 2
- Spirit Island Courage Upgrade Level 1
- Spirit Island Courage Upgrade Level 2

# Isle of Gusts

- Isle of Gust Hideout Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/4b0c20e5-fc47-41ff-99f1-ce53360b0c0e" />

- Isle of Gust Miblin Cave North Chest
<img width="842" height="319" alt="image" src="https://github.com/user-attachments/assets/7093fbe9-2ed4-415e-a949-b875631c8eb1" />

Defeat all enemies in the area to make the chest spawn
- Isle of Gust Miblin Cave South Chest
<img width="825" height="300" alt="image" src="https://github.com/user-attachments/assets/fe756dca-8048-40a8-8a69-70748a97d3f0" />

The Chest is just sitting in the middle of the room
- Isle of Gust East Cliff Dig
<img width="765" height="284" alt="image" src="https://github.com/user-attachments/assets/20f57a52-4541-4385-b05e-f10c75ed31ca" />

- Isle of Gust West Cliff Chest
<img width="837" height="309" alt="image" src="https://github.com/user-attachments/assets/5cfd0d82-b637-4caf-a3b3-b52c51f90d04" />

- Isle of Gust NW Dig
<img width="768" height="288" alt="image" src="https://github.com/user-attachments/assets/17184b6c-03e7-4786-b20e-7aedf0e4293c" />

- Isle of Gust Sandworm Chest
<img width="862" height="324" alt="image" src="https://github.com/user-attachments/assets/a2e5f1e2-a05a-4949-b104-400f1c9702e6" />


# Temple of Wind
Follow this guide for temple navigation
https://www.zeldadungeon.net/phantom-hourglass-walkthrough/temple-of-wind/#c4_3

- Temple of Wind B1 SE Corner Chest
<img width="859" height="309" alt="image" src="https://github.com/user-attachments/assets/808a79e7-854b-4cb8-ac8d-b174e4a1265c" />

- Temple of Wind B1 Ledge Chest
<img width="856" height="317" alt="image" src="https://github.com/user-attachments/assets/a35df584-75e8-4cd8-b000-5d69708cb6e8" />

- Temple of Wind B2 Chest
<img width="838" height="310" alt="image" src="https://github.com/user-attachments/assets/5c1dd47a-4bc9-4bd2-ae24-b3eebd50792e" />

- Temple of Wind B2 Bombable Wall Item
<img width="792" height="300" alt="image" src="https://github.com/user-attachments/assets/5f7b0413-ad89-40bf-8a17-482430eb2de4" />

Bomb the wall and get the chest inside.
- Temple of Wind B1 Key Drop
<img width="843" height="321" alt="image" src="https://github.com/user-attachments/assets/53816427-2340-4677-a6c4-c462a069a5f4" />

Appears after activating both windmills.
- Temple of Wind B2 Bomb Bag Chest
<img width="545" height="210" alt="image" src="https://github.com/user-attachments/assets/9cb9809c-8ffb-45ce-bf4f-b8d54e655809" />

North West corner of B2, requires a key
- Temple of Wind 1F Boss Key Chest
- Temple of Wind Cyclok Sand of Hours
- Temple of Wind Cyclok Dungeon Reward
- Temple of Wind Cyclok Heart Container

# Bannan Island

- Bannan Island Entrance Grapple Chest
- Bannan Island Wayfarers Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/09c3fa1b-e4f9-45ac-aa81-5278bfa3d8d7" />

- Bannan Island Wayfarer Gift
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/03949153-d705-4352-a6ec-25e7111d5e3c" />

- Bannan Island Wayfarer Give Loovar
- Bannan Island Wayfarer Give Rusty Swordfish
- Bannan Island Wayfarer Give Legendary Neptoona
- Bannan Island Wayfarer Give Stowfish
- Bannan Island Give Letter to Joanne
- Bannan Island East Grapple Chest East
- Bannan Island East Grapple Chest West
- Bannan Island East Grapple Dig
- Bannan Island Cannon Game
- Bannan Island Wayfarer Trade Quest Chest

# Uncharted Island

- Uncharted Island Eye Dig
<img width="792" height="302" alt="image" src="https://github.com/user-attachments/assets/08ce3982-59a5-4b03-89fb-134b53875d2c" />

- Uncharted Island Grapple Chest
In the first room of the same cave you get the Slate in, at the North East corner.

- Uncharted Island Cyclone Slate
<img width="573" height="429" alt="image" src="https://github.com/user-attachments/assets/47a6095b-5f71-4e85-897f-63f78ddd97f0" />

<img width="738" height="392" alt="image" src="https://github.com/user-attachments/assets/480eeefd-44ff-4203-b5ad-aa1c6442a643" />

Hit the statues in the order shown on the first image

# Zauz's Island

- Zauz's Island Cuccoo Chest
<img width="853" height="316" alt="image" src="https://github.com/user-attachments/assets/c3818e70-6670-47fe-9fa3-7cad46d167c8" />

- Zauz's Island Secret Dig
<img width="860" height="323" alt="image" src="https://github.com/user-attachments/assets/11456c39-f5c5-41b1-9203-9d10fa34807e" />

- Zauz's Island Triforce Crest
- Zauz's Island Phantom Blade

# Ghost Ship

- Ghost Ship B1 Entrance Chest
- Ghost Ship B1 Second Sister Chest
- Ghost Ship B2 Third Sister Right Chest
- Ghost Ship B2 Third Sister Left Chest
- Ghost Ship B2 Spike Chest
- Ghost Ship B3 Chest
- Ghost Ship Cubus Sisters Ghost Key
- Ghost Ship Cubus Sisters Heart Container
- Ghost Ship Rescue Tetra

# Goron Island

- Goron Island Yellow Chu Item
<img width="463" height="346" alt="image" src="https://github.com/user-attachments/assets/7facffa8-4992-41f7-bfbe-f5d68a8dd709" />

Help the young Goron by killing the electric chus
- Goron Island Grapple Chest
- Goron Island Goron Quiz
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/a806ab32-4843-4e3a-92f8-525b12adb791" />

  You don't need to talk to all the gorons like in vanilla, only shoot the yellow chus and use the microphone to open the bridge. Then answer the questions of the big goron in this house.
   - How Many Gorons Live on this island: 14
   - How many homes are there on this island: 6
   - The Goron at this spot! What is he staring at: Ship
   - What question is this: 4
   - What color were the odd creatures on the cliff: Yellow
   - How many Goron children are on the island: 6
   - How many Rupees have you won so far: 46
   - How many Gorons are in their homes right now: 7
   - How many Gorons are outside right now: 7
   - What is on this spot? Chest
   - How many rocks are there in this home: 3
   - Of the Gorons outside, how many are adults: 4

- Goron Island North Bombchu Switch Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/b045e284-f7dc-4bf3-b09d-ab52f14efce0" />

Blow up this switch with a bombchu then run to the chest, drop the bombchu as far from the switch as you can.
- Goron Island North Dead End Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/fc7ab3e6-e284-45e7-b9c6-c6bf2012d4aa" />

- Goron Island North Spike Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/360550c8-9c8d-4c91-8ce8-b3ba73fe90c1" />

Press the switch on the other side of the wall to lower the spikes
- Goron Island Chief Post Dungeon Item

# Goron Temple

- Goron Temple 1F Switch Chest
- Goron Temple 1F Bow Chest
- Goron Temple B1 Bombchu Bag Chest
- Goron Temple B1 Kill Eyeslugs Chest
- Goron Temple B3 Kill Miblins Chest
- Goron Temple B2 Kill Eyeslugs Chest
- Goron Temple B2 Boss Key Chest
- Goron Temple Dongorongo Sand of Hours
- Goron Temple Dongorongo Heart Container
- Goron Temple Dongorongo Dungeon Reward

# Harrow Island

- Harrow Island Dig 1
- Harrow Island Dig 2
- Harrow Island Dig 3
- Harrow Island Dig 4

# Dee Ess Island
<img width="508" height="422" alt="dee ess" src="https://github.com/user-attachments/assets/3c721ed9-e4a4-4d9b-bf5a-9e88f6b826d0" />

- Dee Ess Menu Button Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/73888efd-5b00-4359-9c13-8f2e905877a7" />

- Dee Ess Blow in Microphone Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/bfb29164-439d-40f1-bc03-dd9d18d04dd4" />

  - Blow while standing to the bottom left of the screen to spawn the chest
- Dee Ess Left Speakers Dig SSW
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/82abfebf-88b3-436f-85af-bb96a53d3e40" />

- Dee Ess Left Speakers Dig West 
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/10fec35f-3850-448b-9183-cbaad97284a4" />

- Dee Ess Right Speakers Dig SE
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/4eccd528-73e2-4b10-b097-838d1ff231f6" />

- Dee Ess Win Goron Game
  - Goron Game opens after Beating Goron Temple
- Dee Ess Eye Brute Chest
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/4dccc277-3545-4e2f-b02c-7b03ff9786b8" />

  - In normal logic, eye brutes require Hammer, Chus or Bow + Sword to kill
  - In hard logic+, eye brutes can be killed with their own bombs thus requiring nothing

# Isle of Frost

- Isle of Frost Nobodo Grapple Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/97f17ee3-4123-45d8-939e-d952d3687350" />

Grapple from below
- Isle of Frost Chief House Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/5aa58bf6-f8b5-420a-b30c-98dc13f35039" />

- Isle of Frost Estate Sign Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/bd4b9bab-db32-4341-b70c-547bdd126e56" />

- Isle of Frost Fofo Dig (SE)
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/f5d52b56-efba-4ef8-9478-c3898600c2b6" />

- Isle of Frost Dobo Dig (SW)
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/4797104f-62c4-40ea-893d-43cd40dec1bb" />

- Isle of Frost Estate SW Island Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/3ff1309b-fa9a-4bd8-93db-54cc5218be55" />

- Isle of Frost Estate SE Island Dig
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/5dde5b96-ca64-44a6-8754-7bf0bdcfe50b" />

- Isle of Frost Ice Field South Ledge West Chest
- Isle of Frost Ice Field South Ledge East Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/f7a91406-389f-4fa1-a43b-443848b77db2" />

Climb up the south ledge of the island, hopping on top of a grapple pole
- Isle of Frost Ice Field SE Ledge Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/e8997445-0414-40a7-b5ef-31ccaf1e74f6" />

Continue along the south ledge
- Isle of Frost Ice Field East Ledge Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/f2d1825b-8c9e-4694-81bf-c8e0b8ad91e3" />

Continue along the south ledge
# Temple of Ice

- Temple of Ice 3F Corner Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/543b4e03-0a20-4898-82aa-a565545a59b6" />

- Temple of Ice 3F Switch State Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/0180a84a-fcd6-4ce4-a161-6b9a13f59b91" />

- Temple of Ice 3F Key Drop
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/d19d52eb-6cf7-4cc6-9376-fdfa0c9d6203" />

Hit the 4 orbs from this location
- Temple of Ice 2F Grappling Hook Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/82f8f17f-ed37-4b96-ab0a-8110188381c8" />

- Temple of Ice B1 Entrance Chest
- Temple of Ice B1 SE Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/21b00e3f-2b9b-444b-a3ae-2ba906e45814" />

- Temple of Ice B1 Locked Room Chest
- Temple of Ice B2 Bow Bounce Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/6849aae0-7e08-4e11-8c05-f322ce57bf85" />

Hit the eyes by bouncing arrows off the grapple rope.
- Temple of Ice B2 Fight Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/de2db129-1157-4b9c-99f0-d327c2301b97" />

- Temple of Ice B2 Boss Key Chest
- Temple of Ice Gleeok Sand of Hours
- Temple of Ice Gleeok Heart Container
- Temple of Ice Dungeon Reward

# Isle of the Dead

- Isle of the Dead Rupoor Cave 1
- Isle of the Dead Rupoor Cave 2
- Isle of the Dead Rupoor Cave 3
- Isle of the Dead Rupoor Cave 4
<img width="818" height="203" alt="image" src="https://github.com/user-attachments/assets/58a74ae3-b5c7-4544-a181-9b291208d237" />

Bomb the wall in the first cave, solve the maze and find the four chests
- Isle of the Dead Face Cave Chest
<img width="814" height="199" alt="image" src="https://github.com/user-attachments/assets/f7493526-f512-4e64-9b47-aa31a5bb3e33" />

- Isle of the Dead Face Chest
<img width="268" height="203" alt="image" src="https://github.com/user-attachments/assets/2396e0de-7f43-425c-8c08-5cf3e22824bb" />

After exiting the cave from the previous check you will appear on the area that looks like a face.
- Isle of the Dead Regal Necklace Chest
<img width="512" height="192" alt="image" src="https://github.com/user-attachments/assets/2328ba86-0335-4db7-81fe-6a861497725e" />

Enter the pyramid and go, North, East, East, North, North. Then exit the pyramid to find the chest

# Isle of Ruins

<img width="672" height="484" alt="ruins 2" src="https://github.com/user-attachments/assets/5b82b4f2-6032-450e-8bc5-b255862b6ba8" />

- Isle of Ruins Like-Like Dig
- Isle of Ruins Bonk Tree
- Isle of Ruins Doylan's Item
- Isle of Ruins Lower Water Cave Chest
- Isle of Ruins Maze Chest
- Isle of Ruins Dodge Boulders Chest
- Isle of Ruins Push Boulder Chest
- Isle of Ruins Outside Doylan's Temple Chest
- Isle of Ruins Outside Mutoh's Temple Chest

# Mutoh's Temple

- Mutoh's Temple 2F Like-Like Maze Chest
- Mutoh's Temple 3F Hammer Chest
- Mutoh's Temple B2 Spike Roller Chest
- Mutoh's Temple B2 Ledge Chest
- Mutoh's Temple B1 Lower Water Chest
- Mutoh's Temple B1 Push Boulder Chest
- Mutoh's Temple B1 Boss Key Chest
- Mutoh's Temple Eox Sand of Hours
- Mutoh's Temple Heart Container Chest
- Mutoh's Temple Dungeon Reward

# Maze Island
[Maze island guide on Zelda Dungeon](https://www.zeldadungeon.net/wiki/Maze_Island)

<img width="590" height="430" alt="maze" src="https://github.com/user-attachments/assets/fd771b45-db0d-468a-a3fd-b7caa253ee7a" />

- Maze Island Maze Chest
- Maze Island SE Dig
- Maze Island NE Dig
- Maze Island NW Dig
- Maze Island Beginner
- Maze Island Normal
- Maze Island Expert
- Maze Island Bonus Reward

# Goal Locations

- GOAL: Beat Bellumbeck
- GOAL: Triforce Door

# Fishing

- Fishing Catch Skippyjack
  - Get pretty rare after getting the big catch lure. The rando will disable the big catch lure until you catch one.
- Fishing Catch Toona
- Fishing Catch Loovar
- Fishing Catch Rusty Swordfish
- Fishing Catch Legendary Neptoona
- Fishing Catch Stowfish
  - Stowfish are a rare additional fish found on Rusty Swordfish. Odds are probably 1/10 per rusty caught.

# Salvage

The treasure maps are numbered the same way as the [zelda dungeon treasure map guide](https://www.zeldadungeon.net/wiki/Phantom_Hourglass_Treasure_Maps)

- Ocean SW Salvage #1 Molida SW
- Ocean SW Salvage #2 Mercay NE
- Ocean NW Salvage #3 Gusts SW
- Ocean NW Salvage #4 Bannan SE
- Ocean SW Salvage #5 Molida N
- Ocean NW Salvage #6 Bannan W
- Ocean NW Salvage #7 Gusts E
- Ocean SW Salvage #8 Mercay SE
- Ocean SW Salvage #9 Cannon W
- Ocean NW Salvage #10 Gusts SE
- Ocean NW Salvage #11 Gusts N
- Ocean SE Salvage #12 Dee Ess N
- Ocean SE Salvage #13 Harrow E
- Ocean SE Salvage #14 Goron NW
- Ocean SE Salvage #15 Goron W
- Ocean SE Salvage #16 Goron NE
- Ocean SE Salvage #17 Frost S
- Ocean SW Salvage #18 Cannon S
- Ocean NW Salvage #19 Gusts NE
- Ocean NW Salvage #20 Bannan E
- Ocean SW Salvage #21 Molida NW
- Ocean SE Salvage #22 Harrow S
- Ocean SE Salvage #23 Frost NW
- Ocean NE Salvage #24 Ruins W
- Ocean NE Salvage #25 Dead E
- Ocean NE Salvage #26 Ruins SW
- Ocean NE Salvage #27 Maze E
- Ocean NE Salvage #28 Ruins NW
- Ocean NE Salvage #29 Maze W
- Ocean NE Salvage #30 Ruins S
- Ocean NE Salvage #31 Dead S