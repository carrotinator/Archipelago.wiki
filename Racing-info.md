[Dragonrrod's Competitive Ruleset for Archipelago](https://docs.google.com/document/d/1LZG3a-30ruljCvNvZsnYfN9M1ID9W0gdfAtjVxBlcls/edit?usp=sharing)

# Baseline Rules
- Don't share game information with other players while playing, or gain information from other players like watching their streams.
- You may use whatever control scheme you're comfortable with, including controller patches.
- No savestates, emulator speedup or other emulator abuse, with one exception:
- You may use a boat speed cheat with a hotkey to toggle the cheat menu. Address is `021FA0A4` in `ARM7 system bus`, with default max speed being `0x200`.
- You may not strategically disconnect from the client/server. If it happens by accident, don't move until it connects again. Client crashes disconnect the client and require restarting it.
- Abusing bugs in the randomizer is frowned upon. If you find something that can spoil races, let @Carrotinator know so it can be patched
- Trackers are always allowed.
- Be nice, races are friendly places.
- If hosting locally, don't use your server admin privileges to break the spirit of the game.
- Time starts on clicking `Adventure` from the title sceen. Timing ends on final hit to Bellum, or completion of Archipelago goal. Archipelago sends it's Bellum goal on entering the credits.

# Glitchless ruleset
- <u>No</u> hammer clipping
- <u>No</u> Bombchu Camera Lock
- <u>No</u> Out of Bounds
- <u>No</u> Clipping through walls
- <u>No</u> despawning arrows to shoot through walls
- Rolling to move the camera to hit switches is <u>allowed
- Having the boomerang pick up things through walls is <u>allowed
- Killing enemies in creative ways is <u>allowed
- Hitting switches in creative ways is <u>allowed
- Going out of logic is <u>allowed
- Savescumming, savewarping and death abuse is <u>allowed

list of rando-relevant [tricks and glitches](https://github.com/carrotinator/Archipelago/blob/main/worlds/tloz_ph/docs/tricks_and_skips.md)

# Racing Template
[tloz_ph race template 1.yaml](https://github.com/user-attachments/files/23542472/tloz_ph.race.template.1.yaml)
- 3 specific dungeons, others are excluded
- Metals spawn bellumbeck
- Duplicate hammer, grapple, shovel and boomerang
- Starting hint for SW Sea Chart
- Small keys/boss keys in own dungeon

## Discouraged settings for competitive
- Boss shuffle, because dying/savewarping in a boss room will respawn you at their vanilla dungeon, not their randomized one.
- Overworld transition plando, jumping into loading zones usually sends you to their vanilla connection.

# If Streaming
- Show both DS screens, your bizhawk client and the corner of the screen that shows bizhawk stuff happening, like toggling the cheat menu
- Make sure game audio is being streamed
- We'll probably use [racetime.gg](https://racetime.gg/archipelago)

# Checklist
- Have you read the rules/settings for the race?
- Have you set up boat cheats correctly?
- Are you using save slot 1? (some check backups only work in slot 1 for now)
- Do you know how to warp to start? (open the collection screen, swap the screens, exit and enter any loading zone)
- Have you set hotkeys for microphone and cheat toggle?
- Have you set up your in game time to accommodate beedle? Masked beedle spawns from 10pm to midnight on weekdays, and 10am to midday on weekends.