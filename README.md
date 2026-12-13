# Backyard to Battlefield

A small original browser game (formerly "Coin Keep"). It starts in the backyard: lead your crew of neighborhood kids with foam-dart blasters, grab the coins rival kids drop, and spend them on green pads for more kids, treehouse lookouts, box fences, water-balloon launchers, water blasters and blanket-fort upgrades.

At wave 12, years later, the crew are Marines. Same gameplay, new look: guard towers with machine guns, barrier walls, mortar pits, a sandbagged firebase and hostile fighters. Wave 20 brings sniper nests and howitzers. Wave 25 adds a full perimeter and a 3rd Platoon. From wave 30 an attack helo flies gun runs with its chin gun and rockets.

Play: https://delta2oscar.github.io/coin-keep/

- Phone: drag anywhere to move. Desktop: WASD / arrow keys or mouse drag. P or Esc pauses.
- Single self-contained `index.html` with procedurally drawn, original art. No external assets or network calls, and no real-world insignia or logos. Works offline after the first visit and can be installed from Chrome's menu (Add to Home screen / Install app).
- All player-facing names live in the `NAMES` object near the top of the script, so the title and unit names are easy to change.

## Polish pass (v5)
- Procedural WebAudio sound effects and a two-theme music loop (backyard / Marines), no audio files. Audio starts only after the first tap. Settings drawer (gear icon in play, Settings on the title screen): separate music and SFX on/off toggles plus 0-100% volume sliders, vibration toggle, how to play, quit to title. Everything is saved in localStorage (`b2b_settings`).
- Haptics via `navigator.vibrate` (build, leader hit, giant slam).
- First-run tutorial (skippable, replayable from the menu).
- Autosave at the end of each wave (`b2b_save_v1`), Continue / New Game (with confirmation) on the title screen.
- Logo (`logo.jpg`) on the title screen; app icons are the B2B mark without the subtitle (`icon192.png`, `icon512.png`, maskable `icon-maskable512.png`), manifest short_name `B2B`.

## v6 – Bully, truck, supply, platoon collection, QRF finale
- Backyard giants are a hooded Big Bully (same telegraphed slam). From wave 12 the giant is an insurgent pickup: it drives in, stops at range, aims a red circle, then lobs a satchel. Kill it before it stops to prevent the throw; wrecking it sets off a blast that hurts nearby enemies.
- Marine-phase loot is supply crates stacked on your back; the counter reads Supply. Backyard loot stays coins / bottle caps. Crew from the Neighborhood Crew, 2nd Platoon and 3rd Platoon pick up nearby drops and send them to you. Pickup and spend sounds are soft metallic clinks, not arcade beeps.
- Waves 38–40 bring a QRF / MAGTF finale: strike and stealth fighters, tiltrotors and heavy-lift helos dropping Marines, with the attack helo still on station. Wave 40 ends on a victory screen (Endless mode or title). Aircraft are generic silhouettes and names only (Strike Fighter, Stealth Fighter, Tiltrotor, Heavy-Lift Helo).

## v7 – QRF fighter art
- Strike Fighter and Stealth Fighter are now larger top-down planforms: a Navy-grey strike jet with a long nose, bubble canopy, LEX, canted twin tails, twin nozzles, wingtip rails and under-wing stores; a darker faceted stealth jet with a gold-tinted canopy and a single nozzle. Generic names only, no insignia.
- Both have a moving ground shadow, afterburner glow, a short heat/contrail trail, and bank/roll when turning. Flybys are faster; bomb hits give a brief ground shake. During waves 38–39 the "Wave N cleared!" banner no longer covers the QRF spectacle.

