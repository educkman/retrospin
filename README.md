# RetroSpin

Retro player skins for Spotify: Deck, Wheel, Recorder, Jukebox, 1-Bit, Chunky Pixel, GRÅ, Hi-Fi, Car stereo, Trollhättan, Göteborg, Terminal, DJ setups (turntables, CD, tape, Recorder, 1-Bit, Chunky Pixel, terminal), Disc wall, Vertical turntable, Reel-to-reel, Cassette.

## Put it online (GitHub Pages)
1. On github.com: **New repository** → name `retrospin` → **Public** → Create.
2. **Add file → Upload files** → drop in `index.html` (and this README) → **Commit**.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → **Save**.
4. After ~1 minute the app is live at `https://<your-username>.github.io/retrospin/`.

## Connect Spotify (once)
1. Open the app → follow the 3 steps on screen (create an app at developer.spotify.com, add the shown Redirect URI, copy the Client ID).
2. **Optional, recommended:** open `index.html`, find `const CLIENT_ID='';` near the top of the script and paste your Client ID between the quotes, then upload again. From then on the start screen is just **“Log in with Spotify”** on every device.
3. Friends (max 5): add their Spotify email under *User Management* in the Spotify dashboard.

## Open on your phone
On a computer the login screen shows a QR code, and Settings → *Open on another device* shows one inside the app. Scan it with the phone camera.

## Changelog
- **3.0** - YouTube in GRÅ: a video screen above the display; paste a link to a video or playlist (no key needed), search videos and playlists, list your own public playlists, favourites on buttons 1-6. Search uses your own free Google key, saved only on your device (100 searches a day). Videos play in YouTube's own player and pause when RetroSpin is out of sight; volume works, bass and treble don't reach them
- **2.9.2** - Hip-hop buttons: a second row in the radio search (hip-hop, 90s golden era, boom bap, underground, alternative rap) and in Mixcloud, with Swedish and Norwegian hip-hop there
- **2.9.1** - Radio: + Add link at the top of the panel. Paste one stream link or a whole list with names (for example from a chat); every link is tested, the ones that work are added and the rest are marked
- **2.9** - Mixcloud in GRÅ: search shows by DJ, title or genre, or paste a link; favourite shows on buttons 1-6; the big knob turns into the position in the show. Shows play in Mixcloud's own player bar, so volume, bass and treble don't reach them, and shows for Mixcloud subscribers don't play
- **2.8** - Sleep timer: in Settings, for all skins. Stops the music after 20, 30, 45 or 60 minutes. Radio and your own files fade out and work with the screen locked; for Spotify the screen stays on but goes almost black
- **2.7** - Two new skins: Trollhättan (dark car cockpit with green dials and a night button) and Göteborg (solid car dashboard with amber light, wood and glowing air vents); drag radio stations into the order you want, or hold button 1-6 to store the station that plays; calmer level meters in GRÅ
- **2.6** - New skin GRÅ: a grey hi-fi with a dot display (amber, red or green), Spotify / Radio / Files buttons, six buttons for your stations or playlists, and knobs that turn - bass, treble and balance change the sound on your own files and most radio stations
- **2.5.2** - RetroAmp's own look redrawn four times finer with shaded title bars, sliders and buttons; new Grey version with amber display; no more thin lines between playlist tiles, also with skin files
- **2.5.1** - RetroAmp: the R, eject and O buttons now work with a finger tap; eject opens a menu with music files from your device (playlist, prev/next, seek, shuffle, repeat, real EQ), radio, Spotify playlists and skin files
- **2.5** - Internet radio in every skin: search by name, genre, country and quality (incl. lossless FLAC), radio playlist with your favourite stations, song titles from stations that publish them, add .pls / .m3u files, save as .m3u; the EQ is real on radio stations that allow it (balance and visuals too); the 17 classic EQ presets, save your own, load .eqf files; Share app and Check for update buttons in Settings (a dot on ⚙ when a new version is out); RetroAmp in yellow or orange, and one tap between those and your loaded skin file
- **2.4.1** - RetroAmp is now the skin you see first on a fresh start (everyone starts there once, then your own choice is remembered); new filename for the iPhone home-screen icon (R on a record) so iOS fetches it again
- **2.4** - RetroAmp: classic desktop MP3 player with EQ and playlist windows that loads .wsz skin files (built-in look with RetroSpin title and R-on-a-record logo); DJ RetroAmp with a DJ mixer window; pro-gear skins Studio Pro (4 finishes, 6 LED colours, rack ears), Vintage Pro (4 wood + panel combos, VU needles, numbered dials, toggle switches) and Field Recorder (reels, round modulation meter with 3 light colours), each with a DJ version; all pro skins drawn with depth (case top and feet, glass, shadows, concave knobs, real toggle switches); Field Recorder front panel with a round modulometer under a visor, lever selector (OFF / R / MUTE / ON), blade volume knob and an input knob that switches playlist
- **2.3** - Retro PC skin (beige case, Win95-style windows, floppy-disk helper "Floppy" with 10 disk colours and metal or black shutter, red turbo button, chrome sticker, level meter with wave or needle style); DJ Retro PC (twin floppy decks) and DJ Retro PC rig (two monitors with the computer as mixer between); level meter window
- **2.2** - DJ Chunky Pixel: twin pixel-art turntables over scrolling pixel scenery, shell-coloured plinths, clear vinyl in a contrasting colour on see-through shells, arcade prompts (PRESS START / PRESS PLAY); new Brown shell with yellow and orange buttons
- **2.1** - Chunky Pixel skin: see-through 16-bit handheld (portrait) and console (landscape) with circuit board, pixel scenery, pixel cover art, menu-style playlist; 15 shell colours, see-through or solid; coloured D-pads; 1-Bit gets Purple, Mint and Baby blue
- **2.0** - DJ Recorder and DJ 1-Bit skins; faster scratching (seeks while you drag, no waiting on release, browser player seeks directly); colour sets for 1-Bit (9) and Recorder (4); small cover window on Recorder, 1-Bit and Jukebox (Cover Flow) with Album art / Motion switch; set BPM + Camelot key by hand per song; detect BPM with the microphone; terminal: `bpm 124 8A`, `bpm b 126 9A`, `listen`
- **1.9.4** - App icon: white R on an orange record
- **1.9.3** - BPM: fetch ISRC from track details, plain Deezer search fallback
- **1.9.2** - BPM diagnosis (tap the BPM display), retries failed lookups
- **1.9.1** - Terminal: full-width progress bar, BPM status and tap
- **1.9** - BPM numbers on every deck (Deezer + GetSongBPM), TAP tempo, pitch sliders on all DJ decks
- **1.8** - Terminal skins (single + DJ split) with commands, ASCII disc, code rain; lists follow what is playing
- **1.7** - DJ setups: twin turntables, CD decks and tape decks with mixer, next track from the queue, BPM and key
- **1.6** - DJ prep: GetSongBPM credit, Client ID built in
- **1.5** - Text, vinyl and cassette colours; orange/white play and stop buttons; orange and white finishes
- **1.4** - Album art on big screens (side, backdrop, framed)
- **1.3** - One-tap login, QR code to open on phone
- **1.2** - Classic deck with EQ window, disc wall, car night panel, dolphins
- **1.1** - Turntable, reel-to-reel, cassette, circle visualizer, mic mode
- **1.0** - First version: wheel, deck, hi-fi, car and more

## Credits
BPM & key data by [GetSongBPM](https://getsongbpm.com). Radio stations from [Radio Browser](https://www.radio-browser.info). Classic EQ preset values via [Webamp](https://github.com/captbaritone/webamp) (MIT).
