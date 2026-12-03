# MEGA EMPIRE TYCOON – 3D

Godot 4.3 (GDScript, GL Compatibility) business tycoon. Supermarket first, then more shops. Built to APK with GitHub Actions.

## Deploy (phone only)
1. GitHub repo: delete the old zip, upload the new zip.
2. `.github/workflows/build.yml` must be pasted into the repo manually (a zip upload does not install it).
3. Actions → Run workflow → when done, install the APK from Releases → `latest`.

## Version history
| Version | What changed |
|---|---|
| v4 | Back button no longer quits (pause menu / double-back on menu), bigger city, premium UI, lighting and heat fixes, camera fixes |
| v4b | Customers and staff hold items in their hand, staff naming (Employees → Name), real product photos on shelves |
| v6 | Tailor Shop (east plot) with services, fabric, machines, missions and sounds; Tailor menu button; build.yml permission fix |
| v7 | Fixed pale Michelle (stray texture import files removed), new apple picture without white box, customers hold products like a person (can/bottle upright, chips by the top, fruit in palm, hand basket for many items, paper bag after paying) |
| v8 | New character "Mia" (Mixamo, jeans + white tee) with her own Idle and Walk animations; 60MB FBX shrunk to 5MB GLB; tools/fbx2glb converter added |
| v9 | Playable character: WALK button + on-screen stick, third-person camera behind and above the player, walls/furniture block you; CHARACTER select screen (menu + pause menu) with Mia, Ely, Michelle, Ryan; new character Ely; all of them also appear as customers/staff |
| v10 | Middle of the shop is walkable (only shelves you own block the floor, for you and customers); every panel scrolls by dragging anywhere (no accidental button presses while scrolling); new main menu (big PLAY/CONTINUE + grid); characters curl their fingers when holding something |
| v11 | Auto-rotate (sensor landscape, works upside-down); 4-lane road (600 m) with exact tyre-on-road placement; 20 new models (cars, bus, trucks, fire engine, bikes, kart, hoverboard, cow, stork, clouds, chest, dumpster, big buildings); DRIVE any vehicle (speedometer, gas, brake, nitro, horn, chase camera, collisions); lake behind the shop with pier (swim); cows, storks, drifting clouds; sprint (RUN) button; new pro main menu; smart loading screen that preloads and warms up the world |
| v12 | Riders really sit (legs bent, hands on the bars) on bikes/motorbike/kart/cycle, stand on the hoverboard; two-layer engine sound (rpm) + support for real recordings; snakehead fish swimming in the lake; swim pose; JUMP button; shop glass doors open for you and your vehicle; bicycle / hoverboard / bikes / kart can ride inside the shop |
| v13 | 22 Mixamo animations retargeted to all 4 characters (run, jump, skateboard, seated, punch, shoved reaction, get-up, cow milking, chest opening, fishing cast...); real crawl-stroke swimming; hoverboard rider stands in skate stance; drivers sit with the seated animation; sit in ANY vehicle incl. traffic - GTA style carjack (stop a car, punch the driver out, he runs away, you drive off); vehicles collide and stop (no overlapping), traffic queues behind blocked cars; cars abandoned in the road vanish after ~14 s and return to their spot; slower, smoother handling (-34% speed, softer steering); driving controls in Settings: Joystick / < > arrow buttons / Gyro tilt (+ invert); new real engine sounds (car, bike, race) + engine start/stop clips; milk cows, open the pier chest, fish at the pier end |
| v14 | New models: Cyber GT (car), Hyper Sport (bike), Terminus Enforcer (police/boss bike), rowing boats at the pier (drive on the lake), Suzhou Garden Park landmark in the east. FIGHT button (punch/kick combo, key F), health bar, street thugs, WANTED stars + Enforcer police bikes that chase and bust you, crash damage + smoke + repair, Missions (delivery, time trial, boat tour, park errand) with timer and map marker, minimap, fishing at the pier end (catch fish for cash), Dealer/Garage (buy 15 vehicles, paint, repair; saved), rain weather + headlights, cows can be milked |
| v15 | Fixes: Suzhou Garden is now walkable (ramp gate on the west side, walk the plateau, ponds, paths); rowing-boat sound = water lapping + oar strokes (no engine); jump / fight / kick clips no longer sink the character into the ground; hoverboard kick-pushes only when starting from standstill, then stands planted; sport/enforcer bike tyres no longer wobble; UI and minimap refresh throttled, garden hidden when far, lighter rain = smoother frame rate |
| v16 | Fixes: NPC drivers sit inside cars (truck cab lowered); paint now works on every vehicle (bus, truck, boat...) with natural glossy car paint + 16 colours; Terminus Enforcer faces forward, handlebar reach shortened, front/rear wheels spin; hoverboard rider lowered so feet stand on the board (skate clip no longer drifts upward); swimming: wade slope, upright treading in water, JUMP in water = dive under / surface (blue underwater tint), body floats properly; rowing boat sits higher, bobs and the oars row; vehicle textures shrunk (VRAM -50 %) + shadow map 2048 to stop blank screen / lag |

