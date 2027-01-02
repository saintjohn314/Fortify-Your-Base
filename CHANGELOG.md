# Changelog

## 9.8.13
- Fixed: the auto restock could leave your workers without supplies for good, most often a botanist without soil or seeds. A slot that had run empty was forgotten as soon as you opened the shelf to look. It stays on the list now. What you take out yourself still comes off it.
- Fixed: looking into a half used shelf lowered the amount it refills to. Just looking changes nothing now.
- Fixed: an item that was off the price list for a moment, or a shelf at a property that loads late, was forgotten for good.
- Fixed: a botanist's mushroom spawn station is restocked too (syringes and grain bags).

## 9.8.12
- Fixed: the auto restock no longer buys the same goods again on every trip when a handler carries them from one shelf to another. What goes to a station is still refilled.
- Fixed: on Schedule I 0.4.9 the ground and whole buildings were missing in the pictures of the security cameras and the town cams whenever you couldn't see them yourself from where you stood.

## 9.8.11
- Fixed: on Schedule I 0.4.8 and 0.4.9 the last public version (9.8.7) logged "Update error: Method not found" about once a second. None of its items were in the shops, the hired crew and the guard didn't come back, and it also kept other mods from loading their things. Thanks RonaldCHB for reporting it.
- Fixed (co-op): friends now see your walls, the wood stove, the Giant Safe and the Prepper Pantry the way you do, with every slot. They used to see a grandfather clock, a small safe with 8 slots and a bare rack. Everyone in the game needs this update.
- Fixed: when you beat a raid and what the raiders took went back on the shelf, a stack of the same thing that was still there disappeared. It's added to the stack now.
- Fixed: somebody who had been knocked down gets up all the way again.
- Fixed: things you already carry show their picture right after loading.
- Fixed: saving before the crew and the guard are back at their posts no longer forgets that you hired them.
- Safer: if a game update takes something away, only the part that needs it stays off instead of the whole mod.
- If you saved with 9.8.7 on the new game version: everything you placed is still there. The hired crew, the guard, sniper rifles and rifle rounds are gone and have to be bought again.

## 9.8.10
- Changed: the piece "Stained Glass" is out of the grand piano's list. The other 113 are all still there.

## 9.8.9
- Fixed: houses with a lot of doors cost a lot of FPS. The moving part of every sliding, barn, French, glass and inside door was searched for again in every single frame. Thanks zoidberg for tracking it down.
- Fixed: with a garage door in your house the game stuttered twice a second.

## 9.8.8
- Works with the new version of the game, Schedule I 0.4.9. It needs S1API (Forked) 3.3.0 or newer, or S1API_048_Temporary, our copy of it. A mod manager installs the copy by itself.
- Still playing Schedule I 0.4.7? Use 9.8.7, the version before this one.
- Fixed: in a new save your own hands stayed invisible when you punched.

## 9.8.7
- Fixed (co-op): your friend sees the Benzies at the trap house every day, and can shoot them. They used to be invisible on a friend's screen after the first time you beat them, while still shooting. The same fix covers raiders and police who had been down once. Everyone in the game needs this update. Thanks RonaldCHB for reporting it.
- Quieter: every sound effect in this mod now plays at 35% volume. Some of them were too loud. Thanks to everyone who said so.
- New: its sounds follow the game's own volume sliders. Turn Master or FX down in Settings and this mod turns down with it, right away.

## 9.8.6
- Fixed: the Benzies at their hideout leave you alone while you are at a property you own, so you can use the Barn in peace. They still fight back if you shoot first. Thanks ghostzero126 for reporting it.

## 9.8.5
- Fixed: prompts and on-screen text no longer show over the loading screen.

## 9.8.4
- Changed: the Sky Fish airship and the Hot Air Balloon Ride are sold by Ray at Ray's Realty now, not at the hardware stores. Stand next to Ray and press 9. Same prices and ranks as before (Block Boss I and Bagman I).
- Changed: 43 of the shop items unlock as your rank goes up instead of all being there from the start (14 at Hoodlum I, 29 at Peddler I). The basics are still there from day one.

## 9.8.3
- Added the Wood Studios Discord link to this page (it never expires).

## 9.8.2
- Fixed: during drive-bys, raids and Benzies fights, a shooter whose gun was hidden (sitting in the car, say) filled the log with "Coroutine couldn't be started ... M1911(Clone) is inactive" errors on every shot. Only a gun in view fires now.

## 9.8.1
- Removed: the jet ski, the ATV and the dirt bike are gone from the mod. If an old save still has one placed, you get its price back once when you load it.
- Fixed: the String Lights icon now shows the lights instead of a yellow square.
- Fixed: item icons now show the item itself, from the front, instead of its back, a blank side or a plain square.

## 9.8.0
- Fixed: before the cartel's first text, the log no longer fills with "Raid: a crew is planning a hit" twice a second. A raid is planned once per raid window and just waits until the cartel shows up. (Found in a player's log: 2,900 lines in one session.)
- Fixed: Nightlife, Turf Wars and the other add-ons now see the real Fortify Your Base version (they were told 9.3.1).

## 9.7.9
- Fixed: no more NullReferenceException from the game's weather update (EnvironmentManager) showing in the log right after a drive-by. When a drive-by car or goon is removed while the game is updating rain on cars and people, that one gets skipped instead of erroring.

