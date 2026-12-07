---
tags: [project, throw-a-key, dev-log]
---
# Throw a Key - Dev Log

Back to [[Throw a Key - Design]]

## 2026-12-05
- Project started. Concept: throw a key down a road of zones to unlock a worker, who builds a business on your plot (with build and operating animations) and earns passive income.
- Decided: a separate game from Throw a Hat.
- Assumed (to confirm): a timing-meter throw and 25 launch zones.
- Vault notes used: Genre Playbook - Simulators, Teardown - Tap Simulator REBORN, Pacing Check EV Sim, Retention Phase 1, Project Lessons Index, Vanta Studio Methods.
- Update: at least 40 zones (user). The key lands somewhere on the line, each zone has its own worker rarity set, and you get one worker revealed by an intro animation.
- Confirmed: timing-meter throw (user).
- Art direction: workers are regular Roblox characters in custom clothing; businesses are the showpiece, very high quality, with AI customers shopping (user).

## 2026-12-05 (Stage 1)
- Connected Claude to Studio with the built-in Studio MCP (Assistant settings > MCP Servers > Claude Desktop quick connect, then a full app restart).
- Researched Throw Food For Animals for the zone structure: [[Teardown - Throw Food For Animals]].
- Built Config, Net, DataService, RemoteGuard and Main. Studio-tested, and the place was saved as version 5. Details: [[Throw a Key - Stage 1 Framework]].

## 2026-12-05 (Stage 2)
- Built the hub, lane, training, throw handler and client flight. User asked for **no signs**: removed the arches and signs and added themed scenery to all 40 zones (LaneDecorBuilder). Details and bug fixes: [[Throw a Key - Stage 2 Throw and Lane]].

## 2026-12-05 - Zone art upgrade
- Builder: quality tiers, landmarks, backdrop row, lane-edge lights, rail trim, particles. Golden Vault landmark. Per-zone lighting (ZoneLook + ZoneAtmosphere).
- User: primitives "not gonna cut it". Switched to AI-generated mesh kits per zone; zone 1 pilot built. See [[Throw a Key - Zone Art Pipeline]].

## 2026-12-05 - Concept check
- Zone art: switched to classic part-built procedural models (user rejected soft AI meshes). Zone 1 + 2 kits done (v18).
- Research: Throw a Key duplicates Throw Key for Cars. Paused art; shortlist Boomerang / Hat / Pinball. See [[Trend - Throw a ___ Games (Dec 2026)]].

## 2026-12-05 - Engine fixes (v20)
- Meter multipliers reconciled: PERFECT x1.25, GREAT x1.12, GOOD x1.0, WEAK x0.85 (design doc top + code penalty). Verified: Power 1500, Jade key, PERFECT = 7,485 studs, zone 32.
- Odds: `Config.RarityOdds` / `Config.RollRarity` / `Config.LandingLuck` - one table feeds the roll and every display (sums to 1, self-tested). Client: live best-odds line in the flight HUD, chance on the landing banner, ODDS panel (every zone x third, current key + `LuckBoost` attribute).
- Streaming: scenery moved from the Persistent zone models to `Workspace.LaneDecor.ZoneNN` folders (always-loaded parts 19,769 -> 201). Server `AddReplicationFocus` part runs 350 studs ahead of the key during flight + `RequestStreamAroundAsync` at the landing. Measured: zone 31 decor (567 parts) streamed in ~1,000 studs before the key arrived. LaneDecorBuilder now writes to LaneDecor.
- Flight cleanup: Died and CharacterRemoving both end the flight; connections disconnected on finish.
- All of this is shared engine code and carries to Throw a Boomerang / Throw a Hat unchanged (see [[Trend - Throw a ___ Games (Dec 2026)]]).
- Still open: multi-client test, real DataStore saves (Studio API access), `LatencyAllowance` in Config is unused by ThrowService.