## Everything in the game now (v16)

### Business
- Supermarket (shelves, checkout, warehouse, glass doors, staff, ratings, day/night, daily report, rent) and Tailor Shop (8 services, fabric, machines, missions)
- Staff: Cashier, Stock Manager, Cleaner, Security, Supervisor, Tailor; hire/train/fire/rename
- Customers shop, queue, pay, shoplift; hold items like a person (palm, basket, paper bag)
- Missions, upgrades, expansion plots, stats, auto save

### Player and characters
- Walk with stick, sprint (RUN), JUMP, third-person camera; characters Mia, Ely, Michelle, Ryan (select in menu)
- 22 Mixamo animations retargeted to all characters (run, jump, punch, kick, shoved, get-up, milk, open chest, fish, sit, skate...)
- Combat: FIGHT button (punch/kick combo), HP bar, street thugs, health, WASTED + respawn
- Wanted stars (0-4) and Terminus Enforcer police bikes that chase and bust you

### World
- 600 m 4-lane road with traffic (cars, buses, trucks), city blocks, big buildings, clouds, cows (milk them), storks
- Lake with pier, fish, reeds; chest at the pier; fishing at the pier end
- Suzhou Garden Park (east): walk up the ramp gate, explore ponds, paths and pavilions
- Weather: Clear / Rain / Auto, headlights in rain and at night
- Minimap, mission markers

### Vehicles (DRIVE any of them)
- Sedan, DeLorean GT, City Hatch, RX-7 Turbo, Endurance Racer, Cyber GT, Fire Engine, Cargo Truck, City Bus, Go-Kart, Mini Bike, Superbike, Hyper Sport bike, Terminus Enforcer, Bicycle, Hoverboard, Rowing Boat
- Riders sit/stand correctly (hands on bars, feet on hoverboard, seated in cars, rowing the boat)
- Controls: stick, < > arrows or Gyro; GAS, BRAKE, NITRO, HORN, GET OUT; speedometer
- GTA-style carjack on any car, including traffic; NPC drivers sit inside their cars
- Crash damage, smoke, repair; collisions between vehicles; real engine sounds, boat = water + oars
- Paint ANY vehicle (Dealer/Garage -> 16 natural colours, $150); buy 15 vehicles at the dealer (saved)
- Boat on the lake: oars row, boat bobs on the water

### Water
- Beach slope into the lake, upright treading when still, crawl stroke when moving, JUMP = dive under / surface (blue underwater tint)

### Missions (Missions button)
- Delivery, Time trial, Boat tour, Park errand - timer, map marker, cash rewards

### Performance
- 30 fps cap, throttled HUD/minimap, garden culled when far, rain 700 particles, shadow map 2048, textures shrunk (VRAM about -50 %)

## Features

### Supermarket
- 3D store with shelves, checkout lanes, warehouse, glass sliding door, city streets and traffic
- Customers: shopping lists, pick products, queue at checkout, pay, leave; shoplifting; litter
- Real product photos on shelves (milk, bread, apple, cola, chips, ...)
- Buy stock (Shop menu), stock shelves, set prices
- Day/night cycle, daily report, rent / maintenance / ads costs
- Ratings and reviews, customer satisfaction

### Staff
- Hire: Cashier, Stock Manager, Cleaner, Security Guard, Supervisor, Tailor
- Levels, daily salary, train and fire
- Rename any employee (Employees → Name); name shows above their head
- Customers hold items in their hand the way a person would: one product in the palm, a red hand basket for several, a paper bag after paying

### Tailor Shop (unlock: $3,000 total revenue + $8,000 cash)
- Full 3D shop: sewing stations, cutting table, fabric wall, counter, ready rack, sofa, mannequins, fitting room, awning and sign
- Customers order, wait on the sofa, collect and pay; patience and lost-customer rules
- 8 services: alteration, shirt, trouser, kurta set, school uniform, blazer/suit, embroidery, wedding outfit
- Fabric: cotton, wool, silk (buy in Tailor menu, capacity grows with shop level)
- Upgrades: sewing machines (up to 6), shop level (up to 5, unlocks services)
- A free Master Tailor on unlock; hire more in Employees
- 8 tailor missions
- Sounds: sewing machine loop, scissors, shop bell, cloth swish, ready ding

### Progress
- Missions with cash rewards, upgrades and expansion, stats
- Auto save and load

### Controls and camera
- One-finger pan with inertia, two-finger pinch zoom and rotate, tilt
- Camera presets: Overview, Checkout, Shelves, Warehouse, Tailor
- Speed x1/x2/x3, pause menu, settings

