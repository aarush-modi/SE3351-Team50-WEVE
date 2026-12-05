# WEVE: Western Engineering Virtual Explorer (Luanti prototype)

SE 3351 Group Project, Team 50. A block-based digital twin of three Western Engineering buildings: the Thompson Engineering Building (TEB), the Spencer Engineering Building (SEB) and the Amit Chakma Engineering Building (ACEB). 1 block = 1 metre.

## What is in this package

| Folder           | Contents                                                                        |
| ---------------- | ------------------------------------------------------------------------------- |
| `weve/`          | The Luanti game. Copy this folder into Luanti's `games` folder.                 |
| `companion/`     | Accessible text version of the tour (`index.html`). Open it in any web browser. |
| `tools/`         | Scripts that regenerate textures, photo placeholders and the companion page.    |
| `STAFF_GUIDE.md` | How a non-developer updates text, links and photos.                             |

Companion page (text tour): https://aarush-modi.github.io/SE3351-Team50-WEVE/companion/

## Join the team server

The team's WEVE server is hosted on a team member's laptop, so it is only reachable while that laptop is on. If you cannot connect, use the companion page above or ask the team.

1. Install Luanti (free) from https://www.luanti.org/downloads/ and start it. You do not need to copy the `weve` folder; the server sends everything.
2. Open the **Join Game** tab.
3. Ask the team on Discord for the server address (it is shared privately, not posted here). Enter that address and the port `30000`.
4. Type any name and leave the password empty.
5. Click **Login** (or **Connect**). If Luanti asks you to confirm a new account, leave the password empty and click **Register and Join**.
6. You start on the hub plaza between the buildings. See **How to explore** below.

Visitors cannot fly, dig or build. WEVE does not record names or IP addresses, and the server is set to keep them out of its log (NFR-04).

## Run it (about 5 minutes)

1. Install Luanti (free) from https://www.luanti.org/downloads/. Tested with the Minetest 5.6.1 engine, the release before the rename to Luanti; any Luanti 5.x release should work.
2. Start Luanti, open **About**, click **Open User Data Directory**, then open the `games` folder inside it. Copy the whole `weve` folder there.
3. Restart Luanti. In **Start Game**, click **weve** in the row of games along the bottom of the window (it shows as the text "weve", not an icon), click **New**, name the world `WEVE` and click **Create**. The only map generator offered is `singlenode`, which is correct.
4. Select the world and press **Play Game**. On the first start the campus takes 2 to 5 seconds to generate.

No other games or mods are needed. No account is needed to explore.

### Let others visit (remote access, NFR-01)

The team server above runs on a team laptop. To host your own copy, there are two ways:

1. **From a team laptop (free, good for the demo).** In Luanti, open **Start Game**, select the WEVE world, tick **Host Server**, enter a name and password for yourself, and press **Host Game**. Keep the laptop awake. Others on the same network open **Join Game** and enter the laptop's IP address (on Windows, `ipconfig`; on macOS, System Settings > Network) and port `30000`. Campus Wi-Fi may block connections between devices; a phone hotspot works for a demo. To reach it from home, the laptop's router must forward UDP port 30000.
2. **On a small cloud machine (always on, about CAD 5-10 a month).** Install the Luanti server (`sudo apt install minetest-server` on Ubuntu), copy the `weve` folder to `~/.minetest/games/`, open UDP port 30000 in the firewall, and run `minetestserver --gameid weve --worldname WEVE --port 30000`. Visitors join with the machine's public address.

Visitors get only the `interact` and `shout` privileges, so they cannot fly, pass through walls, dig or build. Give team members the editing privilege with `/grant <name> weve_builder` (plus `fly` and `noclip` if they need them); the host has every privilege automatically.

**Privacy of the server log (NFR-04, D-21).** WEVE's own analytics never record names or IP addresses, but Luanti's server log (`debug.txt` in the Luanti user folder) records each player's name and IP address when they join. Before a session with visitors, add the line `debug_log_level = warning` to the host's `minetest.conf`, which stops join messages from being written to the log. After a demo, delete `debug.txt`. Never commit or share it.

## How to explore

