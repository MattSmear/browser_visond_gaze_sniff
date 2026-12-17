# browser_visond, Niell lab: eye, head, sniffing and V1 units

39 units of one V1 recording from Cris Niell's lab (session 050726_J797RT, 51.8 minutes), with the mouse's gaze
shifts, compensatory movements, sniffing, head rotation and running speed, drawn as a raster and played as music in the
browser: every spike plays one note, every inhalation a drum note, every gaze shift a hand clap and every compensatory
movement a closed hi-hat. The video of the three cameras, eye, world and overhead, side by side from left to right, plays above the lanes (1040 x 240, 59.9443 frames a second, 88 MB). The eye camera's frames are on the recording's clock by a straight line through the file's eye frame times, to within 13 ms; the file does not time the world and overhead cameras, so their lines are estimates (from picture motion against head rotation, and from the overhead camera's own running speed). It is the ViSoND midimatrix (https://github.com/Smear-Lab/ViSoND) played note for
note by a SoundFont player.

**Open it:** https://mattsmear.github.io/browser_visond_gaze_sniff/ in Chrome or Firefox, and press **Play**. The first Play downloads the instrument file
(148 MB), then plays.

## What is on the page

The video is at the top: the eye, world and overhead cameras, left to right. Under it, the lanes: the sniff signal (arbitrary units); the sniffs per second (one mark per inhalation, at its
time, in the row of its sniff rate, fastest on top); head rotation (deg/s, signed); running speed (cm/s); the gaze shifts
(423, left and right together, one mark each); the compensatory movements (1,451, likewise). Then the units, one
row each, in 3 groups, one for each recording shank (shank 2: 1 unit; shank 3: 14 units; shank 4: 24 units). Within a shank the unit with the
smallest depth value is lowest and plays the lowest note; which end of the depth values is deeper in the brain is not known
here. Each unit's colors run from its own 5th percentile firing rate (lightest) to its 95th (darkest).

## What you see and hear

- The page opens with shank 2 on the Yamaha Grand Piano, shank 3 on the Dulcimer, shank 4 on the Vibraphone, 15 notes shared in all.
- The sniffs open on the 808 `808_Classic_C2` from the lowest note C0 (**Sound settings**, Sniffs, Instrument: the Fischer TR-808 samples, the General MIDI instruments, then the 94 808s of the Free 808 Producer Kit; a sniff plays one of the samples at its note's
  pitch, to its end). A MIDI file leaves the sniffs' sample instruments out; a Fischer sample that stands for a General MIDI
  drum note is that note in it.
- **Play**, or the space bar: the picture scrolls under a line. **Speed** sets how fast, compared with real time.
  **Sound settings** changes volume, scale, key, how many notes the units share, the lowest note, an instrument for each
  track and for the sniffs, and how long the notes ring.
- Mouse wheel: zoom in time. Drag: move. Point at the picture to read it. Right-click a lane to hide it; the video takes
  its room. Shift + drag chooses a loop, and **Save menu** saves it as video, sound or MIDI. **Help** tells the rest.
- The address holds your settings: copy it to send someone the same view.

## The data

39 units. The lab's file has 41; the 2 that fire under 0.1 spikes per second (unit 66, 0.023, unit 90, 0.095), counted
from the spikes in the file, are left out. There is no refractory-period filter. 1,131,598 spikes; the 91 that
fall before time 0 are left out. Each spike is drawn and played; nothing else is filtered. 12,471 inhalations.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, edits to
  `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the session, in the viewer's file format (spike times, one row per unit, the sniff, head rotation and running
  speed signals), and `player.json` (the groups, instruments and pitches).
- `data/drum_samples.sf2`: the 116 samples of a real Roland TR-808 by Michael Fischer (Technopolis, 1994; https://github.com/tidalcycles/sounds-tr808-fischer; CC0 1.0),
  the sounds the Drums menus offer first, and in the Sniffs' Instrument menu; after them the 94 one-shot 808s of the Free 808 Producer Kit by TizWildin Entertainment (https://github.com/GareBear99/Free-808-Producer-Kit), which its README says are free to use in commercial and non-commercial productions, no credit required, and not to be redistributed as a sample pack.
- `video/`: the eye, world and overhead cameras' video side by side, each scaled down (1040 x 240 in all) and
  compressed, shown above the lanes.
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

No license has been chosen yet for the changes made in this repository.