## 2026-12-05 - Renamed to Throw a Sign + Stage 3 (v22)
- Picked **Throw a Sign** from the Sign / Hat / Card plans ([[Sign Hat Card game plans]]); name free on Roblox search today.
- Engine rebranded (Config.Signs, SignTier / OwnedSigns / Businesses in the save template, remotes renamed). No migration needed: no real saves exist yet.
- Built Stage 3: 260 zone-themed businesses, lot size from the depth third, roll on landing with the shared odds table, auto-place, Main Street with 8 plots, greybox buildings with rise animation, income tick, offline earnings, sign shop, street teleport, reveal card, BUSINESSES panel, other players' throws visible. Details: [[Throw a Sign - Stage 3 Businesses and Plot]].
- User to do: set Max Players to 8 in Game Settings (read-only from scripts); enable Studio API access and test saves.

## 2026-12-05 - Economy balanced + Buy Power (v24)
- Measured problem: Power came only from training (about 200 h to zone 12), and sign prices didn't match income at all.
- Added `ServerStorage.Tools.EconomySim`, a Monte Carlo of greedy players. It runs with `require(module:Clone())` so it never uses a stale cached require.
- Added a `Config.Economy` target curve: 3 min × 1.12^(z-1) per zone.
- PowerCost is now priced off measured crossing income, and `FitRates` iterated it to convergence. Result: every zone is within 8% of target (zone 12 at 64 min against 62; zone 40 at 1,945 against 2,052).
- Signs are re-priced from the same table and bought about 2 min after reaching their NeedZone.
- New `BuyPower` remote with +1/+10/MAX buttons. Playtested: prices are correct and cash never goes negative. Details are in [[Throw a Sign - Stage 3 Businesses and Plot]] under "Economy pacing".

## 2026-12-05 - Terraced lane test, zones 1-3 (v26)
- Built zones 1-3 in the terraced voxel style from the user's reference video, using the new `ServerStorage.Tools.TerraceLaneBuilder`.
- What's in them: stepped stud walls with drip caps, a checker floor by depth third, numbered gate boards, string lights, ledge props, and a landmark per zone.
- Old decor and the stray AI farm models are backed up in `ServerStorage.LaneDecorBackup`.
- Playtest: streaming OK, a throw landed in zone 2, no errors.
- Details: [[Throw a Sign - Map Reference (Terraced Voxel Lanes)]].

## 2026-12-05 - All 40 zones terraced + zone tracker + themed stores (v29)
- Built all 40 zones with `TerraceLaneBuilder.BuildAll()`:
  - colours come from the new `Shared.ZoneThemes`
  - props come from each zone's old kit
  - detail scales with zone length (about 35k streamed parts in total)