- Move with W A S D, look with the mouse, jump with Space.
- **Info points** are purple pedestals with a glowing purple "i" above them. Right-click one to open its panel with text, a photo and program links.
- **Controls card:** first-time visitors see a card listing the controls. Press T, type `/weve_help` and press Enter to see it again. Known issue: on some Mac screens the card's text is cut off at the edge (WEVE-77).
- **Choose a building:** right-click a purple pad on the hub plaza, or type `/building teb`, `/building seb` or `/building aceb`. `/building hub` returns to the start.
- **Quick travel and guided tour:** left-click while holding the guide item (the only item in your hotbar), or type `/go`. The tour (`/tour`) visits all 10 info points in order with a **Next stop** button.
- The bottom of the screen, just above the hotbar, always shows where you are, for example `TEB - Ground floor - Main lobby`.
- In ACEB you can walk up the glass stairs: ST.B from the south entrance to floor 2, the floor 2 corridor to the north atrium, the U-shaped stair ST.E to floor 3 and ST.F to the floor 4 landing.

## Scope implemented

| Building                | Included                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TEB                     | Pale limestone exterior with a glass entrance section, canopy and sign; main lobby; ground-floor main corridor; showcase room: ECE undergraduate teaching lab, seen from the doorway; 3 info points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| SEB                     | Sandstone Gothic Collegiate exterior with crenellated parapets and the tower over room 1076; entrance EX.7 from the SEB courtyard; entrance hall; main corridor TA.101; Dean's office door (closed, room still to confirm); showcase room: tiered lecture hall 1200 in the lecture-hall extension; 3 info points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ACEB                    | Curtain-wall exterior with floors 3 and 4 cantilevered over the south end; south entrance EX.23 with a glass vestibule, opening into a double-height space with the open glass stair ST.B up to floor 2 (about 15 m, or 4 seconds' walk, from the doors); floor 2 corridor TA.241 to the north atrium; north atrium hall TA.144 running the full width of the building, with doors to the courtyard (EX.18) and to Western Road (EX.24); U-shaped glass stair ST.E over the atrium to floor 3; ST.F beside it to floor 4, whose north wall lines up with ST.F so floor 4 never covers the atrium; skylight roof; Engineering Galleries along corridor TA.141 with display cases; showcase room: prototyping space in room 1440 (about 250 m2, the 2,500 sq ft space; room still to confirm); solar roof, rainwater cistern and EV chargers; 3 info points |
| Hub                     | Spawn plaza in the courtyard between ACEB and TEB, three building pads, welcome info point                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| All connected buildings | Exterior of every level from the plans (SEB complex, CMLP, ACEB, the bridge to TEB), including roofs, the SEB tower and the courtyards. Inside, only the approved areas above are open; everything else is closed behind walls and grey doors (FR-02, Doc 6)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

### Where the layout comes from

The SEB complex, the Claudette MacKay-Lassonde Pavilion (CMLP) and ACEB follow the Western Facilities Management floor plans SEB-01 to SEB-05 (2024), drawn at 1/16" = 1'-0". **The plans are available only to Western students and staff (Western login required) and are not included in this package or repository.** The team keeps them, and the scripts that traced them, privately (risk R-17).

- Plan Level 02 (rooms 1xxx) is the floor you walk in on, so it is the ground floor in the game. Levels 03 to 05 are floors 2 to 4. Level 01 is a lower level and is not modelled.
- `weve/mods/weve/site_data.lua` holds **outlines only**: for each level, which 1 m cells are outside, inside the building, or exterior wall. The game builds the facade, floors and roof of every level from it. Interior rooms, walls, exits, stairs and the basement were removed before release.
- **Interiors follow the Task 1 scope.** The plan commits to each building's exterior, its main ground-floor entrance area and one showcase room (Section 4), with approved interiors within 1 m (NFR-09). Other rooms, upper floors, the basement and the Pavilion are excluded (Doc 6). Those parts are closed: solid behind the walls, with grey doors where rooms open off the tour corridors (FR-02).
- **The approved spaces are built by hand** in `build.lua`, with room numbers in the comments: the ACEB south entrance, ST.B, the Engineering Galleries, prototyping space 1440, the north atrium and its stairs; the SEB entrance EX.7, TA.104, TA.103, main corridor TA.101, the TA.121 lobby and lecture hall 1200.
- **TEB** is not in the plan set. Only its north end and the bridge (corridor TA.235 on Level 03) are drawn, which fixes TEB's position. Its outside was measured on site in Sprint 3 (WEVE-67): 96.9 x 22.6 m, with the main entrance on the east facade, 43.7 m from the north end. The model is 97 x 23 m with the entrance there. The lobby was measured on site at 15 x 7 m, the same as the model.

