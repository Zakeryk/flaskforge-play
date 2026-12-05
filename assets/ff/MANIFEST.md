# public/assets/ff manifest

Painted ChatGPT art (thick outline, cel shading). Names verified by eye 2026-11-25 (relics/, equipment/, claims/, cards/ renamed to what they show; enemies2/ + decor/ were already right).
The game draws these through the packed atlas `public/assets/ffa/` (2 WebP pages, q85, ~3.1 MB; `npm run atlas:ff` = tools/build_ff_atlas.py); mapping in src/ui/ff.ts.

## cards/  (12): collection cards (back, common/rare/epic/legendary/cursed frames + the 26 Nov collection kit)
card_back + frame_common/rare/epic/legendary re-cut 26 Nov from art/src/collection_kit.png by art/src/recut/kit5_cut.py
(frames: open window, name ribbon at +0.2h, gem foot; card h = w x 1.44). frame_cursed is the older set.
- card_back.png: purple card back, gold flask crest (pack opening; loaded on its own as `card_back`)
- frame_common.png / frame_rare.png / frame_epic.png / frame_legendary.png: rarity frames (`card/<rarity>`)
- frame_cursed.png
- card_locked.png: grey card, bottle silhouette + padlock (`card/locked`, unowned codex cards)
- pack_sealed.png / pack_open.png: sealed + torn-open card pack (`card/pack_sealed|pack_open`: Cork's Curios + pack opening)
- codex_book.png: strapped purple codex book (`card/codex_book`, CODEX header)
- new_tag.png: pink corner tag with a star (`card/new_tag`, NEW on fresh cards)
- icon_strip_8_tiny.png: strip of 8 tiny element/reaction icons (needs a re-cut, too small to use)

## claims/  (27): claim / redeem UIs: gumball machine, capsules, toys, chests, scratch cards, claw + slots, mail, calendar
- toy_boat.png
- toy_duck.png
- toy_yoyo.png
- mail_open.png
- toy_rocket.png
- mail_closed.png
- capsule_open.png
- claw_machine.png
- scratch_card.png
- capsule_closed.png
- chest_gold_open.png
- chest_wood_open.png
- gumball_crank_1.png: gumball machine, crank frame 1 (1-4 = crank turn anim)
- gumball_crank_2.png
- gumball_crank_3.png
- gumball_crank_4.png
- toy_plush_flask.png
- chest_trio_small.png: 3 small closed chests (wood, silver, gold) in one image; lane chest = left third
- toy_kaleidoscope.png
- toy_windup_flask.png
- chest_silver_open.png
- daily_calendar_bar.png: 7-day login calendar bar
- toy_cauldron_plush.png
- slots_and_wheel_pair.png: slot machine + prize wheel in one image (needs split)
- scratch_card_revealed.png
- toy_top_musicbox_pair.png: 2 toys in one image: spinning top + music box (needs split)
- toy_slimeball_robot_pair.png: 2 toys in one image: slime ball + wind-up robot (needs split)

## consumables/  (24): run consumables (one-shot items)
- magnet.png
- compass.png
- brass_key.png
- gem_shard.png
- glow_bomb.png
- hourglass.png
- rage_brew.png
- coin_pouch.png
- frost_bomb.png
- map_scroll.png
- reroll_die.png
- star_candy.png
- clover_vial.png
- mystery_egg.png
- slime_snack.png
- cursed_skull.png
- ember_pepper.png
- skeleton_key.png
- smoke_pellet.png
- healing_tonic.png
- glow_honeycomb.png
- golden_feather.png
- shield_draught.png
- bottled_lightning.png

## decor/  (24): colony decor props (also used as lane obstacles: mushroom_cluster, geode, lamp_post, signpost, campfire, garden_arch)
- rug.png
- bench.png
- geode.png
- banner.png
- trophy.png
- mailbox.png
- pet_bed.png
- armchair.png
- campfire.png
- fountain.png
- signpost.png
- bookshelf.png
- fish_tank.png
- lamp_post.png
- music_box.png
- telescope.png
- toy_chest.png
- wall_clock.png
- garden_arch.png
- potion_shelf.png
- lantern_string.png
- cauldron_planter.png
- flaskling_statue.png
- mushroom_cluster.png

## elements/  (18): 9 elements: <el>_badge = brass medallion icon, <el>_potion = painted T2 potion
- bile_badge.png
- gale_badge.png
- gilt_badge.png
- mire_badge.png
- volt_badge.png
- bile_potion.png
- brine_badge.png
- frost_badge.png
- gale_potion.png
- gilt_potion.png
- mire_potion.png
- volt_potion.png
- aether_badge.png
- brine_potion.png
- cinder_badge.png
- frost_potion.png
- aether_potion.png
- cinder_potion.png

## enemies/  (11): enemies batch 1 + the 5 bosses (king_slime, ironclad_golem, volt_weaver, mirror_alchemist, arch_homunculus)
- slime.png
- jar_crab.png
- mushroom.png
- soot_imp.png
- cog_golem.png
- frost_bat.png
- king_slime.png
- volt_weaver.png
- ironclad_golem.png
- arch_homunculus.png
- mirror_alchemist.png

## enemies2/  (12): enemies batch 2
- geode_bat.png
- steam_imp.png
- moss_snail.png
- anchor_crab.png
- eel_lantern.png
- gear_beetle.png
- pollen_wisp.png
- crystal_crab.png
- quartz_golem.png
- thorn_sprout.png
- barnacle_blob.png
- piston_knight.png

## equipment/  (32): gear: caps, corks, shells (flask bodies), packs, runes, trinkets, crafting mats
- mat_cog.png
- pack_jar.png
- cap_beret.png
- mat_herbs.png
- mat_ingot.png
- rune_bile.png: green leaf rune
- rune_volt.png
- cork_plain.png
- mat_nectar.png
- pack_wings.png
- rune_brine.png
- rune_frost.png
- shell_rune.png: flask shell with blue rune glass
- cap_feather.png
- cap_goggles.png
- mat_crystal.png
- rune_aether.png
- rune_cinder.png
- shell_glass.png
- trinket_key.png
- pack_satchel.png
- shell_copper.png: flask shell with copper bands
- trinket_bell.png
- trinket_moth.png
- mat_moth_wing.png
- shell_crystal.png
- cap_crown_pair.png: 2 pieces in one image: jeweled tiara + small crown (needs split)
- trinket_pebble.png
- mat_glass_scrap.png
- trinket_compass.png
- glass_chip_fragment.png: bad cut: corner of a glass shard (unused)
- glass_shard_fragment.png: bad cut: part of the glass scrap pile (unused)

## fx/  (32): white/grey cast fx, tinted in game
- fx_0.png: lightning bolt (0-3 grow)
- fx_1.png
- fx_2.png
- fx_3.png
- fx_4.png: blob shot
- fx_5.png: blob shot (stretched)
- fx_6.png: splash
- fx_7.png: big splash
- fx_8.png: comet streak T2 (8-11 grow with tier)
- fx_9.png
- fx_10.png
- fx_11.png
- fx_12.png: beam strip
- fx_13.png: small wave strip
- fx_14.png: droplet
- fx_15.png: pebble/drop
- fx_16.png: big wave crest
- fx_17.png: triple comet barrage (17-20)
- fx_18.png
- fx_19.png
- fx_20.png
- fx_21.png: impact burst
- fx_22.png: big explosion
- fx_23.png: small burst pair
- fx_24.png: star hit (24-26 grow)
- fx_25.png
- fx_26.png
- fx_27.png: sparkle cluster
- fx_28.png: sparkle glow
- fx_29.png: glow orb + sparkles
- fx_30.png: vortex swirl
- fx_31.png: flame ring frame

## pets/  (16): pet companions, 4 species x 4 evolution forms
- gilt_1.png
- gilt_2.png
- gilt_3.png
- gilt_4.png
- soot_1.png
- soot_2.png
- soot_3.png
- soot_4.png
- sparky_1.png
- sparky_2.png
- sparky_3.png
- sparky_4.png
- droplet_1.png
- droplet_2.png
- droplet_3.png
- droplet_4.png

## reactions/  (32): element reactions, 4-frame animations
- scald_1.png
- scald_2.png
- scald_3.png
- scald_4.png
- napalm_1.png
- napalm_2.png
- napalm_3.png
- napalm_4.png
- conduct_1.png
- conduct_2.png
- conduct_3.png
- conduct_4.png
- plasma_arc_1.png
- plasma_arc_2.png
- plasma_arc_3.png
- plasma_arc_4.png
- singularity_1.png
- singularity_2.png
- singularity_3.png
- singularity_4.png
- flash_freeze_1.png
- flash_freeze_2.png
- flash_freeze_3.png
- flash_freeze_4.png
- thermal_shock_1.png
- thermal_shock_2.png
- thermal_shock_3.png
- thermal_shock_4.png
- superconductor_1.png
- superconductor_2.png
- superconductor_3.png
- superconductor_4.png

## relics/  (24): run relics in rarity frames (blue=common, gold=rare, purple=epic, red=cursed)
- hot_hands.png
- ouroboros.png
- twin_spout.png
- bile_elixir.png: green bubbling elixir
- copper_coil.png
- cryo_stasis.png: crystal frozen in a canister
- midas_touch.png
- salt_shaker.png
- echo_chamber.png: spiral shell with sound waves
- gilded_spoon.png
- glass_cannon.png
- gravity_well.png: ringed purple planet orb
- shatterglass.png
- bounty_ledger.png
- quantum_flask.png: atom-orbit flask
- kings_treasury.png: crowned treasure chest
- pressure_valve.png: red valve wheel on pipes
- cursed_contract.png: skull + chained scroll (cursed)
- frost_chain_orb.png: chained snowflake orb
- overflowing_vat.png: golden vat overflowing
- alchemical_furnace.png
- astral_singularity.png: galaxy vortex
- chain_lightning_rod.png: tesla coil
- alchemists_stopwatch.png

## tiers/  (14): potion tier silhouettes t1..t7 (pale glass, filled per element by tools/build_ff_atlas.py) + tN_mask white fill masks
- t1.png
- t2.png
- t3.png
- t4.png
- t5.png
- t6.png
- t7.png
- t1_mask.png
- t2_mask.png
- t3_mask.png
- t4_mask.png
- t5_mask.png
- t6_mask.png
- t7_mask.png

## town/  (12): colony buildings
- lab.png
- dock.png
- mine.png
- farm_1.png
- farm_2.png
- farm_3.png
- market.png
- museum.png
- tavern.png
- cottage.png
- pet_house.png
- relic_vault.png

## ui/  (18): HUD kit
- gem.png
- ore.png: ore rock with crystals
- cell.png: grid cell (stone tile)
- coin.png
- herb.png
- hp_bar.png: heart HP bar
- ticket.png: ticket
- essence.png: essence droplet
- brew_btn.png: brew flask button
- dive_btn.png: round play/dive button
- glow_bar.png: glow flask segmented bar
- glow_orb.png: glow orb (embers / magic)
- pause_btn.png: round pause button
- grid_frame.png: brass pipe grid frame with baked 5x7 cells (game uses the rim only)
- relic_slot.png: empty relic slot
- combo_badge.png: COMBO plaque
- currency_pill.png: currency pill: cork + bar + green plus
- element_wheel.png: element wheel (water/fire/frost cycle)

## Pending verification (from main, post-art-pass harvests)
# names to verify by eye
These folders were cut from ChatGPT sheets whose order differed from the request list, so file names may not match the picture: relics/, enemies2/, equipment/ (shifted by one), claims/ (generic cl_N), decor/ (check), cards/ (frames row merged). Verified correct: tiers/, elements/, enemies/, town/, ui/, reactions/, pets/, consumables/ (check).
home/, bosses_elites/, relics3_badges/ (cut merged; re-cut by grid), events/: generic names, verify by eye
cork_shop/, swarm_avatars/, blacksmith/, board_tiles/: generic names, verify by eye; maps/region_map_src.png (map + node icons on one sheet)
pets2/ (row order differs from names: verify species), cosmetics/, glassblowing/, brewing/: generic names. lanes/ verified.
npc_cast/: HAS expression lines (Zak dislikes) -> redo requested as talk loops; pets3/, enemies3/: generic names. bg/ + brand/ verified.
anim/ verified (grid cut, names by row). ui3/: generic names. Icon flaskling lacks orange collar + legs: on-model redo queued with ref.

## art pass 2 (2026-11-25): what the game now draws (atlas frames from tools/build_ff_atlas.py)

### relic id (src/core/mods.ts) -> art (atlas frame `relic/<id>`, tools/build_ff_atlas.py RELIC_ART)
Each icon depicts the relic's effect; unframed art sits on the dark-slate relic badge; no match = badge + drawn glyph.
| relic id | name | art | why |
|---|---|---|---|
| twin_fang | Twin Fang | glyph x2 | hits twice |
| bat_wing | Bat Wing | glyph blood drop + cross | lifesteal |
| orbit | Orbit Daggers | relics/gravity_well | things circling you |
| ember | Ember Soles | relics/hot_hands | burning trail |
| keg | Powder Keg | consumables/glow_bomb | kills explode |
| midas | Midas Pouch | relics/midas_touch | +gold |
| prism | Shard Prism | relics/shatterglass | bolts split |
| phoenix | Phoenix Charm | relics/ouroboros | endless loop = revive |
| boots | Winged Boots | equipment/pack_wings | wings = speed |
| charm | Lucky Charm | consumables/clover_vial | clover = crit luck |
| bulwark | Spiked Bulwark | consumables/shield_draught | shield = armor |
| storm_orb | Storm Orb | consumables/bottled_lightning | bouncing bolts |
| tome | Battle Tome | relics/bounty_ledger | the book |
| sandglass | Sand Glass | consumables/hourglass | timed speed buff |
| giant_heart | Giant's Heart | consumables/healing_tonic | max HP + regen |
| horseshoe | Lucky Horseshoe | consumables/coin_pouch | gold + XP |
| cinder | Cinder Brand | relics/alchemical_furnace | burn |
| eye | Watcher's Eye | consumables/smoke_pellet | smoke = dodge |
| chain | Chain Link | relics/frost_chain_orb | chains = crits chain |
| grim_skull | Grim Skull | consumables/cursed_skull | skull = dmg per kill |
| fallen_star | Fallen Star | upgrades/crit | star burst = crit damage |
| feather | Swift Feather | consumables/golden_feather | feather = attack speed |
| warhammer | Hero's Hammer | consumables/rage_brew | rage = +damage |
| thunder_rod | Thunder Rod | relics/chain_lightning_rod | tesla rod |

### other pass-2 frames
- `ui/panel`: Flaskbound notice_frame (public/assets/fb/ui/notice_frame.png), parchment repainted dark purple; every modal + run-over screen.
- `ui/btn_<red|gold|green|blue|purple|grey>`: Flaskbound back/buy buttons with the label cut out, hue-shifted; theme.ts button() picks by colour.
- `ui/ic_*`: Flaskbound yes/no/sound/music/delete/new icons (close X, settings).
- `ribbon/<colour>`: ui3_5..10 ribbons (modal titles, banners). `crest/<tag>`: ui3 crests per relic tag (steel 12, speed 13, fire 14, blood 15, arcane 18, storm 20, gold 22).
- `card/<rarity>`: cards/frame_* (relic draft; lead tag picks the frame). `shop/stall|coins|gems|sale`: cork_shop 0/10/13/7. `ui/podium|gift|glow_frame`: ui3_23, ui3_25, cork_8.
- `con/*`: consumables icons (boost + upgrade rows). `town/*`, `tdecor/*`, `town/forge` (blacksmith_1): colony.
- `an/<unit>_<kind><n>`: anim/ frames, uniform scale per unit (enemy 120 px, boss 190, npc 150 tall). npc `bubble` NOT used: reads as an off-model pink Flaskling.
## Needs re-cut (row bucketing merged/split pieces; opaque or touching sheets)
- callouts/ (8 of 10), upgrades/ (6 of 14), showoff/ (15 of 16). Sources in art/src/. Use cut_grid.py or manual boxes.

## restoration re-cut (2026-11-25, alpha components)
- cleanup/: <kind>_<s|m|l> for weeds, boulder, rubble, cobweb, slag, pipe, crates, sludge, beams, vines (from art/src/cleanup.png) + poof1..3 (clean-up poof frames) + loot (loot pile).
- colony/: <b> + <b>_ruin (ruin = scaffolding art) for great_tank, forgehouse, brewing, glassblower, blacksmith, curios, garden, hatchery, museum, pumphouse, tube_station, home (from art/src/colony_buildings.png, 6x4 pairs).
- levels/: badge_<1..8>_<wood|stone|copper|silver|gold|amethyst|prism|cosmic>, unlock_card, mystery_card, new_ribbon, milestone_chest (from art/src/level_unlock_ui.png).

## Re-cut 2026-11-25 (box partition + neck split; tools + boxes in art/src/recut/)
All sheets had real transparent bg. Every piece tight-cropped, verified on labelled contact sheets.
- callouts/ (10): simmer boil distill supercritical nectar_surge great_tank_overflow overclock level_up new_best jackpot
- upgrades/ (14): forge_speed spawn_tier auto_merge bag_size pet_slots idle_capacity crit luck reaction_power overclock gold_gain glow_gain locked max_frame
- levels/ (12): badge_{wood,stone,copper,silver,gold,crystal,prismatic,cosmic} unlock_card mystery_card new_ribbon milestone_chest
- showoff/ (16): tank_{crystal,molten,void,gilded} statue_{flask,fountain,trophy} house_gilded shop_gilded aura_{gold,prismatic,void} frame_{tin,obsidian,gilt,prismatic}
- cleanup/ (34): {weeds,boulder,rubble,cobweb,slag,pipe,crates,sludge,beams,vines}_{s,m,l} poof1..3 poof_loot (crates_m is a barrel)
- colony/ (24): <b> + <b>_ruin for great_tank forgehouse brewing glassblower blacksmith curios garden hatchery museum pumphouse tube_station home
- gear/ (24): {shell,cap,trinket,pack}_{1..6}, 1=common .. 6=mythic
- uikit/ (28): modal_frame card_panel tooltip ribbon_plate close_x toggle_{off,on} slider (track+knob baked, not separable) tabbar tab_selected tab_unselected (rect crops from tabbar) badge_dot checkbox_{off,on} progress_bar (frame+fill baked) list_row btn_{purple,gold,green,red}_{normal,pressed,disabled}

## New 2026-11-25 (tonight's ChatGPT rounds)
- brewing_ui/ (28) from art/src/brewing_ui.png: cauldron_{idle,swirl,bright,overflow} socket_{empty,crystal,glow} recipe_panel recipe_book recipe_book_open ing_{leaf,frostmint,root,wing,ember,sand,salt,berries,moss,feather,crystal,gold} potion_1..6 (clear,green,blue,purple,gold,prismatic)
- eggs/ (34) from art/src/pet_eggs.png: egg_{fire,reef,sun,frost,moss,feather,cosmic,royal}_{1..4} (1 whole, 2 cracked, 3 glowing cracks, 4 hatching) nest heat_lamp
- rope/ (25) from art/src/rope_decor.png: rope_{straight,sag,arch,coil,knot,frayed} post_wrap post_cross pipe_{elbow,straight,tee,vertical}_wrap cobweb_{corner,hang,torn} rope_bridge potion_net pulley_hook bracket_{left,right} rope_rail rope_frame lantern_garland_1..3
- stages/ +16 from art/src/building_stages_b.png: {glassblower,blacksmith,hatchery,museum}_s1..s4 (ruin, scaffold, built, gilded)
- maps/surface_map.png (= art/src/surface_map.png): opaque full vertical surface-to-underground path map, 8 empty path nodes; not cut.
- not cut: ~/Downloads "Colorful Cartoon Game Icon Sprite Sheet.png" (2172x724, 18 resource icons single + pile); not in the asked list.

## 2026-11-26 (a2: home / hatchery / pets)
- pets2/: re-cut from art/src/pets2.png by connected components (art/src/recut/pets2_recut.py); rows = cinder_wasp brine_barnacle volt_firefly bile_tick frost_mite mire_leech gale_moth aether_wisp, _1.._4 = Larva Pupa Drone Sovereign. Verified.
- pets3/: 0-3 glass_spider, 4-7 cork_mole, 8-11 soot_cricket, 12-15 gilt_beetle (Larva..Sovereign). Verified.
- home/: 0-5 wallpapers (damask, mushroom, starry, brick, pipes, vines), 6-11 floors (planks, cobble, checker, moss, flask tiles, medallion), 12 roofs, 13-16 roof domes, 17-20 doors, 21-23 windows, 24 terrarium/garden jar, 25-30 paint buckets. Verified.
- npc_cast/: 31 = Pip/Dip/Kip trio, 34 = Travel Tube (neutral, no expression lines; used as stills). 24-30 Bubble NOT used (off-model pink).

## rail/ (17), cut 2026-11-26 from art/src/rail_icons.png (= ~/Downloads "Fantasy Potion Game UI Icon Sheet.png")
boosts idle_drops raids crystal skins milestones manager colony quests leaders mail settings (purple+brass rail tiles), auto_merge_on/off + auto_brew_on/off (toggle pills), buy_panel (potion + coin buy plate). Atlas: `rail/<name>`; also `upg/<upgrades name>` and `pet/<species>` (stage-1 pets) for tab icons.

potions2/: 4 elements x 7 tiers, tier = same silhouette across elements, element = hue + centre glyph (Neon art spec). USE THESE for grid potions.

## 2026-11-26 (a1: Catalyst Rack + no-greybox kit)
- rack/ (6) from art/src/catalyst_rack.png (art/src/recut/rack_cut.py): socket (round brass ring, purple inside), cap_l, cap_r (glass-tube pillars), arrow (gold, reaction target), dot_on / dot_off (link pips between sockets). Atlas `rack/<name>`. Element glyphs = el/<element> badges (all 5 incl. bile); the sheet's orbs lack bile so they are not cut.
- kit/ (25) from art/src/ui_kit_v2.png, cta_kit.png, weak_tags.png (art/src/recut/kit_cut.py): bar_frame (gold bar frame), track (purple segmented trough), fill_{purple,gold,green,red} (bar fills), knob (slider knob), toggle_{on,off}, btn_round_gold, plate_parch, plate_purple, plate_seg, panel_parch, cta_green, cta_green_dn, cta_grey, gem_gold, gem_off, plate_bag, star_burst, dot_red, tag_red, tag_green, tri_down. Atlas `kit/<name>`.
- mfx/ (23) from art/src/merge_fx.png (art/src/recut/merge_fx_cut.py; sheet was opaque with a fake checker bg, keyed out): ring_{cinder,brine,frost,volt,bile}_{1..4} (element burst ring bloom frames; bile = brine hue-shifted), star_s, star_l, sparkle. Atlas `mfx/<name>`. MainScene.ring() plays these instead of a code circle.
- uikit/ now packed into the atlas too (`uikit/<name>`).

### Sprites-only audit (a1, 26 Nov): code-drawn shapes still on screen, and why
Sprite helpers live in src/ui/theme.ts: button() = painted ui/btn_<role> NineSlice, plate() = ui/cell NineSlice (rows, cards, bands), bar() = kit/track + kit/fill_<c>, toggleSwitch() = kit/toggle_on|off, addDot() = kit/dot_red, blob() = tinted painted sprite (shadows/glows).
Allowed exceptions (CLAUDE_WORKFLOW "NO PROCEDURAL GREYBOXING"):
- masks: HomeScene room clip, TownScene interior clip, battleView lane mask (make.graphics, never rendered).
- modal dims: MainScene openModal dim + lobby backdrop, TownScene level-up dim + sheet dim, HatcheryScene hatch dim + veil, dialogue RoomTalk dim.
- invisible hit zones: now Phaser Zones (no fill) everywhere they were alpha-0 rectangles.
Left on purpose / out of this lane:
- MainScene.laneFlash(): full-lane colour flash on reactions / T7 (screen-flash FX, same role as a modal dim; a sprite would be the same flat colour).
- ui/battleView.ts (owned by the battle-lane agent, not touched here): WEAK TO tag box, lane wash + floor band gradient, dust motes (circles), unit foot shadows (ellipses), unit HP bars (rectangles). Swap to kit/tag_red|green, blob(), bar() when that lane is free.
- ui/biome.ts (lane biome builder used by battleView): base fill, tint wash, prop shadows.
- Waiting on the ChatGPT CHUNKY BOARD KIT (not in ~/Downloads as of 01:50): SORT glyph is kit/tri_down on kit/btn_round_gold, chest = misc/chest, backpack = bag/bag_N; swap when the kit lands.

## tut/  (7): FTUE kit cut from art/src/tutorial_kit.png (atlas also bakes tut/beaker from fb/npcs_canon/beaker.png)
- hand_tap.png: glove pointing up-right with a gold tap ring at the fingertip (the coach's hand; fingertip origin 0.68, 0.25)
- hand_point.png: glove pointing right, fist
- hand_point_b.png: glove pointing right, alt
- arrow.png: dashed straight arrow
- arrow_curve.png: dashed arc arrow
- glow.png: soft cream spotlight disc (inverted bitmap mask = the hole in the FTUE dim)
- bubble.png: gold riveted parchment speech bubble, tail bottom-left (mentor line)

## lane atlas: run pacing / arena (2026-11-26, a3) — `tools/build_lane_atlas.py` arena(), straight from art/src sheets
No loose PNGs: cut boxes live in the tool (GX / RUN_BOXES / WEATHER / JX_BOXES); frames go into `public/assets/ffa/lane.*`.
- `gx/<foe>1..2` from rust_meadows_enemies.png / cinder_works_enemies.png / frost_caverns_enemies.png (2-frame walks):
  helm_slime (armor), shield_snail (shield), spore_shroom (split) + spore_mini, flask_bee (fast) · rock_golem, hermit_crab,
  lava_slime, ember_bats · yeti, ice_knight, snowball, frost_bat · bosses can_golem, furnace_crab, walrus.
  Unused on the sheets: rust mole / bucket goblin / balloon slime, cinder kettle / match goblin, frost mirror / penguin bomber.
- `run/*` from run_pacing_ui.png: meter (rebuilt: mirrored cap + tiled clean trough + cap, baked flags/flask removed),
  meter_fill (same bar, interior recoloured gold), flask (marker, cut off its gear), flag, banner (HUGE WAVE), boss (helmet),
  star (stage clear), goblin (treasure goblin), wx_<rain|ash|snow|spores> (particles keyed off the sky, tileable),
  wxi_<...> (round weather icons in the juice orb ring).
- `jx/*` from juice_fx.png (dehazed): flame1-4 (purple/orange/big/pink braziers), spark1-6, coins1-4, rays_purple|gold|rainbow.

## live/  (23): LiveOps kit (art/src/live_events_kit.png + season_pass_kit.png, cut by art/src/recut/live_cut.py; halo stripped)
Packed in the atlas as `live/<name>` (only what the game draws, see LIVE in tools/build_ff_atlas.py); the rest waits for the season pass.
- coin_halloween.png / coin_winter.png / coin_lunar.png / coin_spring.png / coin_summer.png: holiday event coins (EVENTS button icon while that holiday is live)
- cal_icon.png: calendar flask (the DAILY tab), masked out of events_btn
- events_btn.png: wide EVENTS pill with the calendar flask + empty slot (not packed: the rail uses round icons)
- login_panel.png: 7-day login panel, 6 day tiles + day-7 chest tile baked (day 2's baked tick painted out; the game draws ticks)
- quest_scroll.png: parchment scroll with gear crest (daily quests backdrop)
- offer_frame.png: wide limited-offer frame with gift pile (not packed yet)
- sale_badge.png: red starburst sale badge (not packed yet)
- timer_plaque.png: hourglass + parchment countdown plaque (event sheet timer)
- node_empty.png / node_lit.png / node_done.png / node_lock.png: track nodes (empty / reached, claim me / claimed tick / locked)
- meter_empty.png / meter_full.png: XP flask meter (season pass; not used yet)
- chest_closed.png / chest_open.png: crown chest (milestone + day-7 rewards; open = the claim reveal)
- claim_burst.png: soft gold light burst (claim glow, ADD blend; keeps its full alpha)
- pass_track.png: season pass free/premium track frame (not packed yet)
- crown_key.png: season pass premium key (not packed yet)
- event token = `live/token` packed from events/events_5.png (gold gear ticket)

## social/  (12): social kit (art/src/social_kit.png, cut by art/src/recut/social_cut.py: GrabCut on the opaque sheet). Lazy-loaded by src/ui/socialSheet.ts, not in the atlas.
- invite.png: two flasks + heart badge (friends / invite empty state)
- gift.png: pink-ribbon gift box (league reward)
- star_vial.png: round vial with a star (personal bests, share card)
- frame_plain.png: plain gold ring avatar frame
- frame_laurel.png: gold ring + laurel (your colony's avatar, tinted per league tier)
- frame_crown.png: crowned laurel ring + ribbons (league tier badge)
- banner_plain.png: plain purple pennant (rival-colony crest, tinted per colony)
- banner_laurel.png: pennant with laurel trim (unused yet: clan banners later)
- banner_crown.png: crowned laurel shield banner (unused yet)
- podium.png: silver / gold / bronze podium (league top 3)
- share_card.png: parchment card in purple stone + rope + share roundel (share card frame; roundel = share glyph)
- buddy_hat.png: twin-cork bow hat (referral "Buddy" hat, unused until referrals ship)

## 26 Nov kits (art/src/recut/kit5_cut.py, real-alpha sheets; hand boxes, neighbour slivers dropped)
- relics2/extra_flaskling.png, clean_brews.png, fewer_colors.png (relic_trio.png top row): run-shaper relic icons (`r2/<id>`, src/core/mods.ts)
- ebursts/<el>.png (relic_trio.png bottom row; cinder/brine/volt/bile/frost = fire/water/volt/bile/frost): socket bursting open, `eb/<el>`,
  the mid-run element reveal (MainScene.unlockRack)
- social/lb_*.png (leaderboard_kit.png), lazy-loaded with the social kit (src/ui/socialSheet.ts):
  lb_row_gold|silver|bronze (medal baked, 3-slice cap 200 px) / lb_row_you (crown, cap 175) / lb_row_normal (empty rank roundel, cap 140),
  lb_medal_1..3 (podium), lb_tab_trophy / lb_tab_friends (tab icons), lb_code_plaque (friend code), lb_share (share buttons),
  lb_add_friend ("got a code?"), lb_league_bronze|silver|gold|crystal|master (league tier badge), lb_visit (cut only: no colony visits yet)
- weather/*.png (weather_kit.png, faint sheet haze lifted off), lane atlas `wx/<name>`: drop1-4, ring1-2, splash1-2, snow1-5, ember1-5,
  spore1-5, leaf1-4 (unused yet), firefly1-3, star1-4, halo_warm / halo_cool, cloud (unused yet). battleView.ts: run weather motes +
  night fireflies / stars / lantern halos
- colony/colony_gate.png (parade_OFFMODEL_gate_only.png, gate ONLY: that sheet's flaskling frames are off-model, never cut them):
  the colony gate the return parade walks out of (TownScene, replaces surface_pipe)