## v8 – Trucks stay in reach, longer Marine ranges
- Insurgent trucks no longer loiter off the edge of the map. They drive in and park on a ring around the firebase (about 220 world units out), inside the perimeter and in range of your mortars and towers. If they get hung up on a wall they push through. Reloading a mid-wave save snaps any off-map trucks into that ring.
- Truck satchels deal 45% less damage than before (55% of the old slam) and land a little off-target. The red telegraph is unchanged, so they still look dangerous, but they rarely wipe a squad. Big Bully slams are unchanged.
- Artillery range is 1000 (was 600), or 1450 / 1650 with Howitzers I / II (was 1150 / 1350). Guard towers: riflemen 570 (was 380), fire gunners 630 (was 420), tower MG 660 (was 440).
- 1st Platoon / Neighborhood Crew rifles 380 (was 290) and MG 420 (was 320). 2nd and 3rd Platoon rifles 430 (was 330) and MG 470 (was 360). If anyone in a squad can hit a target, the whole squad fires, so troops at the back of a big blob are not left standing idle.
- The Attack Helo can target trucks anywhere, including off-screen, even if only one is left. The HUD shows "Ready" when it is not counting down, and the timer no longer sticks at 1s.


## v9 – Trademark-safe names, finale aircraft, MAGTF reinforcements
- Backyard fire upgrades are now Water Blaster, Hydro Blaster Max and Water Shed (no Super Soaker names). Marine walls are Barrier Walls (no HESCO).
- Waves 38–40: Heavy-Lift Helos, Stealth Fighters and Tiltrotors have more detailed silhouettes, ground shadows, rotor or afterburner motion, and dust downwash when landing troops. Generic names only.
- Each tiltrotor and heavy-lift insertion refills 2nd and 3rd Platoon, adds a 4th Platoon and a Weapons Platoon, and tops up the QRF. A full MAGTF on the field is 80–120+ Marines plus air strikes, so the finale is one-sided. Extra teams reset on a new run and save/load with the rest of the army.


## v11 – 3rd Platoon, cheaper repairs, every squad gathers supply
- The wave-25 team is labeled **3rd Platoon** everywhere (HUD, banners, pads), matching 1st, 2nd and 4th.
- Rebuilding a destroyed wall or guard tower costs 12 (was 22). Rebuilding a mortar pit costs 24 (was 45). First-time builds and the upgrade ladder are unchanged.
- Repairing the Full Perimeter / Backyard Fence is 16 (was 30). After a tower or mortar is fully upgraded, reinforcing / repairing it is 24 / 16 (was 45 / 30). Late box-fence / barrier wall repairs (level 4+) are 16 (were 26–45). After the firebase or blanket fort is fully upgraded, that pad stays as a 16-supply repair that restores its HP.
- Every friendly — 1st Platoon / Neighborhood Crew, 2nd, 3rd, 4th, Weapons and QRF — picks up coins or supply crates within about 200 pixels and sends them to your stack. Between waves (or when no enemies are close), idle troops walk over leftover drops and gather them for you. Anything still on the ground in the last two seconds of the countdown flies in on its own.

## v12 – Flat Marine prices, new military soundtrack, victory screen
- Recruiting Marines now costs the same every time: **6** per 1st Platoon / Neighborhood Crew Marine, **30** per 2nd Platoon Marine, **35** per 3rd Platoon Marine. The old price climb is gone (it reached 16, 86 and 99 late in a run), and old saves load with the flat prices. A squad that is full shows **FULL** on its pad, the pad never takes supply, and anything already paid in is returned.
- Wave 38+ reinforcements (tiltrotors and heavy-lift helos refilling 2nd / 3rd Platoon, standing up 4th and Weapons Platoon, topping up the QRF) never touch your supply total.
- New background music: an original, drum-driven military groove generated live with WebAudio (kick pair, tom run, snare cadence and rolls, low brass stabs, drone, fanfare horns). Backyard and Marine phases have their own tempo and key; the same mute and volume settings apply.
- Winning wave 40 now shows a VICTORY scene: Marines in the game's own sprite style cheering with rifles raised, a flag, fireworks and confetti, with kills, time and Marines-standing stats and a short victory fanfare. Endless Mode and Title Screen buttons are unchanged.

## 2.5D look test

A separate visual test of a tilted, 2.5D look. The live game above is unchanged, and this page uses its own save keys so it cannot overwrite a real run.

- Test: https://delta2oscar.github.io/coin-keep/test25d/
- Jump to a busy late-game scene: https://delta2oscar.github.io/coin-keep/test25d/?wave=33