- No zone signs in the world (user's choice).
- New zone tracker at the top of the throw HUD: passed / current / next chips, then LANDED on landing.
- Street stores take their zone's colours: walls, striped awning, trim.
- Fixes:
  - rock props were sunk so they don't float on a corner
  - the 🪧 emoji doesn't render in Roblox, so it's now 📍
- Details: [[Throw a Sign - Map Reference (Terraced Voxel Lanes)]].

## 2026-12-05 - Art pass: landmarks, zone detail, flight tint
- New `ServerStorage.Tools.LandmarkKit`: 37 hand-built voxel hero landmarks (zones 4-40), Persistent streaming, hero rule enforced in code (other props capped at landmark ÷ 1.5).
- New `TerraceDetailBuilder` run on all 40 zones: themed clutter, wall details and an ambient particle box per zone (29k parts).
- A flight tint was added to ThrowClient, then removed: the existing `ZoneAtmosphere`/`ZoneLook` already does per-zone lighting, and the two fought over ClockTime.
- Studio AI model generation was tried and dropped (low quality; the ship failed moderation).
- Independent review: 6.7/10, with the floating-prop gate failing. Fixed: 219 props grounded, 21 overhangs pulled back, 4.3k textured parts set to Plastic, landmark sightlines cleared, landmark scale variants added, zone 40 treasury temple rebuilt. Saved v42; re-review pending.
- Details: [[Throw a Sign - Map Reference (Terraced Voxel Lanes)]].

## 2026-12-05 - Art review rounds 2-4 (v45-v51)
- **Round 2:** new PropKit (1,473 detailed props), SeamBuilder (zone seams), BackdropBuilder (ridge, hills, mid-ground) and a finish gate with its backdrop.
- **Round 4:** creatures (zone 20 dino, zone 34 dragon), every hero about 80+ studs tall, 352 duplicate props removed and 766 varied, 950 smooth balls replaced with voxel spheres, and props added to the zone 33 ledges.
- Scores went 6.7 → 7.5 → 7.1 → 7.1 / 9.6; the round 4 re-review is in the Map Reference.
- Playtest: no errors, 18-31k streamed decor parts on the client, 512 MB in Studio.
- Saved v51. Details: [[Throw a Sign - Map Reference (Terraced Voxel Lanes)]].

## 2026-12-06 - Worker outfits for all 400 workers (v73-v76)
- **How it works:** a kit of 256 job pieces modelled in Blender, in the style the user approved: 24 tops, 9 bottoms, 8 shoes, 30 overlays and back items, 45 hats, 8 hair, 10 face, and about 120 props.
  - `looks.py` gives every worker a look: shared base pieces per job type, then a unique hat, prop and colours per worker.
  - `validate()` checks every look: one top, one prop, no shared top + hat + prop within a zone.
  - Higher rarities get extra flair:
    - rarity 5 and up: a badge;
    - Divine and up: the badge glows;
    - Cosmic and up: a light sparkle (4 motes per second).
- **Pipeline:**
  - Blender (`Worker Outfits/kit_src`) exports `export/kit/kit_00-05.glb` and `kit.json`.
  - The GLBs are uploaded, then built into `ServerStorage.OutfitKit` (984 MeshParts with Attach / OffsetPos / Slot attributes).
  - `StoreKit.DressWorker` puts the outfit together on the worker at runtime.
  - Look data lives in `Server.WorkerLooks`.
- **Hard gate (skills/quality-score):** all 984 pieces pass A1-A18 (`KIT_GATE=full`). Failures went 636 → 59 → 31 → 0. Fixes:
  - pieces are welded per source shape, never across shapes;
  - solidified lofts drop their pole rings and get flat caps;
  - bell sleeves became closed volumes;
  - touching tiles, straps and pancakes got hairline gaps;
  - sharp cord bends were smoothed.
- **Review fixes** (first review scored 7.7):
  - 22 look changes so the big pieces differ within a zone (zones 12, 19, 21, 22, 23, 30, 34, 38, 40), and the armour isn't reused across zones.
  - Props are 1.6× larger around the hand grip, wings 1.5×.
  - Every worker without a back item gets a back emblem: a trim patch on a rim with a mini copy of their prop.
- **Bug fix (BusinessClient `rise`):** with StreamingEnabled, a new store could be parked at the world origin on the client, because the rise animation read its pivot before its parts arrived. It now waits for the part count to settle.
- Play-test: 6 workers dressed with no console errors, front and back checked. Saved v76 (not published).
- Asset ids: Worker Outfit Kit v2 00-05 = 118656642359638, 129395999795792, 132924250457213, 73306532726513, 129713222658079, 133645966556310.

## 2026-12-06 - Outfit review round 2 (v77-v78)
- Independent re-review: **9.0/10, PASS** (round 1 was 8.3). Hard gates pass (`GATE pieces 984 fail counts {}`).
- Fixes:
  - back emblem patch on workers with no back item (StoreKit `backEmblem`);
  - wings scaled ×1.85 and props ×1.6;
  - Dragon Smith beard re-modelled (asset 116215833651205);
  - 46 look edits in WorkerLooks;
  - BusinessClient `rise()` now waits for streamed parts to settle, so stores no longer start at the origin.
- v78: `p_smithhammer`'s floating ingot became a hot striking face seated on the hammer head. Done by resizing and re-offsetting the existing kit piece in Studio; the patch is in `export/kit/patch_hammer`.
- Optional polish the reviewer raised:
  - Zero-G Trainer (z23): needs a visor or harness;
  - Bat Keeper (z15): has the same lantern as Ghost Guide;
  - Tomb Guardian and Wrap Specialist (z30): read weakly;
  - Dragon Smith vs Blacksmith: too similar.

## 2026-12-06 - Throw, reveal and build cinematics (v79-v90)
Built from the user's plan doc ("Throw a Sign: Game Plan & Agent Prompts"), plus my "What this plan was missing" section.
- **New client modules (StarterPlayerScripts):**
  - **Cine:** the camera toolkit. One owner at a time, watchdog, exact restore, capped shake and FOV, a scaled clock, effects.
  - **Reveal:** worker reveal across all 13 tiers, then the trading card.
  - **Build:** stores are stashed on arrival and assembled by WATCH IT BUILD, or when the camera comes near.
- **ThrowClient:**
  - Charge wind-up: a ground gauge, the cock pose with the sign held in hand, an over-the-shoulder camera.
  - Whip release (PERFECT gets slow-mo and a gold stamp).
  - Chase camera; zone banners; the sign's HIRING line changes with the zone band.
  - Landing: hit-stop and a camera slam.
  - Then the reveal, then the choice between WATCH IT BUILD and THROW AGAIN.
  - Other players' reveal rigs rise up locally.
- **BusinessClient:** the old reveal card and rise are removed; new stores go through Build.track.
- **Server:**
  - BusinessService sends the claim at once.
  - The reveal rig and the light pillar (Legendary+) wait for the landing.
  - ThrowService sends LaneZ.
  - PlotService makes the plot PersistentPerPlayer.
- **Custom name reveal (user request):** the letter-fill typewriter (it mirrored the reference clip) is replaced by a "HELLO, I'M" employee name tag:
  - The tag slaps on blank, and the name is hand-written in PermanentMarker one letter at a time (MaxVisibleGraphemes, so the layout never jumps).
  - A marker underline finishes it.
  - At the hit the band floods with the rarity colour and a rubber stamp slams on.
- **Bugs found in play-test:**
  - Characters and worker rigs use AnimationConstraint joints. Poses are now written to Transform each PreSimulation; Motor6D still uses C0.
  - Camera.Focus was left on the player, so shots far down the lane rendered as empty haze. Cine now moves Focus with the shot.
  - The client now calls RequestStreamAroundAsync for the landing spot and the store.
  - Locking controls waited forever for a PlayerModule. It now falls back to sinking input through ContextActionService.
  - chargeBegin made a forward reference to currentKey.
  - The pillar flooded the owner's close-up, so it is hidden locally during their own reveal.
  - The Celestial+ orbit carried into the card shot; it now swings back to the front.
- **Studio-only QA hooks** (they do nothing outside Studio):
  - Player attribute `DevRevealChoice` = build / again / hold.
  - Player attribute `DevForceRarity` = 1-13 (visual QA of tiers; read only when RunService:IsStudio()).
- **Vault notes used:** Cameras and Cutscenes; Camera Shake and Camera FX; Escalation and Grandeur Without Clutter; VFX Design Playbook; Chase Cameras.
- **Still open:** see the to-do list in the next entry.

## 2026-12-06 - Rubric review and 3 fix rounds (v93-v97)
- **Scores** (median of 3 blind reviewers each round; the bar is 8.5):
  - Round 1: VFX 6.2, UI 5.0 (gate-capped), System 7.1.
  - Round 2: VFX 9.2, UI 5.0 (gate-capped), System 7.1.
  - Round 3: VFX 9.2, UI 5.0 (gate-capped; 8.3 uncapped), System 7.9.
- **Fixed after round 1:**
  - Safe-area CineUI ScreenGui.
  - Card, buttons and stamp laid out in pixels, with buttons at least 45 px.
  - Staggered hit layers and a lighter shatter.
  - Eased particle curves.
  - xpcall on the reveal and pcall on the build.
  - Gamepad R2 throw and E/R card keys.
  - Controls locked during cutscenes.
- **Fixed after round 2:**
  - HUD scales on portrait phones.
  - Rarity pips on the card.
  - Death mid-charge handled.
  - OtherThrow validation.
  - Late rigs pivoted.
  - Exact CoreGui restore.
  - Lightning part pool.
  - Low quality on Automatic + touch.
- **Fixed after round 3:**
  - Stats panel and BusinessHUD hidden while throwing.
  - Banner moved under the tracker.
  - Toasts wrap, scale and queue during cutscenes.
  - Per-charge random meter phase from the server (attribute `MeterPhase`), plus a 15-PERFECT streak flag (`PerfectStreakFlag`).
  - Hires never lost (toast on abort or late claim).
  - Watchdog pauses while the window is unfocused.
  - Card re-laid out on rotate.
- **Not yet re-scored:** the round-3 fixes. The final 3-reviewer run failed to start.

## 2026-12-06 - Final scoring and post-review fixes (v97-v99)
- **Final 3-reviewer medians on v97:**
  - VFX 8.8: **passes**.
  - UI 5.0: capped by the no-overlap gate (9.2 uncapped).
  - System 7.9.
  - Logged in `.lihfolk/ledger.jsonl`.
- **Fixed afterwards in v99 (not scored, outside the 3 rounds):**
  - SKIP hides when GRAND OPENING! stamps (they overlapped on phones).
  - Toasts wait while the flight tracker is up (`toastHold`), then flush in `endThrow`.
  - The luck panel waits 0.6 s after PERFECT/GREAT so the stamp has the top of the screen.
  - `StarterGui.ScreenOrientation = LandscapeSensor` (the portrait THROW button sat under BizButton).
  - A refused ThrowStart cancels the charge after `max(0.6, ping*2+0.5)` s with no phase. It toasts only if the server didn't already.
  - Reveal skip silences the wind rumble, sets the leak light back to 2 and stops the shake.
  - Reveal cleanup puts our own rig back at `StandCF`.
  - A late ThrowResult during a new charge ends that charge cleanly.
- **Verified in play:**
  - Mid-flight toast held until the HUD returned.
  - A refused start cancelled in 0.6 s.
  - Build SKIP hid after about 3.1 s.
  - No console errors.
- **Still open from the review:**
  - ~~ThrowClient is a 1273-line monolith (S4)~~: split in v102, see below.
  - Washed-out god rays (X3).
  - Placeholder SFX.
  - Secret card's dark band.
  - 12 px card text on phones.
  - MeterPhase readable by other clients.
  - Streak flag only warns.

## 2026-12-06 - ThrowClient split (v102)
- ThrowClient (LocalScript) went from 1304 to 296 lines. It keeps only input, the charge state, claims and the result hand-off.
- New ModuleScripts in StarterPlayerScripts:
  - **ThrowKit:** make, corner, stroke, fmt, hex, inkFor, gradeAt, gradeColors, currentKey, hiredText.
  - **ThrowUI:** stats, toasts (`holdToasts`, `lastToastAt`), meter and THROW button, zone tracker, flight panel, banner, fit, `setThrowHud`.
  - **OddsPanel:** button and table, `Odds.bestText`. Named `OddsButton`, `OddsPanel`, `Prev`, `Next` and `Close`.
  - **SignModel:** `build`, `setHiring`, `rotation`, STUCK_Y, STUCK_LEAN.
  - **ThrowPoses:** cock and whip, each reusing one table (no per-frame table allocation).
  - **ChargeFX:** `begin`, `tick(el, p)`, `finish(thrown)`.
  - **ThrowFlight:** `run(result, char, root, held, st, claims)`.
  - **OtherThrows:** `start()`, for other players' signs and rig rise.
- Small fixes along the way:
  - The odds panel buttons are now 44 px, and the panel scales to fit short screens.
  - Flight odds are compared as numbers instead of building a string every frame.
  - The ground arc only rewrites segments when the needle's segment changes.
  - The banner hide is serial-guarded.
  - Magic numbers became named constants.
- **Verified in play:**
  - Throw, flight, reveal and build, with the HUD restored afterwards.
  - Skipped reveal.
  - Odds open, next, prev and close.
  - Another player's sign arc and stick.
  - A late RevealRigs folder plus a rig rise.
  - Refused start.
  - No console errors.

## To-do (as of 2026-12-06)
1. ~~Final 3-reviewer score of v97~~ (done, see above).
2. **Worker reveal: make it vastly better.** A full rethink, not polish: stronger build-up, a bigger payoff per tier, more personality per worker.
3. **Store build: make it vastly better.** Same ambition as the reveal.
4. **400 fully custom businesses, one per worker, no duplicates.** Each store designed to suit its worker (building, sign, props, interior), not shared or recoloured kits.
5. **Cooler throw animation:** wind-up, release and follow-through.
6. Older items:
   - Mobile touch-thumbstick lock fallback.
   - Real SFX ids (never invented).
   - 7 job-category entry styles.
   - Friends as customers.
   - Placement from inventory.
   - Robux store.
