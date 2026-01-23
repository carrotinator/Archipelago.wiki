Phantom Hourglass now has a map tracker in UT, thanks to @palex00, @catzador and @carrotinator! Requires tracker version [v0.2.25](https://github.com/FarisTheAncient/Archipelago/releases/tag/Tracker_v0.2.25) or later.

## Yaml settings for UT
There are three new yaml settings for customizing what the tracker shows:
### ut_smart_keys
Used to be on by default, but can now be disabled! If keys and pedestal items are vanilla or in your own dungeon, UT will treat them as in logic if you can reach all possible chests they can be in. Great for seeing how much of a dungeon you can realistically complete before entering it!

### ut_events
Lets you choose if you want UT to show events or not. Has an option for only showing events not tied to locations. 

### ut_blocked_entrances_behaviour
Ever tried boarding a boat, but you don't have the correct sea chart? Later you find that sea chart, but don't remember where it connected to? This option allows you to customize how to handle those types of entrances in the tracker. 
- mark_on_check: blocked entrances are permanently marked on trying to enter them.
- mark_on_pass: blocked entrances are only marked on actually traversing them.
- unmark_when_opened: entrances are marked when checked, but when you unlock the requirements for traversing them they are unmarked again!

## `/get_logical_path` features
`/get_logical_path` is a useful ut command for entrance randomizer. It will pick a shortest path and list what entrances you need to go through to reach a given location, entrance or region provided they are in logic. It takes advantage of small shortcuts you unlock during your game, and map warp destinations after you've used them once. You can toggle shortcut behavior in your `host.yaml`.
Most islands and dungeons have several aliases for simpler traversal.

## Map icon Hiding
This allows the apworld to hide icons on the map tracker that it doesn't want it to show. It will hide unrandomized entrances and interior locations who's entrances have been randomized, as well as events if you disable them in the yaml. Not doing the proper setup causes entrances and locations to stack on top of each other and be difficult to select in the map view, and shows a bunch of busy useless entrances when not playing entrance randomizer.

You can check the code changes in [this pull request](https://github.com/FarisTheAncient/Archipelago/pull/114)

## Legacy Setup Instructions for tracker v0.2.24.1
1. Get the latest version of tloz_ph.apworld and put it in archipelago/custom_worlds
2. Get [this specific version of universal tracker](https://github.com/FarisTheAncient/Archipelago/releases/tag/Tracker_v0.2.24.1) and put it in archipelago/custom_worlds
3. Download [TrackerClient.py](https://github.com/user-attachments/files/24471143/TrackerClient.py).
4. Open your tracker.apworld with any zip editor, and replace it's TrackerClient.py with the one you just downloaded.
5. Done! Now you can launch UT as usual through the archipelago launcher.
