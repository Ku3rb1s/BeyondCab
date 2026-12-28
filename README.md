<div align="center">

<img src="bilder/icon.png" width="112" alt="BeyondCab">

# BeyondCab

**Step out of the cab.**<br>
Get out, walk around your truck, couple by hand, sign your papers, refuel, fix breakdowns and take a break – on foot and in first person in **Euro Truck Simulator 2** and **American Truck Simulator**.

[![Version](https://img.shields.io/badge/Version-v1.6.1-ff9500)](../../releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb)
![ETS2 and ATS](https://img.shields.io/badge/Games-ETS2%20%7C%20ATS-34c759)
![Free](https://img.shields.io/badge/free-no%20account-ff9f0a)

### [⬇&nbsp; Download BeyondCab](../../releases/latest)

English · [Deutsch](README.de.md) · [What's new?](CHANGELOG.md)

<img src="bilder/einstellungen-160-en.png" alt="BeyondCab in the game: settings menu" width="900">

</div>

## What you get

🚶 **On foot** – Get out once the parking brake is on, then walk, run, jump and crouch. The ground comes from the game's physics, footsteps sound different on every surface, traffic brakes for you and gates open when you stand in front of them.

🔗 **Couple your trailer by hand** – Disconnect the lines, place the chocks, crank the landing gear (or drive it hydraulically), pull the kingpin release – and everything back again. With a checklist, a tug test and a walk-around inspection.

📄 **Real paperwork** – In ETS2 the CMR consignment note from the warehouse worker, in ATS the Bill of Lading. Sign and stamp it yourself and get it back signed at the destination. Plus seals, weighing tickets, dangerous goods papers, toll receipts, ferry and train tickets, driver card or ELD, and police or DOT inspections.

🪪 **Driving licence and fines** – Your licence (ETS2) or CDL (ATS) with classes, ADR and code 95 or endorsements and medical card – with your game profile picture. Police, speed cameras and the shipper check it, notices of fine or traffic citations arrive in your paper folder. And buckle up: without a seatbelt the chime warns you.

⛽ **Pay at the pump** – Open the fuel cap, card into the terminal, PIN, preset an amount if you like, watch amount and litres (gallons in ATS) count up, and get a receipt. Need more? Open the cap again and pay once more. Everything is in the currency you've set in the game, economy mods included.

📦 **Road Trip (ATS)** – On courier jobs you pick up the parcel from the sender, put it on the passenger seat and hand it over to the recipient at the destination – with a delivery note.

🚌 **Coaches (Coach DLC)** – Get out and in at the entrance door, doors at the press of a key, walk the aisle, down the steps – and in the Volvo double-decker up the stairs to the upper deck. A trip sheet records how punctual you were at every stop.

🔧 **Breakdowns** – Patch up small damage yourself with the repair kit from the storage box, or call the breakdown service: a tow truck with beacons and hazard lights pulls up, the mechanic kneels at your wheel, fixes the truck and brings you the invoice. Works in Road Trip cars (ATS) and coaches too.

🏢 **Services on foot** – Park, walk over and press the action key: the recruitment agency opens the driver search, companies show their jobs, the truck dealer opens the showroom. It's the game's own screen, you just don't have to drive up to the marker.

🔦 **And more** – Remote key with windows and truck finder, flashlight, warning lights, chocks and a work light from the storage box, benches for a break, sleeping in the cab, seatbelt, sounds you can tune one by one, controller support.

## Ready in 4 steps

1. **[Download](../../releases/latest)** and run `BeyondCab-Setup-….exe` – it finds ETS2 and ATS by itself and installs into both.
2. **Turn on the developer camera** (once, with the game closed): in `Documents\Euro Truck Simulator 2\config.cfg` or `Documents\American Truck Simulator\config.cfg`, set these two lines to `"1"`:
   ```
   uset g_developer "1"
   uset g_console "1"
   ```
   Getting out uses the game's developer camera. If it's off, BeyondCab tells you after the start.
3. **Start the game** and confirm once that it may load SDK plugins.
4. **Stop, apply the parking brake, press E** – you're standing next to your truck. Ctrl + F7 opens the menu.

BeyondCab itself changes nothing in the game: no mods in the game files, and the setup doesn't touch `config.cfg` either – you set the two lines above yourself.

## Pictures

| | |
|---|---|
| ![Consignment note](bilder/frachtbrief-160-en.png) | ![Bill of Lading](bilder/bill-of-lading-160.png) |
| CMR consignment note (ETS2), signed | Bill of Lading with HAZMAT (ATS) |
| ![Paper folder](bilder/papiermappe-160-en.png) | ![Quick menu](bilder/schnellwahl-160-en.png) |
| Paper folder (P) with sections | Quick menu (hold Tab) |
| ![Refuelling](bilder/tanken-160-en.png) | ![Refuelling in the US](bilder/tanken-us-160-en.png) |
| Fuel receipt, card terminal and pump | The same in ATS: gallons and dollars |
| ![Instructions in writing](bilder/weisungen-160-en.png) | ![ELD](bilder/eld-160-en.png) |
| ADR instructions in writing | ELD record (ATS) |
| ![Storage box](bilder/staukasten-160-en.png) | ![Invoice](bilder/rechnung-160-en.png) |
| Storage box with toolbox (repair kit) and spare fuel can | Breakdown service invoice in the paper folder |
| ![Trip statement](bilder/fahrtabrechnung-160-en.png) | ![Driving licence](bilder/fuehrerschein-160-en.png) |
| Trip statement: what the job really earned | Driving licence (ETS2), sample data |

## Requirements

- Windows 10 or 11 (64-bit)
- Euro Truck Simulator 2 and/or American Truck Simulator **1.62** on Steam, single player – 1.61 is still supported
- **Developer camera on** (see step 2 above)
- On laptops F7 may need the **Fn** key (Ctrl + Fn + F7) – the menu key can be changed in the menu or in `beyondcab.ini` (`menu_key_ctrl`)
- After a game update some features may stop working until a new version comes out. The plugin checks at start-up whether everything still fits and only switches off the affected part. After a game update it tells you once how things stand; the check report (`BeyondCab\beyondcab_report.txt`, menu › Game version › Open) lists every spot it checked – handy for bug reports

---

## All the details

<details>
<summary><b>Walking</b></summary>

- Get out with the action key once the parking brake is on. The door opens and you're standing next to the truck – on the passenger side too. If a wall blocks the driver's door, you get out on the other side
- Getting in and out shown (can be turned off): up from the seat to the door, down the steps to the ground outside; getting in, onto the first step, up into the cab and sit down – at the driver and passenger door, left- and right-hand drive
- Walk, run, jump, crouch. Slower uphill, slight head bob, adjustable body height
- The ground comes from the game's physics: pavements, ramps, stairs, loading docks. Crash barriers, fences and vehicles stop you
- Footsteps sound different on asphalt, gravel, grass, metal, snow and wood, and wet in the rain and on wet ground
- AI traffic brakes for you and honks if you stand on the road too long
- Gates and barriers at company yards open when you stand in front of them (ETS2)
- Services on foot (can be turned off): recruitment agency, job list at companies and truck dealer. The place has to be discovered, the agency and the dealer have opening hours, and a company needs to have jobs right now
- Running and crouching: hold the key or press it once, set separately for keyboard and controller. Under a low ceiling you stay crouched
- Optional arrows at the top of the screen show where your truck, trailer and the warehouse worker are

</details>

<details>
<summary><b>In the truck</b></summary>

- Switch to the passenger seat (look at the other seat) or lie down on the bed in a sleeper cab (stopped with the parking brake on, look back over your shoulder towards the middle of the cab). The plugin finds out by itself whether your truck has a bed
- Loading screen (optional): after starting the game or loading a save the screen stays black until the surroundings have loaded
- On the bed: hold the key to sleep (using the game's sleep dialog)
- On the passenger seat and the bed the truck doesn't drive off: throttle, brake, steering and controller don't reach the game there, the mouse for looking around does
- On the passenger seat and on the bed it sounds like the cab, not like outside
- Alarm clock (optional): after sleeping – with the game's key in the truck, on the bed or at a bench – an alarm rings. Two tones, own volume
- Warm up the engine (optional): revving it cold (oil below 50 °C) slowly wears the engine. While you sleep it cools down, so after a night’s rest you start cold
- Departure check after a break and when loading a save (optional), not only after coupling
- Driving time (optional): in ETS2 you insert your driver card into the tachograph at the start of your shift, in ATS you log in to the ELD. Driving and rest time show at the top right, and the device prints the daily printout or ELD record – with the weekly total. The paper folder holds the weekly summary: a 24-hour strip per day with driving, work, breaks and rest, the totals and anything too long or too short. Everything is saved per profile. In ETS2 border crossings are recorded too, automatically or by entering the country at the first stop

</details>

<details>
<summary><b>Coupling by hand</b></summary>

- Uncoupling: disconnect air and electric lines, place the chocks, crank the landing gear down, pull the kingpin release
- Coupling: back under, check the fifth wheel, connect the lines, crank the landing gear up, remove the chocks. Then a tug test
- Hydraulic landing gear (car transporters, for example) works with a button instead of a crank – with its own steps and sounds
- Optional extra steps: safety catch on the coupling handle, trailer parking brake (red button), light check
- A checklist guides you from backing up to the trailer to the last step, and tells you if the game option “Advanced trailer coupling” is still off. If something ever gets stuck, “Coupling stuck?” in the menu resets the steps
- After coupling, walk around truck and trailer once: tyres, lights, load and doors, and the reefer unit on refrigerated trailers

</details>

<details>
<summary><b>Jobs and papers</b></summary>

- On every job a warehouse worker stands next to the trailer and hands you the papers: in ETS2 the multi-part CMR consignment note, in ATS the Bill of Lading – with companies, cities, cargo, weight and plates from the job
- You sign with the mouse and stamp it yourself. Your company comes from your game profile (or set your own), with your name as the driver
- At the destination you hand them to the worker and get them back signed after unloading. A checklist shows what is next at loading and at the destination (chocks, seal, consignment note); G hides it, holding G skips loading or unloading on foot. “Skip parking” counts as the hand-over
- Sealed trailers, your own trailer with a loading sheet, pallet exchange (ETS2), weighing tickets for tank, silo and bulk loads
- Your own trailer on foot: park in the marked loading area. Once both wheel chocks are placed at the sender, the loader gets the signal and the game loads. At the destination it unloads after you hand over the consignment note – no getting back in to press Enter
- Dangerous goods: in ETS2 per ADR with instructions in writing, in ATS per 49 CFR with HAZMAT marking and the ERG guide
- Police or DOT inspections: when the police stop you, they check your papers, driver card or ELD and, for dangerous goods, your equipment. Anything missing costs a fine
- At the destination the receiver notes delays and damage on the consignment note – from a small remark to a damage report
- Refrigerated trailers: print the temperature record at the reefer unit
- Toll booths, ferries and the Channel train hand you a toll receipt or ticket with the price the game charged
- Trip statement per job: pay, tolls, ferry or train, fines, your own invoices and the diesel you used, plus the result of the week. Every amount is checked against your account; if something doesn't add up, no total is shown
- Reefer unit (optional): now and then it fails on a job, for example the motor stops or the evaporator ices up. The alarm light comes on, and you fix it at the unit
- Invoices: the breakdown service and towing through the game's assistance (F7) send an invoice with place, items and the local VAT
- Ferry port check (ETS2, optional): before the ferry to Britain, and from Greece and Albania to Italy, you check the trailer for stowaways. BeyondCab reminds you when your route uses the port or you stand there. Skip it and you risk a penalty on arrival
- Everything is in the paper folder (P), sorted into sections – also while the truck is standing. On the consignment note, notices, invoices, licence, weighing ticket and printouts the right mouse button works as a magnifier. Your latest papers are kept in the menu under Papers and can be saved as PDF

</details>

<details>
<summary><b>Driving licence, checks and fines</b></summary>

- Your driving licence (ETS2) or CDL (ATS) as a card: name, date of birth, photo (your game profile picture or your own), classes, ADR certificate and code 95 – in ATS CDL class, endorsements and DOT medical card. Set it up in the introduction or under Paper folder › Licence
- When you accept a job, a card at the top right shows whether your licence covers it. Without a valid ADR certificate or hazmat endorsement the shipper won't hand out dangerous goods papers
- Police and DOT check class and certificates, ATS weigh stations check CDL and medical card. Certificates expire – you get a reminder a week before and renew them in the menu
- After a check or a speed camera a notice of fine arrives as a letter: in Germany under the OWiG, abroad with the title in the local language, in ATS as a traffic citation. The country comes from the game, so on map mods too it says e.g. “Kenya Traffic Police”
- Seatbelt with J: without it, above 25 km/h the warning light and chime come on, like in a real car. The police charge for it. Optional: you have to unbuckle yourself before getting out or changing seats

</details>

<details>
<summary><b>American Truck Simulator</b></summary>

BeyondCab notices by itself which game is running – there's nothing to choose.

- Bill of Lading instead of CMR, states instead of countries, dates in US format
- Refuelling in gallons and dollars, odometer in miles
- ELD instead of a driver card, a break after 8 hours of driving (Hours of Service), DOT inspections with three warning triangles and a fire extinguisher
- Own models for the warning light, warning triangle and flare
- **Road Trip**: on courier jobs by car you pick up the envelope, briefcase or parcel from the sender and sign the delivery note, put it on the passenger seat and hand it over to the recipient at the destination. The job then completes by itself. The parcel only shows up in the car once you've put it there. Cars are recognised from the game files, so new car packs should work without an update (“RAM & Dodge” not tested in the game yet)

</details>

<details>
<summary><b>Coaches (Coach DLC)</b></summary>

- MAN Lion's Coach, Scania Touring and Volvo 9700 are recognised. You need driving licence class D (with a trailer DE)
- Get out and in at the front entrance door on the right – the doors open. At the door: tap to get in, hold to open or close the doors
- Walk in the coach: get up from the driver's seat, walk down the aisle to the back row, out over the steps of the front or middle door and back in
- Volvo double-decker: stairs to the upper deck; in the low lower deck your eye height stays below the ceiling
- Storage box at the luggage hold between the axles, fuel cap on the side of the tank
- Trip sheet in the paper folder: every stop with planned and actual time, passengers on and off and how punctual you were
- Optional: walk the coach in the interior view (with the coach's interior sound)

</details>

<details>
<summary><b>Refuelling</b></summary>

- Like the real thing: open the fuel cap, go to the pump, insert your fuel card, type your PIN (set in the menu), optionally the odometer, then refuel at the cap. With large tanks on both sides
- Preset an amount at the terminal (optional): the terminal shows the price per litre (gallon), and refuelling stops exactly at your amount. Enter without an amount fills up
- Not enough? Close the cap, open it again, pay again and keep refuelling at the same pump – both payments are on one receipt
- Refuelling speed: like the game, steady (about 10 l/s) or realistic (about 2 l/s)
- The pump display counts amount and volume, and you get a receipt with the local price, plates and odometer. Take it out of the paper folder with P and read it with the magnifier
- Amounts on receipts, invoices, fines and the pump are in the currency you've set in the game – also from economy mods (e.g. Kenyan shilling)
- Spare fuel can (50 l) from the storage box: carry it to the fuel cap and pour it in, refill it at the pump price at fuel stations
- Works at fuel stations of map mods too (the game reports "at the pump")

</details>

<details>
<summary><b>Repair kit and breakdown service</b></summary>

- Repair kit (optional): take the toolbox from the storage box and set it down at the spot – then patch up the cab with duct tape and cable ties, the engine with coolant and oil, the chassis with cable ties, or the trailer body with patches. Temporary only (at most half, up to 20 % damage); the rest is a workshop job
- Both work in trucks, in Road Trip cars (ATS) and in coaches (Coach DLC) – the repair spots follow the vehicle, e.g. the engine at the rear of a coach
- The kit belongs to the truck and is refilled when you refuel or visit a workshop
- Breakdown service (optional, from the quick menu): set the parking brake and wait a moment – a tow truck (a flatbed in ETS2, a Ford F-350 wrecker in ATS) with beacons, hazard lights and headlights pulls up. The mechanic checks the truck, fixes half of the engine, gearbox, cab and chassis damage and brings you the invoice. If the truck isn't roadworthy, he recommends towing
- The spot for the tow truck is checked (slopes, walls, traffic), and traffic stops
- Invoices from the breakdown service and from towing (the game's assistance, F7) go into your paper folder

</details>

<details>
<summary><b>Remote key, equipment and more</b></summary>

- Remote key: lock and unlock with indicators and an optional short honk, hold at the truck for the windows, hold far away to find it. Follow-me-home and automatic locking
- What you take from the storage box is visible in your hand. Choose the left or right hand, or turn it off (menu › World)
- Light test from the quick menu: low beam and hazard lights stay on while you walk around truck and trailer
- In the storage box behind the cab: warning lights, cones, warning triangle, chocks, fire extinguisher, first aid kit, toolbox, spare fuel can, a battery work light on a tripod and a camping chair. Take them out, place them, pick them up again – they cast real shadows like the game's own objects
- The storage box shows everything in groups: pick with the mouse pointer, the controller stick or the number keys
- Quick menu (hold Tab), benches at rest areas to take a break
- Flashlight in your hand or on your head, with several modes including SOS
- Every sound has its own volume (footsteps, door, fuel cap, remote key, storage box, breakdown service …), 0 % turns it off
- Controller with Xbox or PlayStation symbols, all buttons can be remapped
- Play styles: Relaxed, Realistic or Hardcore, plus up to 8 of your own. They only change procedures and duties, never your keys or personal data
- Menu size 60 to 100 %, for everything BeyondCab shows except the action key hint and the papers
- With a controller you can also use the menu, pay at the terminal and sign papers
- An introduction on first start and "First steps": the first time you get out, couple, refuel or handle papers, a card on the right shows the keys you need – each once, right when you need it
- Grab the menu at an empty spot to move it (e.g. with several monitors), double-click to centre it again
- Several monitors: move the aim point (crosshair, hints and what you look at) to the middle of your front screen – Display › Aim point
- Automatic updates; export and import of settings, plus automatic backups (the last 10) you can restore
- Languages: German, English, Russian (thanks to boss-22-boss), Chinese Simplified and Traditional (thanks to LLBBC), Spanish (thanks to PottyST), Polish, Turkish, French, Brazilian Portuguese, Czech and Hungarian (first version – native speakers welcome, see below)

</details>

<details>
<summary><b>Controls</b></summary>

| Key | Controller | What |
|---|---|---|
| E | X | Action: get out, get in, refuel, couple, papers … (hold where shown) |
| W A S D | left stick | walk |
| Shift | RT | run (hold, can be set to toggle in the menu) |
| Space | A | jump |
| Ctrl | B | crouch (hold, can be set to toggle in the menu) |
| T | LB | flashlight (hold: change mode) |
| K | RB | remote key: tap to lock/unlock, hold at the truck: windows, hold further away: find the truck |
| P | Y | paper folder; 1–4 (controller: D-pad) opens a sheet |
| Tab (hold) | D-pad up | quick menu (also calls the breakdown service) |
| G | D-pad down | checklist off/on; hold: skip loading or unloading on foot |
| J | – | seatbelt |
| right mouse button | LT | zoom; magnifier on papers (move it with the mouse) |
| Ctrl + F7 | – | menu (with search box) |
| Ctrl + Alt + Z | Back (hold) | back to the truck |

All keys and buttons can be changed in the menu under **Keyboard** and **Controller**. Stuck? In the menu under **World**, "Free me" takes you through the wall in front of you and "Teleport" back to the truck.

</details>

<details>
<summary><b>Settings and data</b></summary>

Sounds and lists (benches, fuel stations, parking) are built into the DLL. `Documents\<game>\BeyondCab\` only holds your settings (`beyondcab.ini`), what you've placed, your papers and the plugin's own models (`models\`, created by the plugin). Papers you save as PDF go to `Documents\BeyondCab\Papers`.

Your own sounds: a file with the same name in `BeyondCab\sounds\` replaces the built-in sound (for example `truck_lock.wav`).

BeyondCab writes its own log to `BeyondCab\beyondcab.log`; the game log (`Documents\<game>\game.log.txt`) also lists every message, prefixed with `[BeyondCab]`. Attach `beyondcab.log` when you report a problem – and, if it's there, `beyondcab_trace.txt` (zipped): it holds the last minutes before the game was closed (what the game reported to BeyondCab), so the problem can be replayed without the game.

</details>


<details>
<summary><b>Tested with (ReShade, OptiScaler, Smooth Motion, HDR)</b></summary>

BeyondCab hooks in at the Windows DLLs, behind tools that sit between the game and DirectX or the input. `beyondcab.log` lists every foreign DLL it finds (lines starting with `Layer:`) and where its hooks are.

| Tool | What BeyondCab does | Checked |
|---|---|---|
| ReShade (dxgi.dll / d3d11.dll) | Present and Present1 in the Windows dxgi.dll, each image drawn once | test setup with a foreign dxgi.dll and wrapped swap chain; in-game test open |
| OptiScaler | as ReShade; with frame generation via DirectX 12 the overlay is skipped on that swap chain | in-game test open |
| NVIDIA Smooth Motion / RTX HDR (NvPresent64.dll) | Present is found in a separate process, so the NVIDIA layer is not called during start-up | in-game test open |
| dinput8.dll wrappers | mouse, keyboard and controller blocked at the wrapper and behind it in Windows, only once | test setup with a foreign dinput8.dll; in-game test open |
| HDR (game setting, 1.57+) | menu, papers, hints and flashlight converted to HDR10 or scRGB (Display › HDR) | conversion and shaders checked in tests; in-game test open |

</details>

<details>
<summary><b>Help translate</b></summary>

Polish, Turkish, French, Brazilian Portuguese, Czech and Hungarian are a first version without a native speaker. If you speak one of them – or want BeyondCab in another language – open an [issue](../../issues) with the title “Translation: <language>”. You get the list of all texts as a file (English and your language side by side, about 2,200 lines) plus a short glossary of the game's terms, so the words match what you see in the game. You can also just send corrections for single texts with a screenshot. Translators are thanked by name in the menu and here.

</details>

<details>
<summary><b>FAQ</b></summary>

**Windows warns when starting the setup (“Windows protected your PC”).**
The setup has no Windows certificate. Click “More info” and “Run anyway”. To be sure, compare the checksum with `SHA256SUMS.txt` from the release:

```powershell
Get-FileHash .\BeyondCab-Setup-*.exe -Algorithm SHA256
```

**I can't get out.** Stop first and apply the parking brake. You can turn this off in the menu under **Truck**.

**The menu doesn't appear.** Check the game log for `[BeyondCab]`. If it's not there, the DLL is in the wrong folder or the SDK message at start-up was declined.

**Coupling on foot doesn't start.** Turn on “Advanced trailer coupling” in the game's gameplay options – the checklist reminds you. Then reverse under the trailer until it locks in, apply the parking brake and get out.

**I don't want paperwork.** Shipping papers, fuel card, chocks on jobs and driver card or ELD can each be turned off in the menu.

**I still have “ETS2 Walk” (1.0.x).** Just run the new setup. It removes the old `ets2_walk.dll`, and your settings and papers move to the `BeyondCab` folder.

**My truck is damaged – do I have to drive to a workshop?** Small damage you can patch up yourself with the repair kit, larger damage the breakdown service fixes on the spot. Both are temporary: part of the damage always stays for the workshop. Both can be turned off in the menu under **Repair kit**.

**After locking, the engine won't start with E.** This only happens if "Ignition off too" is switched on under **Remote key** in the menu (off by default): unlocking doesn't switch the ignition back on. Switch the option off, or switch the ignition on first (the game's engine electrics/ignition key under Options › Controls) and then press E.

**Is BeyondCab copied from TM Real Walk?** No. Code, models, sounds and texts are its own – details below under "Developed independently – nothing copied".

**Does it work with TruckersMP?** No, BeyondCab is for single player only. You don't have to uninstall it, though: when BeyondCab finds the TruckersMP client in the game, it stays completely off and changes nothing. If the client only appears later, BeyondCab puts you back in the cab and switches itself off. A short notice says so, and there is a line in `beyondcab.log`. This can't be turned off. Whether TruckersMP allows other plugins is up to their rules.

**Does it work with ReShade, OptiScaler or NVIDIA Smooth Motion?** It should – BeyondCab hooks in behind them in Windows itself (see "Tested with" above). If the menu or papers look too bright or too dark with HDR, set HDR10 or scRGB under **Display › HDR**. If something goes wrong, send `beyondcab.log`: the lines starting with `Layer:` show which tools are loaded.

**Does it work alongside [CabPlay](https://github.com/Ku3rb1s/CabPlay)?** Yes, both plugins run together – CabPlay is by the same developer.

</details>

<details>
<summary><b>Uninstall</b></summary>

Windows Settings → **Apps** → BeyondCab → Uninstall, or run the setup again and choose **Remove**. The game must be closed. The plugin is removed from both games; if you like, settings and papers go to the recycle bin.

</details>

<details>
<summary><b>Developed independently – nothing copied</b></summary>

BeyondCab is a project of its own, not an offshoot or a copy of another plugin – including TM Real Walk. It contains **no code, no models, no sounds, no images and no texts** from TM Real Walk or any other walk plugin.

- **Code:** written from scratch, since 21 Oct 2026, more than 850 changes in its own source repository. Third-party code only from the open projects listed under "Licenses and thanks"
- **Models** (wheel chock, camping chair, flashlight, clipboard, fire extinguisher, first aid kit, work light, toolbox, spare fuel can, warning light, cone, warning triangle): generated by its own script. Vehicles such as the tow truck are models from your own game – none of them are shipped
- **Sounds:** Kenney (CC0) and Pixabay, every file with a documented source; plus sounds read directly from your game

Some things work similarly – that's down to the game: getting out, coupling, refuelling and paperwork simply follow similar steps in ETS2 and ATS. How BeyondCab does it is still entirely its own work. BeyondCab is free.

</details>

<details>
<summary><b>Licenses and thanks</b></summary>

- Parts for reading game memory come from the [ETS2LA game plugin](https://github.com/ETS2LA/plugin) (MIT)
- [Dear ImGui](https://github.com/ocornut/imgui) (MIT), [MinHook](https://github.com/TsudaKageyu/minhook) (BSD-2), SCS Telemetry SDK, NVIDIA PhysX 3.4 (headers, BSD-3)
- Reading the game archives follows the map parser of [truckermudgeon/maps](https://github.com/truckermudgeon/maps), CityHash by Google (MIT)
- Hazard labels: public domain drawings from [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Diagrams_of_ADR_markings)
- Sounds: [Kenney](https://kenney.nl) (CC0) and recordings from [Pixabay](https://pixabay.com) (Pixabay license, only redistributed together with the plugin)
- Built with [Claude Code](https://claude.com/claude-code) (Anthropic): Claude wrote the code, from ideas, requirements and in-game testing by Ku3rb1s

</details>

---

**Also by the same developer:** [CabPlay](https://github.com/Ku3rb1s/CabPlay) – CarPlay for your truck: navigation with lane guidance, Spotify, radio, your job and the dispatcher on the in-cab display. Also free.

<sub>Fan project, not affiliated with SCS Software. Trademarks belong to their owners. Formerly “ETS2 Walk”. All changes: [CHANGELOG](CHANGELOG.md)</sub>
