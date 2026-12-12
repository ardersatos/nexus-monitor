# Version history

Every version is in [`versoes/`](versoes). NEXUS shows these notes in the WHAT'S NEW window.

## v2.8.4
[⬇ full zip](versoes/v2.8.4/NEXUS-Monitor-v2.8.4.zip?raw=1) · [update](versoes/v2.8.4/NEXUS-Monitor-v2.8.4-update.zip?raw=1)

- Widgets: removed the (experimental) aesthetic widgets from 2.8.3: weekday, time, date and year; the «Aesthetic» letter style stays.
- Widgets: iOS-style glass (new option in Options, under widgets): soft light falling from the top, a fine glow along the edges and a very thin rim of light; dark glass no longer lightens. Off, you keep the previous glass.
- Equalizer: behind the curve you see the sound passing through the device (spectrum analyser, on the PC only), the curve is smooth and there is a distortion-protection control; the warning that the device is not set up is now easy to see.
- Headsets: when you plug in the cable to charge, they no longer appear twice in the battery list.
- Widgets: the sun arc connects to the ball, the Moon is sharper and more realistic (the dark side is still visible) and the world map is bigger and cleaner.
- Widgets: automatic light or dark text from the wallpaper (also with Wallpaper Engine); widget stacks (right-click, «Join a stack with…», and the mouse wheel switches); iPhone-style edit mode (right-click, «Edit widgets»: they wiggle and get a remove and a resize button); clicking a widget opens the right NEXUS page.
- System: the numbers inside the rings (CPU, GPU, RAM) glide from one value to the next instead of jumping.
- Batteries: new icons in the device rings (mouse, keyboard, headphones, earbuds, controller and other), more detailed and in the style of Apple widgets.
- Widgets: new «Applications» widget: shortcuts to the programs you choose, as glass tiles with each one’s icon. Click to open; right-click to add or remove programs and shortcuts. Everything stays saved on the PC.
- Widgets: new «Weather» widget: city, temperature, conditions and the next 6 hours; at night it shows the drawn Moon phase. It needs the internet, so it is off: turn on «Look up the weather on the internet» (it only sends the city’s coordinates to open-meteo.com).
- Widgets: new «Sun and Moon» widget: the next sunrise or sunset with the day arc and a big Moon showing today’s phase. Calculated on the PC, no internet.
- Widgets: new «World map» widget: a dotted map with the day and night line, the analog clock’s cities highlighted and the first one’s time in large. Calculated on the PC, no internet.
- Widgets: the cities for weather and sun are now the main ones of each country of NEXUS’s languages (Lisbon, São Paulo, Madrid, Mexico City, Paris, Berlin, London and New York); the new widgets now have the same widths and heights as the others; the analog clock has a new design.
- Batteries: «full in …» is no longer cut off: the time text has more room.
- Batteries: the time to 100 % is saved in the NEXUS settings: restarting or updating NEXUS in the middle of a charge no longer loses it.
- Batteries: a time to 100 % already calculated never goes back to «calculating»: with no new pace, the previous one keeps counting down, and the pace is saved at once for the next charges.
- Widgets: text that does not fit the width shrinks a little before being cut (for example «full in 3h24» in batteries).
- Widgets: when covered by another window or a program is full screen, they do not draw, do not read data and barely wake up (less usage).
- Batteries: devices are grouped by type (mice, keyboards, headphones, controllers…) and, within each type, in alphabetical order.
- Batteries: the time left until empty is also stored (recalculated every 10 minutes, counting down by itself in between) and learns over the cycles, using fewer resources.
- Batteries: the charge time learns over the recharges: the pace of each charge joins the average of the previous ones, so it gets more accurate.
- Batteries: the time to 100 % is stored and only recalculated every 5 minutes (between calculations it counts down by itself and changes are smoothed).
- Batteries: the time to 100 % shows up sooner (measured from the first charge step) and a failed reading no longer wipes it.
- Batteries: the «charging» indicator no longer disappears for a few seconds when a mouse reading fails.
- Widgets: the rings glide to the new value with a smoother motion in real time (still 25 frames per second, no extra cost).
- Batteries: while the time to 100 % is not yet known (the first minutes of charging), «calculating» is shown.
- Lyrics: the move from one line to the next is slower and smoother, with the lines starting in a cascade.
- Lyrics: a phrase taller than the window keeps its size and slowly scrolls down, in time with the music, to show the rest.
- Lyrics: the song position is read with its exact time and without rounding, so the lyrics stay in sync with what you hear.
- Batteries: with more than 4 devices, the rows are balanced (5 = 3+2) instead of a lone ring.
- Batteries: a charging device shows how long is left until 100 % («full in 1h20»), based on the charging pace.
- Music: clicking the time bar (in the normal widget and the lyrics one) jumps to that point of the song or video; the lyrics one also shows the app that is playing.
- Smoother widgets: they appear growing slightly and fading in, and the rings glide to the new value instead of jumping.
- «Music with lyrics» widget: the blurred cover as background, the small cover, the buttons and the time bar; shows the lyrics in time with the music (optional, off by default: looks them up on lrclib.net or reads .lrc files from the PC).
- Widgets: the blur behind them now follows the rounded corners (before, a dark rectangle showed behind each widget).
- Analog clock: small with one clock, medium with four cities (time, «Today/Tomorrow» and the hour difference); the face is light by day and dark at night.
- Sound: when Windows fails to read the device list, NEXUS tries again and keeps the last good list.
- Stream Deck: if the sound device is off, the key shows its name and «off» instead of «not found».
- Stream Deck: the sound output keys find the device faster and follow it if Windows changes its id.
- Batteries: low battery (20% or less) in alert red, also on devices that are off; while charging, the ring turns green with a bolt.