| Building                                      | Footprint (from the plans)    | Storeys               |
| --------------------------------------------- | ----------------------------- | --------------------- |
| ACEB                                          | 89 x 27 m                     | 4 (3 over the atrium) |
| SEB, 1959 block on Western Road               | 18 x 44 m                     | 3                     |
| SEB lecture-hall extension (1200, 2200, 2202) | 24 x 35 m                     | 2                     |
| SEB tower over room 1076                      | 9 x 10 m                      | about 6 (roof plan)   |
| CMLP                                          | 31 x 39 m                     | 3                     |
| TEB                                           | 23 x 97 m (measured, WEVE-67) | 4                     |

## Edit the campus by hand

**In the game (no code).** Type `/weve_builder` to get the builder wand. You need the `weve_builder` privilege; single-player has it.

- Left-click removes the block you point at, and right-click places the selected block.
- Sneak + left-click copies the block you point at, and right-clicking the air opens the block palette.
- `/weve_undo` undoes your last change.
- Press K to fly and H to pass through walls (needs `fly` and `noclip`).

Every edit is saved in the world folder (`weve_edits.json`) and re-applied after each `/weve_rebuild`. To share your edits with the team, type `/weve_edits_export` and copy the file it writes to `weve/mods/weve/edits/weve_edits.json`. Everyone who installs that version then gets the same fixes.

**In the files.** Building positions and sizes are in `weve/mods/weve/build.lua`: the `BUILDINGS` table, `AC` for ACEB and `build_seb` for SEB. Each room is one line, such as `room(x0, x1, z0, z1, floor)` in world metres. Press F5 in the game to read coordinates. Edit, save, then type `/weve_rebuild`. The outlines come from `tools/levels.py`, and the steps are at the top of each script.

## Commands

| Command                                                                             | Who                       | What                                                               |
| ----------------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------ |
| `/go`, `/tour`, `/building <teb, seb, aceb or hub>`, `/weve_help`                   | Everyone                  | Navigation and help                                                |
| `/weve_stats`                                                                       | Operators                 | Anonymous usage counts from the analytics log                      |
| `/weve_reload`                                                                      | Operators                 | Reload `weve_content.json` without a restart                       |
| `/weve_rebuild`                                                                     | Operators                 | Regenerate the campus from the layout code (manual edits are kept) |
| `/weve_builder`, `/weve_palette`, `/weve_undo`, `/weve_edits`, `/weve_edits_export` | Builders (`weve_builder`) | Edit blocks in the game and share the edits                        |

## Analytics and privacy (BR-14, NFR-04)

Events are appended to `weve_analytics.csv` in the world folder: UTC time, a random session token, the event (`session_start`, `building_enter`, `building_select`, `poi_open`, `quick_travel`, `tour_start`, `tour_complete`, `restricted_door`, `session_end`) and its target. Player names and IP addresses are never written, and the token is discarded at logout.

## Version control note (risk R-12)

Never commit the world folder (`map.sqlite`): it is binary and cannot be merged. Everything that defines the campus is code (`build.lua`) and content (`weve_content.json`), so the world can always be regenerated.

## AI use disclosure

The first version of the game code, textures, photo placeholders, info-point text and this README was generated with an AI assistant on Nov 6, 2026, at Team 50's request, from the team's Task 1 plan. Later changes in Sprints 1 to 3 were AI-assisted. Every change went through a pull request (PRs #1 to #11), and all but one (#2) were approved by another team member before merging. The release was tested by the team against the Task 2 test cases (TC-01 to TC-18), three peer reviews and five user tests with people outside the team. Info-point text and photos were checked by the team, and photos passed a two-person privacy review.
