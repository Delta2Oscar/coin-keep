# Backyard to Battlefield

A small original browser game (formerly "Coin Keep"). It starts in the backyard: lead your crew of neighborhood kids with foam-dart blasters, grab the coins rival kids drop, and spend them on green pads for more kids, treehouse lookouts, box fences, water-balloon launchers, super soakers and blanket-fort upgrades.

At wave 12, years later, the crew are Marines. Same gameplay, new look: guard towers with machine guns, HESCO walls, mortar pits, a sandbagged firebase and hostile fighters. Wave 20 brings sniper nests and howitzers. Wave 25 adds a full perimeter and a Third Platoon. From wave 30 an attack helo flies gun runs with its chin gun and rockets.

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