## v2.8.3
[⬇ full zip](versoes/v2.8.3/NEXUS-Monitor-v2.8.3.zip?raw=1) · [update](versoes/v2.8.3/NEXUS-Monitor-v2.8.3-update.zip?raw=1)

- New installer: a single screen with everything already chosen, Enter installs (a number changes an option), in the new black and white look.
- Widgets: when one grows, the ones below move down in the same column instead of jumping sideways; the battery widget keeps its size even with no devices.
- Widgets: when the one above shrinks again (or you hide it), the ones that moved down go back up; batteries show the device icon inside the ring instead of a cut-off name.
- Batteries: right-click the widget, Change icon, to pick a device icon if NEXUS guesses wrong.
- Batteries: the short device name is back underneath, whole and without ellipsis (without the brand).
- Widgets: more red details, like on the iPhone: the weekday on the clock, widget titles and today's letter on the calendar.
- Batteries: wireless devices that are off also show up (with their last battery, dimmed), wireless only; with more than four, the widget gets another row of rings. They are grouped by type: mice together, headsets together, and so on.
- New (experimental): liquid glass on the widgets, with a light rim and a soft glow on the edges, like on the iPhone. Works with any wallpaper, animated too. It is off: turn it on in Options, under widgets.
- Music: the widget no longer flickers to "nothing playing" when Windows briefly loses the session.
- Music: iPhone-style time bar (elapsed and remaining time); a long title scrolls slowly and continuously; play and pause respond right away.
- Widgets: they stay visible when you use Show desktop.
- Calendar: rows closer together, number and today's circle aligned; System with continuous, aligned rings, and the time with its colon centred. Stream Deck: smoother animations, with low CPU.
- Faster installer and update: the program is built in parallel with everything else (closing NEXUS, copying, downloads, Stream Deck) and shortcuts are made in one go.
- New widgets: shortcuts (free memory, game mode, switch power plan and toggle the overlay with one click) and a month calendar with Portuguese holidays and the next holiday.
- New widgets: temperatures, what is using the PC and sound (switch output, microphone and mute with one click). Each widget comes in small, medium or large (right-click it), System shows processor and graphics card power, Network shows every drive and the music cover appears.
- Widgets: sized in desktop icons and snapped to their grid (they never overlap), an iPhone-like font (Inter) and their own customisation: numbers, text colour, accent, more or less opaque glass, corners and a clock with seconds or 12 hours.
- Desktop widgets (Settings → Appearance): clock, system, music with buttons, batteries and network with drives. Four looks (like the cards, liquid glass, dark glass and no background, 100% transparent), adjustable size and locked position. Covered by windows or games they use nothing.
- New styles: Liquid glass and Dark liquid glass, with glass panels over your wallpaper (read only from the PC).
- Stream Deck: the “lowest battery” key ignores devices that are off, asleep or earbuds in the case, and the device list only shows connected ones.

## v2.8.1
[⬇ full zip](versoes/v2.8.1/NEXUS-Monitor-v2.8.1.zip?raw=1) · [update](versoes/v2.8.1/NEXUS-Monitor-v2.8.1-update.zip?raw=1)