### v11 - Vehicles, road, lake
- **Rotation**: sensor landscape - flip the phone either way, even upside-down
- **Road**: 4 lanes, 600 m long, centre line + dashed lanes; vehicles are normalised so tyres sit exactly on the surface (`WM` in `world_models.gd`, `surface_y()` in the store)
- **Drive**: walk next to a vehicle, tap DRIVE. Left stick steers, GAS / BRAKE (hold, also reverses), NITRO (recharges), HORN, GET OUT. Speedometer in km/h. Vehicles: Sedan, DeLorean GT, City Hatch, RX-7 Turbo, Endurance Racer, Fire Engine, Cargo Truck, City Bus, Go-Kart, Mini Bike, Superbike, Bicycle, Hoverboard
- **Traffic**: cars, buses, trucks on 3 lanes; they stop for you and you collide with them
- **Lake** behind the shop: swim, ripples, pier (boat rental sign - boats come later), reeds, rocks
- **Wildlife**: grazing cows, storks circling the lake; drifting clouds; dumpsters and a chest as props; two landmark buildings
- **Sprint**: hold RUN above the joystick (faster, faster animation, forward lean)
- **Menu & loading**: cinematic menu over the live world; loading screen with progress that preloads models and warms up shaders

### v12 - Riding, water life, shop access
- **Sitting pose** (`sit_pose.gd`): legs, spine and arms bend to the seat; bikes lean forward, cycle pedal pose, kart straight arms, hoverboard stands
- **Engine sound**: low + high rev layers crossfade with speed, bikes are higher pitched. Put real recordings in `audio/` named `car_engine.(wav|ogg|mp3)`, `bike_engine.*`, `car_horn.*` and they replace the synthesized sounds automatically
- **Lake life**: snakehead fish (`fish.glb`) swim under the surface; characters swim face-down with ripples; JUMP button (hop, splash)
- **Mart**: the glass doors open when you or your vehicle come close; small vehicles (bicycle, hoverboard, minibike, motorcycle, kart) can ride in and out

### Performance
- 30 fps cap, quality levels, limited lights, light heating

### Audio
- Synthesized SFX, music and ambience (replace files in `audio/` with real recordings of the same name to upgrade)

## Planned
- Cafe, Mobile shop, Mechanic shop buildings
- Pedestrians, traffic signals, skid marks, staff delivery
- Daily rewards, achievements, prestige, offline earnings
- AdMob (rewarded, optional) after the core game is stable

## Known limits
- Characters are placeholder sample models (check their licences before a Play Store release)
- Sounds are synthesized, not real recordings
- Tailors stand while working (no sitting animation)

### v13 - Animations, carjack, controls
- Animation clips live in `assets/anims/*.res` (+ `_rig.tscn` reference skeleton) and are retargeted at runtime to every character (`PersonModels.play_clip(rig, "run")`).
- Keys: run, jog, jump, swim(Paddling), skate, sit_idle, sit_down, sit_pose, punch, fight, kick, groin, block, sword, sword_block, shoved, react, getup, open, milk, fish, lift.
- Carjack: walk next to any car (also moving traffic - it stops for you), press DRIVE; the driver is punched out and runs away.
- Settings -> Driving controls: Joystick, < > Arrows, Gyro tilt (flip direction if your phone steers backwards).
- Audio: `audio/car_engine.wav`, `bike_engine.wav`, `race_engine.wav`, `engine_start.wav`, `engine_end.wav` (from your engine-loop pack).

### v14 - Action layer
- `scripts/action.gd` (combat, wanted, cops, missions, fishing, dealer) + `scripts/action_hud.gd` (minimap, HP, stars, popups).
- Models: `cybercar.glb`, `hypercar.glb` (id `sportbike`), `boat.glb`, `enforcer.glb`, `garden.glb` (optimized from the original uploads with gltfpack).
- Settings: Weather (Clear / Rain / Auto) and driving controls.
- Not in this version yet: cafe / mobile shop / mechanic buildings, pedestrians & traffic lights, staff delivery.

### v15 - Fixes and smoothness
- Garden: ramp gate (west side), walkable plateau at 1.3 m, fenced elsewhere; vehicles stay out.
- Boat: oar + water-lapping loop instead of an engine.
- Clip retarget: hips height normalised when the clip uses different units (jump/kick sank the body).
- Hoverboard: push clip only below ~3 m/s, planted stance at speed.
- Performance: HUD text 8 Hz, minimap 14 Hz, vehicle search 8 Hz, garden culled beyond 135 m, rain 700 particles.

### v16 - Water, paint, bikes
- Water: beach slope, treading pose, dive with JUMP (20 s max), underwater tint.
- Paint: shader recolours body pixels only (tyres/glass/lights keep colour) for single-texture models; flat-colour models get glossy paint.
- Memory: hypercar/enforcer/bicycle/cybercar textures resized to 512/256; directional shadow 2048.