## 9.7.8
- Added: Teddy Bear decor at the hardware store ($35). Look at it and press P to change its colour: brown, honey, white, pink, blue, lavender or black.
- Added: house floors can be painted. Look at a floor and press P to switch its finish: oak, walnut, whitewash, grey tile, black and white, grey carpet, red carpet or pink carpet. Shift+P does every floor on the property.
- Added: lights can change colour. Look at string lights, a lamp or a lantern and press P: normal, white, red, pink, purple, blue, green or amber.

## 9.7.7
- Changed: the Sky Fish airship now costs $200,000 and unlocks at Block Boss I.
- Changed: the Hot Air Balloon Ride costs $25,000 and unlocks at Bagman I. The Big Treehouse ($27,000) and the Observatory Dome ($10,000) unlock at Hustler I.
- Removed: the Riptide jet ski. If you own one, it's refunded automatically.
- Changed: Dale's guns at the Guard Shack cost more: Taser $1,000, Revolver $2,000, Pistol $3,000, Shotgun $5,000.
- Changed: savings interest is 0.2% a day (was 1%).

## 9.7.6
- Fixed: installs cleanly with Vortex next to your other Wood Studios mods. The small shared helper files now carry this mod's own name, so Vortex no longer flags them as conflicts and skips the mod. MelonLoader still loads just one copy of each helper.

## 9.7.5
- Drive-by shooters and the shooting range now use the game's real pistol shot instead of a made-up sound

## 9.7.4
- The Benzies' trap house stays empty until Benji is one of your dealers, so a new game no longer gets shot at from it.
- No drive-bys or raids until the cartel's first text.

## 9.7.3
- Prompts now use the game's own interaction prompt: the same key icon, font and place on screen as every other prompt in Schedule I, red with a cross when you can't do it yet (Wood Studios Look 1.3.4, included).

## 9.7.2
- House Builder 1.3.3: Fixed the game's own items (machines, furniture, storage) showing red on House Builder floors in two cases: a house built in a property's yard, outside the property's own placement grid, and a floor laid a few centimetres above the property's floor. Both now get placement spots like upstairs floors do.

## 9.7.1
- Fixed 195 errors in the log on every load: the phone apps' buttons asked S1API for a sprite the game doesn't have. Same buttons, no errors.
- Fixed "Coroutine couldn't be started" errors when the mod put away umbrellas for its people who were switched off at the time (like off-shift officers). They're done once they're back on.

## 9.7.0
- The Wood Arcade cabinet plays on its own screen: you lean in to the machine instead of a full-screen panel (new Fortify Your Base Arcade View, included).
- Wood Studios Look 1.3.3 included.

## 9.6.9
- **Crew Posts (new)**: put your crew where you want them. Look at a crew member and press Y: they follow you. Walk to a spot and press Y again and they stand guard there, facing the way you face. While they follow you, press K at each spot to make a patrol route (2 to 12 stops) and they walk it in a loop. L lets them roam around the hangout again. Each crew member keeps their own post or route, saved with your game. No more crew popping up in random spots. Keys can be changed in MelonPreferences.cfg (FortifyCrewPosts).
- House Builder 1.3.2 included: fixed invisible walls: the old tree-clearing code could make the game's trees vanish on some graphics cards while their trunks still blocked you, so trails had spots you couldn't walk through. It now uses the same safe tree clearing as the other Wood Studios mods.
- Wood Studios Look 1.3.1 included.

## 9.6.8
- House Builder 1.3.1 included: new surfaces made in Blender (oak plank floors, lap siding, drywall, polished concrete, shingles), no more sandy or cloudy floors and walls, and light brightness moved to B so it doesn't clash with Shift + right-drag.
- Panic Room 1.1.0's bookshelves snap flush into House Builder walls for hidden rooms.
- Wood Studios Look 1.3.1 included.

## 9.6.7
- House Builder 1.3.0 is included and is now the house kit. Fortify's own house pieces (foundation, house walls, floors, stairs, roof) aren't sold any more, so building a house always uses House Builder, which works on every property you own. Houses already built with Fortify's pieces still stand.
- House Builder 1.3.0: Shift + drag a whole floor on any storey, Shift + right-drag to pick up an area, Ctrl+Z to undo, and a new Glass Roof, Glass Floor and Atrium Skylight.
- Wood Studios Look 1.3.1 included.

## 9.6.6
- Fixed: in co-op your online balance could keep going negative. Auto restock and auto-pay ran for every player, so an empty slot or a wage could be paid twice. Only the host runs them now.
- The placeable Big Treehouse is retired (any one you placed is refunded automatically). There's now one treehouse in a fixed spot behind the RV: get the Treehouse Hideout mod.
- Wood Studios Look 1.3.1 included.

## 9.6.5
- Better textures: Wood Studios Look 1.3.0 (WoodStudios.Look.dll, included) gives the models proper surfaces: wood grain, brushed metal, fabric, leather, stone, brick, plank floors and tiles, with real depth under the light, instead of flat colours. Big surfaces tile at real-world size so nothing looks stretched. It costs under 1 FPS and turns itself off if you have Schedule 2.

## 9.6.4
- Discard all (D) makes no sound.

## 9.6.3
- Smoother Customize Appearance screen.

Older changes are listed on the Nexus page.