- Find photo online shows several photos to choose from (this model and official sites first). Stream Deck: battery keys no longer forget the device after updating NEXUS.
- Photos: the search also uses DuckDuckGo when Bing finds nothing, your own or a found photo can always be removed, and devices that already have a photo no longer show the buttons. In Edit dashboard cards no longer jump every second while you scroll.
- Scrolling no longer jumps back while editing the dashboard, in your own view or in Devices. Photo search checks the image really is that model (no mouse instead of earbuds).
- Edit dashboard: each main card has versions with less or more information (− = + button). Network on Less shows only download and upload; on More it shows totals, the adapter and a bigger graph.
- Edit dashboard: when you hide a card it slides to the end and the others close the gap. Cards stay packed with no holes in the middle, and you can drop a card into an empty space: it stays in that column.
- Devices without a photo in SignalRGB: "Find photo online" button (only when you click: searches the name on the brand's official sites first, saves a background-free photo on the PC and stops) or your own photo.
- Stream Deck: the switch-sound key no longer fails when Windows is slow (headphones waking up). It confirms the switch, does one at a time and does not fail if that device is already in use. The earbuds-with-case battery key has bigger text.
- 30 new backgrounds in Appearance → Background: 18 still (LED matrix, graph paper, grain, topographic, sky…) and 12 animated (twinkling sky, radar, dot rain, equalizer…). They follow the theme colour; animated ones pause when the window is hidden, during a game and with Animations off.
- Real device photos, without background (option in Devices, off by default): the address comes from the SignalRGB plugins on the PC and each photo is downloaded once and kept on the PC.
- New default theme: black, white and grey, with red only for what needs attention. The four main cards share one colour, flat and without shine. The old colours stay in the Cyan theme.
- Drawn icons instead of emojis across NEXUS (menu, buttons and alerts).
- More animation: cards cascade in when the page opens, slide to their new place when you switch views, and a card that overheats gives a signal. Turn it off in Options → Appearance → Animations.
- Optional dashboard cards (show them in Edit dashboard): device batteries, now playing with buttons, what limits the FPS, frame time and drive space.
- Battery: the time left only counts the time the device is on and goes down as you use it (it used to be far too high). On the Stream Deck it shows in large text.
- Updated tutorial: views and optional cards, and search across NEXUS.
- Edit dashboard: every card has Less, Normal and More information (on Network, Less shows only download and upload, More shows a bigger graph, the totals and the adapter details).
- Edit dashboard: a card you hide slides to the end and the others close the gap, instead of leaving a hole in the middle.
- Devices: you can add your own photo for models that have none (it stays on the PC and a plain background is removed automatically).
- Stream Deck: switching the sound device no longer hangs or shows a failure when Windows is slow, and the battery key remembers the device and its last battery even when it drops off the list.
- Beta versions (Options → Updates → Get beta versions): get new features before everyone else, if you want. Off, you only get final versions.
- Stream Deck: battery, sound and music keys redesigned with large text. Battery shows as a cell with a big %; the sound device name and the song title show in full (in pages if they are long).
- Earbuds: battery of each side and of the case, with Stream Deck keys (one overall and one per side). AirPods and Beats too, if you turn on the option in Devices (it only listens to the Bluetooth signal they already send; nothing leaves the PC).
- Dashboard your way: above the cards you pick the view (Normal, Game, Work, Stream or your own). In “Edit dashboard” you drag the cards, hide the ones you don’t use and choose the view that opens by itself when you start a game.
- Stream Deck: new key styles (needle, liquid, level meter, oscilloscope and a giant graph across several keys), rolling numbers and carousel, where one key shows up to 4 sensors.
- Stream Deck: new keys for 1% low and minimum FPS, a counter, the live NEXUS symbol, game cover art with hours played, closing a frozen game and the FPS limit, without RivaTuner on NVIDIA cards.
- Search all of NEXUS: press Ctrl+K (or /) on any page, or Search in the sidebar, and type what you want to do, like “less lag”, “slow PC” or “quiet mic”. It takes you straight to the right box or setting, even on another page, and tolerates typos. It runs only in the browser: nothing leaves the PC.
- Switching themes and pages is smoother: each page opens with your colours and style already applied, changing page has a short fade with the sidebar staying still, and changing theme fades instead of jumping.

## v2.8.0
[⬇ full zip](versoes/v2.8.0/NEXUS-Monitor-v2.8.0.zip?raw=1) · [update](versoes/v2.8.0/NEXUS-Monitor-v2.8.0-update.zip?raw=1)

- New look: the main cards become solid colour blocks (with the tick rings and dot numbers), the others are glass with a fine grid, and the background has a dot grid. On every page.
- New NEXUS symbol: an N made of four bars, animated. In the icon next to the clock and in the sidebar, the middle bars rise and fall with processor and graphics card usage.
- Redesigned Stream Deck: larger dot numbers that are easy to read on small keys, graph as dot columns, tick ring, new Block style (the whole key in the sensor colour) and a new settings panel.
- Stream Deck: new button to switch the PC sound to a device of your choice (headphones, speakers or microphone). The key shows which one is in use.
- New Instrument style (becomes NEXUS's look; the others stay in Options → Appearance). Main numbers on a dot-matrix display, rings made of ticks, cores as capsule bars where only the busiest one is colored, titles without shouting capitals, calm cards with thin borders and no glow.
- Redesigned themes: every palette was rebuilt from scratch with colors calculated to have the same contrast in every theme, less neon, more readable text and warning colors that stand apart from the accent.
- Redesigned menu of the icon next to the clock: CPU, RAM and GPU with bars, switches instead of checkboxes, each theme shows its colors and rounded corners on Windows 11. The panel that appears on mouse hover has the same look.
- Files between phone and PC (Options → Phone and remote): through the NEXUS page on the phone (FILES card) and the LocalSend app (free, Android and iPhone), always inside your home network. Sends and receives files and messages; each phone or transfer is accepted on the PC.
- Update programs (Deep Scan → Programs): checks installed programs for new versions with Windows' winget and updates one, the selected ones or all, without windows. Only goes online when you press the button; winget's telemetry can be turned off.
- More headsets with battery: Razer BlackShark V2 HyperSpeed, Razer Kraken V4 and Sony INZONE H5.
- Sound game mode (in Headphones and microphone): Windows mixes sound in smaller blocks, with less delay (e.g. 10 ms → 2.7 ms), on any headset whose driver allows it.
- More brands with battery (protocols from the open source Halo Battery project): HyperX Cloud II Wireless, Cloud Flight, Cloud Alpha Wireless, Cloud Alpha 2, Cloud III S, Cloud Core; MSI wireless mice (VERSA, Clutch GM31/GM41, STRIKE PRO); Logitech G435; Glorious Model O/D Wireless; Rapoo VT7/VT9/V700.
- Lighter: battery-only devices are read every 15 to 30 seconds instead of every 4, and the device scan reads each one only once.
- HyperX Cloud III Wireless and Cloud II Core Wireless: the receiver no longer shows up as "general compatibility"; it shows the battery, whether it is charging and, with the headset off, it shows as off.
- 3D sound in your headphones (in Headphones and microphone): Windows Sonic, free and built into Windows, or Dolby Atmos / DTS if installed, in one click.
- Razer Hammerhead V3 X HyperSpeed: the earbuds show up in Devices with the battery of each one (left and right), whether they are connected or in the case, and the low-battery alert.
- Every mouse, any brand: pointer speed, wheel lines and double-click speed right on the mouse card, plus shortcuts to measure the real rate and test the double click.
- General compatibility: it was turned off by a bug (a duplicated brand in the list); Logitech/Razer mice and headsets the brand module misses now show up too, and headsets are recognised by name.
- General compatibility: wired mice (like MSI ones) no longer show up as "Wireless receiver"; when the name is missing it now comes from the USB device itself.
- The equalizer no longer fails with "(403) Forbidden" on some networks: the engine tries several servers and, if none works, uses the file you downloaded to your Downloads folder.

## v2.6.1
[⬇ full zip](versoes/v2.6.1/NEXUS-Monitor-v2.6.1.zip?raw=1) · [update](versoes/v2.6.1/NEXUS-Monitor-v2.6.1-update.zip?raw=1)

- General compatibility: mice, keyboards, controllers and headsets of any brand now show up in Devices, with the battery when the device itself or Windows reports it (includes Bluetooth headphones and earbuds).
- Analyse the microphone: records 8 s, measures voice level, background noise, electrical hum and echo, and sets the gain for you. Then you hear the same recording with and without the improvement.
- Noise gate and compressor on the microphone (free ReaPlugs plugins, downloaded only if you want). Low mic quality warning (e.g. 16 kHz) with a switch to 48 kHz, and a warning when Discord, NVIDIA Broadcast or others are also processing your voice.
- Improve the microphone: Clear voice, Radio voice, Less noise and Less hissing "s" modes, mic gain and a record-5-s-and-listen test. Uses the same equalizer engine, in Discord, games and everything.
- Equalizer: new Sound clarity mode (clearer voices and detail, less muddy sound) and Bass boost (strong bass), and a refined Music mode. With recognised headphones, also in a corrected version.
- Redesigned equalizer: a big graph where you drag the points, new faders, presets with previews, your own saved presets, A/B comparison (hear without the equalizer while holding) and parametric mode with drag, mouse wheel and double-click.

## v2.6.0
[⬇ full zip](versoes/v2.6.0/NEXUS-Monitor-v2.6.0.zip?raw=1) · [update](versoes/v2.6.0/NEXUS-Monitor-v2.6.0-update.zip?raw=1)

- Gallery on your phone: watch clips (with seeking) and download screenshots and videos over the home network, if you turn the option on on the PC.
- Home network (new menu): who is connected to your router, new-device warning, ports the router opened to the internet, a warning if the router changes (possible attack) and slow network cable. It only talks to the home network, never the internet.
- Gallery (new menu): screenshots and clips from Steam, Xbox Game Bar, NVIDIA, AMD, Medal, OBS and Win+PrtSc in one place, by game.
- Microphone: a shortcut in any program, talk only while holding a key, mute all mics and an on-screen warning while muted.
- Phone as the PC’s mouse and keyboard (trackpad, typing, arrows, Alt+Tab), in the PC control card.
- Achievements have their own menu and unlock colour themes and styles (the Windows 98 style only comes from an achievement). If you were already using one of these, you keep it.
- Xbox and PlayStation controllers (DualSense and DualShock 4): battery in NEXUS, on the Stream Deck and on your phone.
- How much battery time is left on mice, keyboards, headsets and controllers, based on how fast it drops.
- Mouse and keyboard stats (keys, clicks, metres of mouse, key heatmap and actions per minute in each game) and achievements that unlock new themes.
- PC Health: dust warning (the PC runs hotter than a few months ago under the same load), memory leaks, programs working while the PC is idle (hidden miners) and who used the camera and microphone.
- Network: internet use per program per month, open ports with a warning for new programs, forgotten VPN or proxy, and a warning when the hosts file changes.
- Staggered startup: startup programs open one at a time, after the PC settles.
- Notification when a Steam or Epic game finishes updating, and USB 3 devices plugged into a USB 2 port.
- All of this stays on the PC: nothing is sent to the internet.

## v2.5.4
[⬇ full zip](versoes/v2.5.4/NEXUS-Monitor-v2.5.4.zip?raw=1) · [update](versoes/v2.5.4/NEXUS-Monitor-v2.5.4-update.zip?raw=1)

- Fixed the «Port 8765 is already in use» error that sometimes showed on start: programs launched by NEXUS kept the port.
- Settings: the Updates, Integrations, Backup and About tabs showed up empty. Fixed.
- The «All good» bar no longer shows: the top bar only appears when there is a warning.

## v2.5.3
[⬇ full zip](versoes/v2.5.3/NEXUS-Monitor-v2.5.3.zip?raw=1) · [update](versoes/v2.5.3/NEXUS-Monitor-v2.5.3-update.zip?raw=1)

- Full code review: 35 problems fixed, including «Teach NEXUS» never showing the values after saving (old recipes are recovered), Windows commands with no time limit that could leave pages hanging, an unresponsive Discord exhausting NEXUS and a game start handled twice.
- Lighter: keyboard shortcuts no longer add lag to every key, the Optimize page opens faster and the sensors and game detection use less CPU and write less to disk.
- NEW INTERFACE: a menu on the left with everything sorted by topic (Dashboard, Games, Optimize, Devices, Hardware, Drives, Network, PC health and Settings), with a title and a line explaining each section.
- Settings reorganized by topic in a large panel: General, Appearance, Alerts and limits, Updates, Privacy, Phone and remote, Integrations, Backup and About.
- Devices sorted by type (mice, keyboards, headsets) and remembered even after restarting: the ones that are off appear separately with their last battery and are removed by themselves after 7 days without showing up (or when you remove them).
- Stream Deck: a device that is off shows its last known battery, in grey. Fixed: the plugin had not installed since 2.5.1 (build error).
- New tutorial: it goes through the pages (Monitor, Performance and Deep Scan), opens each tab and shows the main features with tips, including what Game route is.
- Each box now says right away, in one line, what it is and what it does (the full explanation is still in the ⓘ). All titles now look the same, without icons on only some.
- First aid: each step has "go" to the right box, and there are new guides (game that will not open because of the anti-cheat, devices not showing up, equalizer, NEXUS closed, Stream Deck plugin).
- Fixed: the setup assistant never appeared by itself after the tutorial; settings are no longer lost if the PC turns off while saving; links to another tab on the same page now work.
- Teach NEXUS: it works out by itself what each reading is. You say what you want to teach (battery, charging, DPI or something else), it reads the device several times, ignores what changes by itself and suggests the most likely one with the explanation and the confidence. The battery is also recognised by its voltage (mV).
- Testing the monitor from the phone runs the test on the PC monitor (the phone works as a remote to change screens); before it tested the phone screen.
- The Stream Deck plugin always updates by itself together with NEXUS (no question, no need to run the plugin installer).
- Devices show up much faster: they are all read at the same time and each appears as soon as it answers.
- Games: NEXUS no longer pauses OneDrive, Dropbox, Google Drive and iCloud Drive (with Documents in the cloud, games froze or would not open), does not talk to the mouse and keyboard during games, and the mouse hook is only on when really needed.
- Stability test with Normal, Strong and Extreme strength, and up to 60 minutes.
- Game boost: never touches the game or its anti-cheat (with an anti-cheat running it no longer cleans RAM or changes the game priority: that caused launch errors and broken image).
- Graphics card fans stopping at idle (0 RPM mode) no longer trigger the stopped-fan alert.
- Stream Deck: the battery key only lists devices with a battery and updates faster.
- Fixed: right after updating, an empty green bar could appear on the home page.
- Games with anti-cheat: NEXUS never opens the game to read its memory (it only asks for the file path, like Task Manager). Before, screen time and game start did that and some anti-cheats showed an error or closed the game.
- Faster keyboard in games: shortcuts, Snap Tap and game mode no longer wait for the settings file on every key press (could cause small delays). Snap Tap turns itself off in games with anti-cheat.
- Equalizer: moving a band or filter turns it on right away (before it stayed off and seemed to do nothing) and it works on devices with modern Windows 11 drivers (composite effect lists). If it did not work, press prepare again.
- Automatic update: if it cannot install it no longer stays "installing" forever (it leaves the zip in Downloads) and the startup cleanup no longer deletes the folder of an update in progress.
- Stream Deck plugin: the installer also works from the update zip and checks that the copied plugin really is the new one (tries 3 times if Stream Deck still has it open).
- Stability: an unexpected error no longer closes NEXUS without explanation (it is logged in nexus_crash.txt); ping, the Stream Deck plugin and the stability test no longer die on an error.
- Headsets: fixed the reading that could write to the wrong memory (random NEXUS crashes).
- Security: a website open in the browser can no longer talk to NEXUS by faking another address (DNS rebinding), and what other PCs on the network send is checked before it is shown.
- Devices taught to NEXUS: only the recipe data is read (before it read everything every few seconds) and fixed a case where taught values never showed up.
- Security: removing an old driver no longer lets hidden options be added to the Windows command (one quote in the device name was enough).

## v2.5.2
[⬇ full zip](versoes/v2.5.2/NEXUS-Monitor-v2.5.2.zip?raw=1) · [update](versoes/v2.5.2/NEXUS-Monitor-v2.5.2-update.zip?raw=1)

- Automatic updates: always use the full package (works from any version), can install by itself (never during a game) and deletes what it downloaded. Button to the GitHub page.
- Ignored warnings: they stop counting once the problem goes away (e.g. RAM back to normal) and the indicator is now discreet.

## v2.5.1
[⬇ full zip](versoes/v2.5.1/NEXUS-Monitor-v2.5.1.zip?raw=1) · [update](versoes/v2.5.1/NEXUS-Monitor-v2.5.1-update.zip?raw=1)

- Stream Deck: battery keys show the device name (e.g. VIPER, G502 X, CLOUD III).
- Fixed: the "Teach it to NEXUS" list did not show devices. HyperX Cloud III Wireless show their auto-off time.

## v2.5
[⬇ full zip](versoes/v2.5/NEXUS-Monitor-v2.5.zip?raw=1) · [update](versoes/v2.5/NEXUS-Monitor-v2.5-update.zip?raw=1)

- NEW CONTROLS TAB (Performance): Razer and Logitech mice, keyboards and headsets without Synapse or G HUB. DPI, DPI stages, polling rate (up to 8000 Hz), battery, sleep time, MX wheel, F keys and "hear my voice". Only what your device has is shown, with a drawing that looks like it.
- DPI and polling rate per game: they change by themselves when the game opens and go back when it closes.
- Macros: record keys and clicks and replay them once, several times, while held or on/off.
- Your own shortcuts, also with mouse side buttons and only in one game or only on one keyboard/mouse: macro, rapid click (turbo), next/previous DPI, precision DPI, microphone, music, small panel, measure FPS, open a program, type a text.
- In anti-cheat games, macros and turbo stay off (they could get you banned) unless you allow them.
- Headset and microphone of any brand: choose the device, volume and mute.
- Equalizer for all PC sound, set up by NEXUS in one click (no windows, extra programs or restart): simple 10-band or advanced mode with filters, drawn curve, presets and, for over 60 known headsets, a sound correction made for them (AutoEq).
- Tests: real mouse rate, double click (failing buttons) and keys (on-screen keyboard).
- Low battery warning for mouse, keyboard and headset.
- HyperX Cloud III Wireless headset battery (found by NEXUS, no NGENUITY needed).
- Game mode and Snap Tap: hides the Windows key, Alt+Tab and Alt+F4 while you play (and turns on Razer keyboards' game mode); Snap Tap on any keyboard (turns itself off in CS2).
- Razer Viper Ultimate battery (the receiver only answered the long request).
- Battery of SteelSeries (Arctis and Nova), Corsair (Void, HS) and HyperX (Cloud Alpha, Cloud II, Cloud Flight) headsets. Discover mode: teach NEXUS a device it does not know.
- Wallpaper colours fixed: uses the image's real colours and no longer reverts to the previous theme on reload.
- Sleeping wireless mouse: NEXUS shows "asleep" and keeps the last values instead of an error.
- Stream Deck: new Battery key; PC stat shows every sensor again.
- Stream Deck: device battery, DPI (press to change stage), microphone and one key per macro.
- PC status warnings (e.g. a disk that may fail) can be ignored: disk ones until they change, others for 1 hour.
- Keys and buttons: click a key on the drawn keyboard (or a mouse button) to swap it, turn it off, add turbo, a macro, DPI, music…
- History: the chart shows the whole chosen period and the scale adapts to the values (lines are no longer flattened).
- Fixed: Alt+Shift+N and Alt+Shift+M also toggled the overlay.

## v2.4.3
[⬇ full zip](versoes/v2.4.3/NEXUS-Monitor-v2.4.3.zip?raw=1) · [update](versoes/v2.4.3/NEXUS-Monitor-v2.4.3-update.zip?raw=1)

- The game route is safer: if you close the game while it is still turning on, it still turns off, and a test never turns off a route a game is using.
- Performance and Deep Scan: cards that could stay blank when Windows returned no data (screen time, click delay, RAM test, what keeps the PC awake, cleanup, disk speed).
- 2nd monitor and small panels no longer show the new-version notice.
- Classic and Blocks styles: core temperatures no longer spill out of the card on phones.
- Missing translations.

## v2.4.2
[⬇ full zip](versoes/v2.4.2/NEXUS-Monitor-v2.4.2.zip?raw=1) · [update](versoes/v2.4.2/NEXUS-Monitor-v2.4.2-update.zip?raw=1)

- Fixed: the small panel looked squashed (narrow cards with no values).
- The 2nd monitor panel and the small panel close with Esc or the ✕ in the corner.

## v2.4.1
[⬇ full zip](versoes/v2.4.1/NEXUS-Monitor-v2.4.1.zip?raw=1) · [update](versoes/v2.4.1/NEXUS-Monitor-v2.4.1-update.zip?raw=1)

- Fixed: the 2nd MONITOR button (and SMALL PANEL) opened a page showing "404" instead of the panel.

## v2.4
[⬇ full zip](versoes/v2.4/NEXUS-Monitor-v2.4.zip?raw=1) · [update](versoes/v2.4/NEXUS-Monitor-v2.4-update.zip?raw=1)

- NEW THEMES: 17 colour schemes (Vampire, Nordic, Ocean, Sakura, Old paper, Classic 98, High contrast...) and 7 styles that change the look of every page: Neon, Simple, Old terminal, Classic, Glass, Blocks and Elegant. One-click ready-made looks and font, corner, background, size and animation tweaks (Options → Appearance).
- MY THEMES: save your look with a name and share it as a file. Whoever imports it gets the same look. Nothing goes to the internet.
- The game route never changes mid-match (that would disconnect you from the server): it turns on as soon as you open the game, for the servers it has used before.
- GAME ROUTE (optional, like ExitLag): in Performance → Network, one button sets it all up. NEXUS installs Cloudflare WARP, finds each game's server, measures both routes and only uses Cloudflare's when it's faster, for that game only. It asks for permission first and shows "CLOUDFLARE ROUTE" at the top and in the overlay while active.
- WHERE IS THE LAG?: traces the path to the game server and tells you whether the delay is at home, at your ISP or due to distance.
- Stream Deck with separate actions: PC stat, Music, NEXUS buttons and Open game (opens a game with one key). New buttons: Deep Scan and Cloudflare route.
- PC startup: each program that slowed startup shows once (with its worst delay) and has buttons to remove it from startup or uninstall it. Windows parts are marked.
- Cards that don't apply to your PC no longer show: thermal paste without a hotspot sensor, Wi-Fi when you're on cable, NVIDIA App when it isn't installed, GPU control on non-NVIDIA cards, Steam space without Steam.

## v2.3.1
[⬇ full zip](versoes/v2.3.1/NEXUS-Monitor-v2.3.1.zip?raw=1) · [update](versoes/v2.3.1/NEXUS-Monitor-v2.3.1-update.zip?raw=1)

- Uninstall from inside NEXUS: in OPTIONS → GENERAL → UNINSTALL and in the menu of the icon next to the clock. It opens the uninstaller, which shows what will be removed and asks before deleting.
- NEXUS files now have English names: INSTALL NEXUS.bat, UPDATE NEXUS.bat, UNINSTALL NEXUS.bat and INSTALL STREAM DECK ADDON.bat. The Portuguese text is in README.pt.txt and CHANGELOG.pt.txt.
- The installer, updater and uninstaller speak your Windows language (Portuguese, English, Spanish, French or German), including the answer keys.
- Fixed: updating didn't rebuild the Stream Deck plugin when it couldn't find the app (the new music keys didn't show up). It now rebuilds whenever the plugin is installed.

## v2.3
[⬇ full zip](versoes/v2.3/NEXUS-Monitor-v2.3.zip?raw=1) · [update](versoes/v2.3/NEXUS-Monitor-v2.3-update.zip?raw=1)

- DEEP SCAN organised in tabs: Analyse (the map and folders), Clean, Health and Programs. Everything about drives is there: SSD life (TB written and daily rate), optimise drives (TRIM/defrag), hidden space, save the SSD, Steam space and forgotten programs.
- PERFORMANCE reorganised: Hardware only has the parts, System has Windows and drivers, and a new PROBLEMS tab gathers everything for when something goes wrong (first aid, crashes, tests, repair, slow boot, PC that won't sleep, support zip).
- NVIDIA App: one button turns off the app, overlay, startup, service and its tasks (driver and Control Panel stay). "Keep it off" turns it off again every time NEXUS opens.
- Games: stutters counted per session with the worst minutes, loading time per drive, close programs while gaming and reopen them after, active overlays and launch games from your phone.
- Hardware: power supply (enough or not, with peak alert), what limits boost, upgrade simulator, inventory with serial numbers and warranties, peripheral batteries and old graphics drivers.
- Optimise: right-click menu (hide entries and Windows 11 classic menu), hidden scheduled tasks and more unneeded services.
- Network: network priority for the game, lag test with a full network (bufferbloat), who is using the internet, Wi-Fi (signal and channel) and sharing: read-only link and copy settings from another PC at home.
- System: Windows security, Windows version and how long it's supported, latest updates (uninstall one), default apps (alert if they change) and new alerts.
- Home: my PC (shareable image) and before/after changing parts.
- New alerts: fan stopped, hot PC while idle, PSU at its limit, low battery and default apps changed.
- Stream Deck: music keys (with the cover of what's playing), next, previous and volume.
- Dashboard in a window: full screen on the 2nd monitor or small on top of the game (Alt+Shift+N). Colours from your wallpaper.
- More tools: screen time, click latency, GPU thermal paste (core vs hotspot), RAM test, Steam space, what keeps the PC awake, first aid and an anonymous support zip.
- A graph of each game session, FPS per euro in the upgrade simulator, old graphics driver warning, uninstall old drivers (System) and forgotten programs (Deep Scan → Programs).
- Processes: click the name to see what it is and whether it is safe to close. At the top of the dashboard, the PC status in one sentence.
- Deep Scan: drive warnings now say why and what to do. Optimise: each category shows the estimated gain. Dashboard in a window with Edge, Chrome, Brave or Vivaldi.
- SIMPLE button in Performance: very simple explanations on every card.
- Fixed: the Stream Deck plugin no longer closes because of a duplicated translation, and the installer deletes the old plugin before compiling.
- Fixed in the installer: the folder picker no longer opens hidden behind the console (and if it does not open, it asks for a typed path); the chosen folder is no longer lost when the administrator is another Windows account.

## v2.2.2
[⬇ full zip](versoes/v2.2.2/NEXUS-Monitor-v2.2.2.zip?raw=1) · [update](versoes/v2.2.2/NEXUS-Monitor-v2.2.2-update.zip?raw=1)

- Fixed: the Stream Deck plugin closed right after starting since 2.1 (Stream Deck then disabled it).
- Checks for updates every time NEXUS opens and every hour (if the GitHub connection is on).

## v2.2.1
[⬇ full zip](versoes/v2.2.1/NEXUS-Monitor-v2.2.1.zip?raw=1) · [update](versoes/v2.2.1/NEXUS-Monitor-v2.2.1-update.zip?raw=1)

- Fans: curves by CPU or GPU temperature, or a fixed speed (Full mode).
- FPS thieves: when FPS drops, NEXUS sees which programs were using the processor.
- In-game ping (latency, jitter and loss) and the fastest DNS in one click.
- Weekly or daily automatic cleanup, never during a game.
- BIOS and old drivers, with the official pages.
- Streaming mode (Alt+Shift+P): hides IPs, PC name and folders.
- Your PC compared with others and expected FPS.
- Phone notifications (ntfy app), even away from home.
- Overlay with font, colors, border, ping and frametime graph.
- Setup assistant and Wake-on-LAN to turn the PC on remotely.
- Performance organized in tabs (Home, Games, Optimize, Hardware, Network, System) with explanations behind the ⓘ.
- One-click scenarios (Quiet, Normal, Maximum and your own), do not disturb in games and automatic FPS limit.
- Graphics card stability test, checks (monitor Hz, XMP, PCIe), battery and monitor test.
- Crashes explained, repair Windows (SFC/DISM), startup time and programs as administrator.
- Disk speed and duplicate files in Deep Scan; SSD wear from SMART.
- Notify, sleep or shut down when a download finishes, other PCs at home and share results as an image.

## v2.1
[⬇ full zip](versoes/v2.1/NEXUS-Monitor-v2.1.zip?raw=1) · [update](versoes/v2.1/NEXUS-Monitor-v2.1-update.zip?raw=1)

- Updates from GitHub: NEXUS tells you when there's a new version and installs it with one button, with no Windows prompt. You can turn it off in Options.
- Temperature and usage history: last hours or 7 days, on the main page.
- Summary of every game session: time, average FPS, worst 1% and peak temperatures.
- Disk health (SMART) in Deep Scan and graphics driver version in Performance.
- Power saving when idle, settings backup, search in options and PC report.
- CPU or GPU bottleneck and overlay warnings (temperature, full RAM, FPS drops).
- Per-game FPS limit (with RivaTuner) and NVIDIA card power limit.
- Windows startup: turn programs that open with the PC on and off.
- Processor and RAM stability test, with max temperature and errors.
- Phone: home screen icon and PC control (music, volume, overlay, sleep, shut down).
- Stream Deck: new keys (overlay, measure FPS, clean RAM, boost, bottleneck, play time).
- Discord status with the game and FPS (optional).

## v2.0
[⬇ full zip](versoes/v2.0/NEXUS-Monitor-v2.0.zip?raw=1) · [update](versoes/v2.0/NEXUS-Monitor-v2.0-update.zip?raw=1)

- Per-game profiles: choose overlay, boost and optimizations for each game; they turn on by themselves when the game opens and go back when it closes.
- Measure FPS for real: records every frame and compares before and after optimizations (Alt+Shift+M in game).
- Smaller updates: the update zip only contains the files that changed.
- Updates for users up to 2 versions behind (the update zip works for 1.8 and 1.9).

## v1.9
- Performance page: more than 50 Windows gaming optimizations (power, games, system, network), adapted to your PC (laptop or desktop, Intel or AMD, NVIDIA, AMD or Intel), with the estimated gain and a choice of what to apply. Everything can be restored.
- Windows debloat: privacy, ads, Copilot, Recall and the apps that come with Windows.
- In-game overlay with FPS, CPU, GPU, temperatures and RAM: choose what shows and drag it anywhere. Shortcut Alt+Shift+O.
- Game boost: high priority, maximum performance and clean RAM only while you play.
- Simple mode: just the essentials, no IPs or technical details.
- The controller tester moved into the Performance page.
- Options organized in tabs, with theme and language inside.

## v1.8
- Speed test in the NETWORK card: download, upload and latency (idle and under load), with the nearest Cloudflare server. Only runs when you press it.
- srgb
- SignalRGB colours: the theme follows the effect in real time on the pages, the tray menu and the Stream Deck, with adjustable delay. The plugin stays on this PC only.
- SignalRGB colours: the theme follows the effect in real time on the pages and the tray menu, with adjustable delay. The plugin stays on this PC only.
- Program uninstaller in Deep Scan: several at once, silent mode, forced removal and leftover cleanup (folders, shortcuts, registry, services, tasks and firewall), with a registry backup.
- What's new button and guided tutorial (you can watch it again in Options).
- Cleaner main page: disks now live only in Deep Scan and all sensors are visible, in two columns.

## v1.7.1
- Installer: choosing another folder works again and you can type the path by hand.
- The updater finds the NEXUS install folder by itself again.
- Options > Folders: buttons to open the settings folder and the NEXUS folder.

## v1.7
- Proper installation: you choose the folder and shortcuts, and NEXUS shows up in Settings > Apps.
- Controller test page, with vibration on Xbox, DualShock 4 and DualSense controllers.
- Deep Scan: the Recycle Bin and old Windows logs are now part of the cleanup.
- Smoother graphs and NEXUS's own alerts on top of games.
