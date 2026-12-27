---
layout: post
author: JayDi85
title: Friends lists, reworked images, Future Sight render, and 64 new cards
---
New release introduces Friends and Ignore lists with visual highlighting across the client, improved lobby and other user lists all around the app, a major rework of card images storage and downloads (with a collection verification & migration wizard, deck image checks, live card download and refresh), the Future Sight card render style, and three new mechanics — Assimilate, Dilemma, and Paradigm. It also completes major engine reworks for double-faced cards, meld, mutate, enters-the-battlefield counters, AI rollbacks, better third party decks import, updated cubes, and server stability, alongside 64 new and enabled cards and 600+ directly fixed cards (5,000+ cards affected by engine and ability fixes).

[▶ Watch Release 1.4.64 Trailer](https://xmage.today/X/XMage-1.4.64-Release-Trailer.mp4)

<img width="700" height="394" alt="03-release-bento-all-in-one" src="https://github.com/user-attachments/assets/45a02479-c2ed-494d-8635-342cdacef13a" />

😍 If you like the project, you can [support it on Patreon](https://xmage.today/#donate).

🛠️ If you find any bugs or have ideas for new features or changes, report them on [GitHub](https://github.com/magefree/mage/issues).

## Friends and Ignore management
* added My Friends dialog to view, search, and modify friends and ignore lists (opened from the main menu, same as ignore list before, per server and client-side — old chat commands are now removed);
* <img width="665" height="587" alt="Снимок экрана — 2026-12-26 в 02 34 26" src="https://github.com/user-attachments/assets/72cb2afe-5e2f-4fbb-a59a-1c9f5e5865a0" />
* added right-click menu in all user lists to quickly modify friend/ignored status;
* added chat indicators in all chats to mark your friends and ignored users with red/green icons;
* <img width="486" height="148" alt="Снимок экрана — 2026-12-26 в 02 29 40" src="https://github.com/user-attachments/assets/6e7921f2-0e64-4d2c-9233-132225f738fe" />
* added tables/users highlighting by status with red/green colors, e.g. in lobby;
* <img width="530" height="162" alt="Снимок экрана — 2026-12-26 в 02 36 15" src="https://github.com/user-attachments/assets/9e6b53dd-b35c-4643-a8dc-03a1ecd9307a" />
* improved lobby with all/friends tabs, quick user search, and friends online status;
* <img width="390" height="173" alt="Снимок экрана — 2026-12-26 в 02 39 56" src="https://github.com/user-attachments/assets/89b5aac5-1e6f-4955-8e32-15c7d0d30ba9" />
* added friends-only table filter to show tables with your friends only;
* increased max limits to 999 records per list;

Other GUI improvements:
* fixed bad column sizes and order in tables all around including lobby, waiting table, tourney, etc.;
* fixed many bugs with wrong table rendering and missing data/buttons/icons;
* reworked waiting table dialog for better chatting and user info search, added Hi-DPI support;
* <img width="692" height="418" alt="Снимок экрана — 2026-12-26 в 02 50 01" src="https://github.com/user-attachments/assets/5214d29a-aab3-4012-8f91-f7dab4c98a76" />

## Images collection wizard, diagnostics, and deck files checker
* reworked images storage, made it safer, more stable, optimized, and fully compatible with old collections;
* added Images Collection Storage and Diagnostics wizard - offline tools to verify, fix, move/copy, merge multiple collections into one, and convert files/storage;
* <img width="700" height="473" alt="Снимок экрана — 2026-12-26 в 11 04 12" src="https://github.com/user-attachments/assets/8d87bd40-1d31-4a0c-8688-d004499e2043" />
* added a dozen diagnostic tools to check user image collections:
  * disk free space check;
  * collection comparison before switch or merge;
  * broken files and zips, wrong file formats, including deep scan to make sure images really work;
  * path safety checker including bad user names, temp or download folders, restricted write access, etc.;
  * duplicate card images, mixed formats and storages, outdated files, etc.;
  * missing mana symbols;
  * most of the problems have auto-fix routines and recommendations;
* added deck files checker to search all user decks for unknown cards or missing images, including fast download (can be called from deck editor or download images dialog);
* <img width="700" height="457" alt="Снимок экрана — 2026-12-26 в 11 09 14" src="https://github.com/user-attachments/assets/cfc8a563-9b14-4228-b759-a9d28fbbe682" />
* now all images are stored in the user's folder by default and safe on system/Java updates, including automatic backup/recovery of images settings;

## Download images and used cards tracker
* added live used-cards missing tracker, so you can quickly download missing images from the main menu, images wizard, or download dialog at any time in the game, draft, or deck editing;
* <img width="298" height="160" alt="Снимок экрана — 2026-12-26 в 11 11 30" src="https://github.com/user-attachments/assets/b8f5855b-aaaf-4257-a935-4c9135eea9ff" />
* <img width="278" height="275" alt="Снимок экрана — 2026-12-26 в 11 12 12" src="https://github.com/user-attachments/assets/6b22afdf-83fe-4a8c-9277-4d850215aa37" />
* improved download images dialog with some dynamic hints and quick scans;
* <img width="700" height="388" alt="Снимок экрана — 2026-12-26 в 11 10 46" src="https://github.com/user-attachments/assets/b5b793e7-94b4-40bf-9add-f4e009b47f4d" />
* significantly improved performance for image downloading, loading, saving, and checking;
* fixed tons of bugs with broken files, data loss, download freezes, Scryfall, etc.;
* fixed bugs with GUI updates, so all downloaded images will be immediately visible in current games and deck editors (the same is true for images collection change — no need to restart the app to apply new settings);

## Future Sight card render
Added a new Future Sight card render style for original Future Sight cards and reprints (#16428), with curved mana slots and full support for split cards, Sagas, Classes, and full-art lands. You can also force it for all cards in Preferences -> GUI Images.

## New mechanics: Assimilate, Dilemma, and Paradigm
* Assimilate - implemented the Assimilate mechanic with 8 Star Trek and Star Trek Commander cards (Borg Queen, Perfection Manifest, The Borg Queen, The Best of Both Worlds, Borg Cube, and more, #16056);
* Dilemma - implemented the Dilemma mechanic with 9 Star Trek cards and AI support for opponent-chosen modes (Captain Benjamin Sisko, Seven of Nine, Gabriel Lorca, Mirror Menace, The Caretaker, and more, #16891);
* Paradigm - implemented the Paradigm mechanic with GUI card hints and enabled 5 Secrets of Strixhaven cards: Decorum Dissertation, Echocasting Symposium, Germination Practicum, Improvisation Capstone, and Restoration Seminar (#16970, #14329);

## Double-faced cards, Meld, and Mutate rework
Completed the rework of double-faced cards, meld, and mutate support across the engine and 100+ cards (#16957, #16943, #14979, #14061, #14099):
* Double-faced cards - fixed entering transformed for MDFCs, blink return sides, back-face characteristics and conditional mana when cast transformed/converted/at night, Daybound ETB, Disturb graveyard replacement, cast-status tracking, and ETB effects/counters/attachments (#11759, #14312, #15216, #16702);
* Meld and Mutate - fixed blinking, returning, exiling, and dies triggers moving both halves of melded permanents and all cards of mutated piles across 40+ cards (example: Cloudshift, Flickerwisp, Undying Evil, Luminous Broodmoth, Kaya's Ghostform, Kresh the Bloodbraided, Gift of Immortality, #12084, #14979, #12545);
* Face down - fixed turning meld, mutate, double-faced, and already face-down permanents face down (example: Ixidron, Illithid Harvester, Vesuvan Shapeshifter, Wall of Deceit, #11191, #15474);
* Commanders - added full support for mutated, melded, and phased-out commanders, including combat damage tracking (example: Deflecting Swat, Brisela, Voice of Nightmares, Tevesh Szat, Doom of Fools, #15145, #5103);
* GUI and deck editor - fixed missing back-face preview for double-faced cards, added melded back-face preview, and fixed deck editor search ignoring back faces (#15649);

## Enters-the-battlefield counters rework
Reworked entering counters into a single enters-the-battlefield event across 120+ cards (#16949):
* fixed duplicated triggers, wrong counter counts, and broken combos with ETB counters and counter replacement effects (example: All Will Be One, Animation Module, Doubling Season, Hardened Scales, Indominus Rex, Alpha, Vorinclex, Monstrous Raider, #13918, #13930);
* fixed counters persisting on cards prevented from entering the battlefield, and fixed effect-only modifiers like Doubling Season wrongly modifying counter costs, Blight, and Saga turn-based lore counters (#11154);

## Engine stability, rollbacks, and AI improvements
* bookmarks and rollbacks: reworked bookmarks and rollbacks (#16913) - improved AI cost payment handling and cancellation (#16799), fixed server memory leaks and broken player undo/replays (#6941, #16818), and fixed combat undo bugs (Crawlspace, Mirri, Weatherlight Duelist, Palace Guard);
* stability and game state isolation: fixed server crashes on mana cards (#11490), cross-game corruption on clash/adventure/vengeance/shuffle spells, and wrong UUID identity comparisons across 20+ cards and engine classes (#4407);
* AI: fixed illegal targets/modes when casting opponent's spells (#14120, #16923), improved toughness-based combat damage evaluation (Doran, the Siege Tower, #7749), and fixed errors on non-tapped mana abilities (#16833) and multiplayer forced blocks (#15982, #16740);
* game: added infinite loop detection and automatic draw on mandatory infinite mana triggers (CR 733.4, example: Caged Sun as a land, #11357);
* game: improved deterministic engine in library shuffles and random discards (#16823, #16810);

## Other
* deck: updated MTGO Vintage Cube to December 2026 and The Pauper Cube to October 2026, fixed some missing cards;
* deck: fixed clipboard import of XMage, MTGA, Deckstats, and MTGGoldfish deck lists (#14422, #7037);
* deck: added 5 new promo sets (PWCS, PJSC, PR23, P30T, RFIN) and 400+ missing reprints across SLD and 15 other sets (#16881);
* deck: updated Commander banlist (unbanned Griselbrand and Sylvan Primordial), Commander Bracket guidelines (added Fast-Mana Game Changers group and updated Bracket 3-4 limits), and B&R lists for Pioneer, Modern, Legacy, Vintage, Premodern, Oathbreaker, Centurion, and Duel Commander (#16895, #16965, #13884);
* deck: fixed .dck deck import for cards with "-" in their collector number (#16927);
* draft: fixed Zendikar Rising booster generation with MDFC slots;
* GUI, game: added card hints showing life lost by all players this turn across 15+ cards and emblems (Archfiend of Despair, Bloodchief Ascension, Wound Reflection, Y'shtola, Night's Blessed, etc.) and fixed missing exile logs for spells and transformed permanents;
* game: implemented players last known information (CR 800.4i) for 25+ cards checking permanents, hands, graveyards, or Curses of players who left the game (example: Cavern-Hoard Dragon, Battle Angels of Tyr, Curse of Surveillance, #16937, #14028), and fixed players who left still being counted in token creation, voting, and myriad (#16751, #16729, #16730, #16728);

## Ability fixes
* Adventure, Omen, and cast-from-exile/graveyard effects - fixed casting sorcery halves and multi-part spells during resolution across 15+ cards (example: Scholar of the Lost Trove, God-Eternal Kefnet, Dungeon of the Mad Mage, Bilbo, Thief in the Night, Ogre Battlecaster, Vault 112: Sadistic Simulation, Wizard's Spellbook, #16884, #12229, #12230, #16917);
* Aftermath - fixed offering the aftermath half when casting a split card from a non-graveyard zone (example: Cut // Ribbons);
* Airbend - fixed airbending spells on the stack and compatibility with DFC, multi-part, meld, mutated, and exile-cast cards (example: Aang, Swift Savior, Squee, the Immortal, #16760);
* Alternative costs and playable calculations - fixed playable checks with cost modifications and alternative mana, enforced single alternative cost (CR 118.9a), fixed canceled/free cast logs (#11369), and fixed zero-mana "tapped for mana" triggers (example: Gaea's Cradle with Fertile Ground, #15362);
* Attaching and Auras - fixed rollback/zone-change corruption on attaching effects (Animate Dead, Dance of the Dead, #7228) and fixed non-Aura permanents staying attached on SBA (#16957);
* Block restrictions - fixed game crash when removing invalid blockers (#16738, #16471);
* Casting or activating opponent's cards - fixed playable status, protection checks, wrong player checks, and alternate mana payments (Delve, Convoke, Improvise, Offering, Assist, Emerge, Collect evidence) across 15+ cards and effects (example: Valgavoth, Terror Eater, Gonti, Lord of Luxury, Xantcha, Sleeper Agent, Fires of Invention, Gurmag Angler, #16737, #16113, #13211, #16923);
* Choose a card name - fixed missing alternative names from the other side of multi-part cards (example: Meddling Mage, Unmoored Ego);
* Copied spells - fixed copied Adventure, Cipher, self-exiling, Plot, and Vengeance spells triggering card-exile abilities, encoding, or staying on the stack (example: Bonecrusher Giant, Hands of Binding, Restock, Aven Interrupter, Hela, Mistress of Darkness);
* Cost modifications and {X} costs - fixed self cost increases applying after reductions, generic cost reduction on color-restricted {X} costs (Drain Life, Soul Burn, Crypt Rats, #16922, #16916), minimum-X reduced-only casts (Mind Grind), and Waterbend {X} with alternative costs;
* Delve - fixed copied cards with delve losing their dedicated exile zone (example: Soulflayer, Murktide Regent);
* Each player discards / sacrifices - fixed 25+ cards discarding or sacrificing sequentially instead of simultaneously and ignoring prevented discards (example: Pox, Syphon Mind, Flux, Fraying Omnipotence, #12367);
* Entering tapped - fixed entering tapped wrongly triggering "becomes tapped" abilities across 12+ cards (example: Attentive Sunscribe, Deeproot Pilgrimage, #16847);
* Fight and excess damage - fixed fighting and excess-damage cards dealing only lethal instead of full damage, ignoring prevention/doubling, and ignoring deathtouch from departed/phased-out sources (example: Plow Through, Contest of Claws, Nahiri's Warcrafting, The Last Agni Kai, Rhino's Rampage, #16849, #13981);
* Foretell - fixed cost reductions not applying to {X} spells (Dream Devourer, Ethereal Valkyrie) and fixed players being able to look at an opponent's foretold cards (#16991);
* Madness and Mayhem - fixed DFC/Adventure triggers and skipped mandatory additional costs in Madness, and fixed casting declined-madness cards with Mayhem (#14107);
* Mana abilities and mana pool - fixed mana abilities activating again to pay for themselves (CR 605.3c, Three Tree Mascot, #16833) and fixed floating mana losing source types when its permanent changes (Myr Superion);
* Mana value - fixed 17 cards checking the card's mana value instead of the permanent's last known information (example: Aether Mutation, Divine Offering, Jolted Awake, #16807);
* Miracle - reworked to support granted miracle abilities and fixed game freezes, alternative-cost combos, skipped untap resets, and draw-from-bottom interactions (#11734);
* Non-targeting choices - fixed effects wrongly rejecting hexproof or protected choices (example: Comet, Stellar Pup, Hans Eriksson, Proliferate, #13212);
* Overload - fixed overloaded spells with multiple effects only applying the first effect (example: Rise and Shine, #16448, #16120);
* Return to battlefield triggers - fixed returning sacrificed cards moved to a hidden zone like a library (CR 400.7e, example: It That Betrays with Rest in Peace);
* Roles - fixed player choice when two or more controlled Roles attach at the same time (#15412, #15360);
* Rooms - fixed Room effects staying active while face down (#16874) and fixed cast Rooms missing ETB triggers (#16957);
* Sacrifice this triggers - fixed wrong triggers on face-down permanents, lost abilities, or control changes (#16814, #12847);
* Saga - fixed Doubling Season doubling turn-based lore counters (#11154) and fixed lore counters, sacrifice, read ahead, and final-chapter triggers not checking actual chapter abilities (Historian's Boon, Tom Bombadil);
* Target restrictions - fixed target legality and secondary-target restriction checks across 12+ cards (example: Goblin Welder, Gaea's Blessing, Quandrix Command, Daring Thief, Searing Blaze, Puca's Mischief, Lodestone Bauble, #16923, #13363, #13580);
* Valiant - fixed failing to trigger if an opponent or previous controller targeted the creature earlier that turn (#16798, #16797);

## Card fixes
* Grouped fixes across multiple cards:
  - fixed 10+ cards with double-faced/mutate return, transform, and cast-status bugs (example: Optimus Prime, Hero, Accursed Witch, Containment Priest, Golden Guardian, Loyal Cathar, Myth Unbound, Opal Palace, Essence Flux, #16957, #14979);
  - fixed 4 cards showing draw/reveal replacement dialogs before replacement order selection (Abundance, Archmage Ascension, God-Eternal Kefnet, Inquisitor Eisenhorn);
  - fixed 4 cards whose delayed triggers fizzled when the targeted creature died or left the battlefield (Waltz of Rage, Mage Hunters' Onslaught, Rakalite, Rocket Launcher, #16885, #16886);
  - fixed 3 cards not copying multiple counter types added at the same time (Aragorn, Company Leader, Bold Plagiarist, Captain Marvel, Apex Avenger, #16949);
  - fixed 3 type-changing Auras keeping old types or creature subtypes (Fowl Play, Reprobation, Swift Reconfiguration, #16869);
  - fixed 3 cards with copied-spell exile/counter bugs (Guile, Shell of the Last Kappa, Synthesis Pod);
  - fixed 2 cards allowing X=0 on activated abilities (Gogo, Master of Mimicry, Ludevic, Necrogenius) and 2 intervening-if triggers firing without meeting their condition (Gruul Scrapper, Persistent Marshstalker, #16850, #16861);
* Biorganic Carapace - fixed that it triggered on any combat damage instead of combat damage to a player (#16843);
* Boros Strike-Captain - fixed that exiled cards could not be played (#16778);
* Callous Oppressor - fixed that untapping and retapping it could regain control of the previously stolen creature;
* Chandra, Acolyte of Flame - fixed creating two separate end-step sacrifice triggers instead of one (#16844);
* Cosmos Charger - fixed that opponents could foretell cards during your turn (#16923);
* Doubling Season - fixed that lands entering with counters were not doubled (example: Urza's Saga, Dark Depths);
* Fanatic of the Harrowing - fixed that discarded cards were revealed before other players chose (#16887);
* Feeding Grounds - fixed missing +1/+1 counters on chaos (#8375);
* Glittering Lion, Glittering Lynx - fixed damage prevention breaking when another copy was in play;
* Hellfire - fixed dealing no damage if no creature died (#16851);
* Jade Monolith, Mutated Cultist - fixed unused effects not expiring at end of turn;
* K'rrik, Son of Yawgmoth - fixed allowing 2 life payments for color-restricted {X} costs (#16922, #16916);
* Krovikan Vampire - fixed tracking damaged creatures across copies, zone changes, control changes, and melded or mutated permanents (#16985);
* Lathril, Blade of the Elves - fixed counting herself among the ten tapped Elves (#16821);
* Mind Swords - fixed caster's chosen cards not being exiled (#13846);
* Molten Man, Inferno Incarnate - fixed leaves-the-battlefield trigger not sacrificing a land (#16857);
* Necromaster Dragon - fixed opponents milling even when {2} was declined (#16859);
* No Witnesses - fixed players not investigating when nobody controlled any creatures (#16860);
* Protective Sphere - fixed not working or randomly failing;
* Qasali Ambusher - fixed casting with flash for mana and failing to cast free later in combat (#6842);
* Rowan, Scion of War - fixed cost reduction increasing from life lost after her ability resolved (#16916);
* Shields Up! - fixed stationed Spacecraft not getting the +1/+1 counter (#16865);
* Soul Burn - fixed wrong damage and life gain under cost modifiers (#16922, #16916);
* Strongarm Tactics, The Death of Gwen Stacy - fixed empty-hand handling;
* Volatile Arsonist - fixed attack trigger missing player and planeswalker targets (#16870);
* Wheel of Misfortune - fixed AI choosing numbers that dealt lethal damage to itself (#7745, #13761, #16355);

## New cards
* Total new cards: 64 (59 newly implemented + 5 enabled Paradigm cards);
* Star Trek - added 19 new cards;
* Star Trek Commander - added 14 new cards;
* Doctor Who:
  * Rassilon, the War President
  * River Song's Diary
* Duskmourn: House of Horror Commander:
  * Aminatou, Veil Piercer
* Ice Age:
  * Spoils of War
* Marvel Super Heroes Commander:
  * Hercules, Olympian Hero
  * Hulk's Thunderclap
  * Molecule Man
  * Photon, Mighty Marvel
  * Puppet Master, String Puller
  * Reed Richards, Smartest Man
* Modern Horizons 3 Commander:
  * Desert Warfare
* Mystery Booster Commander Edition:
  * Rikala, Homarid King
* Nauctis: The Sunken Realm Commander:
  * Turbulent Fields
* Secret Lair Countdown:
  * Beta Ray Bill
  * Doctor Strange, Master of Magic
* Secret Lair Drop:
  * Baron Vladimir Harkonnen
  * Chani, Blade of Sietch Tabr
  * Mohiam, Imperial Truthsayer
  * Muad'Dib, Prophet Foretold
  * Padishah Emperor Shaddam IV
  * Paul Atreides, Ducal Heir
  * Princess Irulan Corrino
  * Reverend Mother Jessica
  * Shai-Hulud
* Secrets of Strixhaven:
  * Decorum Dissertation
  * Echocasting Symposium
  * Germination Practicum
  * Improvisation Capstone
  * Lorehold, the Historian
  * Restoration Seminar
* The Hobbit:
  * Bifur, Melodic Rider

Full change history available on GitHub as [commits history](https://github.com/magefree/mage/commits/)
or as [wiki page](https://github.com/magefree/mage/wiki/Release-changes)
