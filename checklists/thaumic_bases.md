# QA: Thaumic Bases

Chapter id `thaumic_bases`, 13 checks. In game this is the FTB Quests chapter **QA: Thaumic Bases**; each check there has a green "Set up this check" line that builds its test site.

## 1. The Thaumic Bases tab and the tobacco crop

Check id: `thaumic_bases.tobacco_crop`

**Steps**

1. Read its research entry ("Magical Tobacco") and its recipe pages: judge clarity, typos, and whether it explains the feature.
2. Open the Thaumic Bases tab and look over the tobacco cluster: the root entry and the nine entries around it.
3. Next: You stand before a patch of farmland. Plant tobacco seeds, bonemeal a few to the last stage, leave others to grow, and break crops young and grown.
4. Look at the eight growth stages as they come.

**Expect**

- [ ] The tab has the original's icon and a tiled background (scaled up from 512 to 1024 pixels: judge whether it looks soft).
- [ ] The root entry hangs on Basic Alchemy; the flavour and silverwood pipe entries are hidden until the root is done.
- [ ] Seeds plant only on farmland. Each stage looks like a growing leafy plant; the last is the full tobacco plant.
- [ ] A grown crop drops tobacco leaves and seeds; a young one drops one seed. Growth feels a little faster than wheat.

<sub>Already covered by automated pack tests: `bases_research`, `bases_crop_grows`, `bases_crop_drops`, `bases_recipes_gated`</sub>

## 2. Pestle and Mortar, tobacco pile and flavours

Check id: `thaumic_bases.mortar_and_pile`

**Steps**

1. Read the research entries of the eight flavours and their recipe pages: judge clarity, typos, and whether each explains its effect.
2. Next: At an arcane workbench with a charged wand, grind tobacco leaves into a Tobacco Pile with the mortar several times, then make one Relaxing and one Saturating pile.
3. Make one of each crucible flavour (Angry, Miner's, Wisdom, Tainted) and the two infusion flavours (Eldritch, Wispy) as their pages show.
4. Look at the nine powder icons side by side.

**Expect**

- [ ] The mortar stays in the grid after each grind and wears down (256 uses), then breaks.
- [ ] Every recipe works as its page shows; each flavour has its own icon from the original.
- [ ] The Eldritch and Tainted entries cost warp to research; Eldritch Tobacco carries warp of its own (tooltip).

<sub>Already covered by automated pack tests: `bases_mortar_remainder`, `bases_recipes_gated`, `bases_infusions`, `bases_item_warp`</sub>

## 3. Smoking the Greatwood Pipe

Check id: `thaumic_bases.greatwood_pipe`

**Steps**

1. Read its research entry ("Magical Tobacco", the pipe recipe page): judge whether it explains which tobacco the pipe uses.
2. Hold right-click with the pipe until the draw ends (about three seconds). Watch it in first person and in third person (F5).
3. Smoke each flavour once: move the one you want into the earliest inventory slot first, since the pipe takes the first tobacco it finds.
4. Try the pipe with no tobacco in the inventory, and once drop the tobacco while drawing.
5. If a second player is on, have them watch you smoke.

**Expect**

- [ ] The pipe is drawn like a bow; grey smoke puffs from your mouth in the second half of the draw and a cloud at the end; one tobacco is used.
- [ ] Angry: Strength II, Miner's: Haste II (both about 6.5 minutes, swirls shown). Saturating fills hunger, sometimes Hunger. Wisdom: research-point popups, a vitium pick adds temporary warp.
- [ ] Pile and Relaxing sometimes take away temporary warp; Tainted adds warp; Eldritch gives Death Gaze and warp; Wispy lets out an angry wisp.
- [ ] With no tobacco the pipe does not start; dropping the tobacco mid-draw does nothing and no crash.
- [ ] The other player sees your smoke.
- [ ] Judge this call: in first person the smoke puffs appear just in front of your eyes and can briefly fill the view (the original spawns them at the same spot).

<sub>Already covered by automated pack tests: `bases_pipe_use`, `bases_pipe_finish`, `bases_pipe_finish_without_tobacco`, `bases_flavour_pile`, `bases_flavour_fighting`, `bases_flavour_mining`, `bases_flavour_hunger`, `bases_flavour_knowledge`, `bases_flavour_sanity`, `bases_flavour_tainted`, `bases_flavour_eldritch`, `bases_flavour_wispy`</sub>

## 4. The Silverwood Pipe

Check id: `thaumic_bases.silverwood_pipe`

**Steps**

1. Read its research entry ("Purified smoke") and its infusion page: judge clarity and typos.
2. Smoke the Angry, Miner's, Wisdom, Eldritch and Wispy flavours with the silverwood pipe.
3. Last, smoke the Tainted tobacco with it (you have a spare pipe).

**Expect**

- [ ] The puffs are white bursts, not grey smoke.
- [ ] Sometimes Resistance with Angry and Night Vision with Miner's; Wisdom gives twice the points and no warp; Eldritch gives no warp; the wisp is never a taint wisp.
- [ ] Tainted tobacco breaks the pipe in your hand, with the item-break sound, and nothing else happens.

<sub>Already covered by automated pack tests: `bases_infusions`, `bases_flavour_tainted`, `bases_flavour_knowledge`</sub>

## 5. Casting bracelets

Check id: `thaumic_bases.casting_bracelets`

**Steps**

1. Read the thirteen bracelet entries in the Thaumic Bases tab (the first is "Thaumic Bracelets"): judge clarity and typos.
2. Wear one bracelet in the Curios bracelet slot, hold a focus and use the change-focus key (F) with no wand in hand to open the radial; pick the focus.
3. Cast with V (tap an instant spell, hold a channelled or charged one). Then hold the bracelet in your hand and right-click.
4. Look at your wrist in first and third person, before and while you cast.

**Expect**

- [ ] A cast costs two thirds of what a wand with the same parts would, and its cooldown is half as long; held in the hand it is a wand.
- [ ] The band shows on the wrist (the material of the kind, rims in the cap metal, a gem in the focus colour); the casting arm rises while you cast.
- [ ] The HUD shows the socketed focus beside the hotbar, darkening with the cooldown, and a thin bar per primal.

<sub>Already covered by automated pack tests: `bases_bracelet_parts`, `bases_bracelet_casting`, `bases_bracelet_stance_gate`, `bases_bracelet_channel_ended`, `bases_bracelet_recipes`, `bases_bracelet_research`, `bases_bracelet_tags`</sub>

## 6. Self-recharging bracelets

Check id: `thaumic_bases.elemental_bracelets`

**Steps**

1. Wear a drained blaze or obsidian bracelet in the Curios bracelet slot and wait; watch its vis in the HUD or its tooltip.
2. Wear the void and then the primal bracelet drained and wait the same way.

**Expect**

- [ ] The blaze bracelet gains ignis (the obsidian one terra), one vis every three seconds, up to a tenth of its capacity.
- [ ] The void and primal bracelets restore all primals, one depleted primal at a time, up to a tenth of capacity.

<sub>Already covered by automated pack tests: `bases_bracelet_recharge`</sub>

## 7. Thauminite: the metal, tools and armour

Check id: `thaumic_bases.thauminite`

**Steps**

1. Read the "Thauminite" entry in the Thaumic Bases tab and its recipe pages: judge clarity and typos.
2. Make thauminite nuggets in the crucible from a thaumium ingot; turn nuggets into an ingot, ingots into a block and back.
3. At the arcane workbench make the six tools and the four armour pieces.
4. Wear the full set and open an arcane workbench recipe; mine obsidian with the pickaxe, shear wool, fight a mob with the sword.

**Expect**

- [ ] One thaumium ingot gives 8 nuggets (less than 9: the page calls the step lossy).
- [ ] The tools and armour look blue-violet like the original; armour shows on the body front and back.
- [ ] The pickaxe mines obsidian (diamond tier); tools last longer than thaumium ones.
- [ ] The full set gives 11% vis discount (helmet 5, chest 2, legs 3, boots 1), shown in the workbench's vis cost.

<sub>Already covered by automated pack tests: `bases_thauminite_tier`, `bases_thauminite_armour`, `bases_thauminite_vis_discount`, `bases_thauminite_recipes`, `bases_thauminite_research`, `bases_thauminite_tags`</sub>

## 8. Thauminite wand caps and the thaumium bracelet

Check id: `thaumic_bases.thauminite_cap`

**Steps**

1. Read the "Thauminite Wand Caps" entry: judge clarity and typos.
2. Make two thauminite caps at the arcane workbench (no infusion step), then a greatwood wand with them and one with thaumium caps.
3. Compare the two wands' vis costs on the same recipe or spell.
4. Make the thaumium bracelet (it takes thauminite caps), wear it and cast with V.

**Expect**

- [ ] The cap is usable straight from the workbench; the wand's name says "Thauminite Bossed" and its caps look blue-violet.
- [ ] Thauminite caps cost 85% vis, between thaumium (90%) and void (80%).
- [ ] The thaumium bracelet casts at two thirds of a thauminite-capped wand's cost.

<sub>Already covered by automated pack tests: `bases_thauminite_cap`, `bases_bracelet_parts`, `bases_bracelet_recipes`</sub>

## 9. Thauminite Compass

Check id: `thaumic_bases.thauminite_compass`

**Steps**

1. Read the "Thauminite Compass" entry and its infusion recipe (on a lodestone): judge clarity and typos.
2. Hold the compass in the main hand and turn around; walk toward one spawner, then the other.
3. Hold it in the off hand, then put it away.

**Expect**

- [ ] While held in the main hand a short red beam in front of your face leans toward the nearest spawner (mob or trial spawner).
- [ ] The beam switches to the other spawner when it becomes the nearer one; no beam in the off hand or when put away.
- [ ] The compass shows as a 3D ring in the hand, on the ground and in the inventory.

<sub>Already covered by automated pack tests: `bases_compass_finder`, `bases_thauminite_recipes`, `bases_thauminite_research`</sub>

## 10. Brass Bracelet

Check id: `thaumic_bases.brass_bracelet`

**Steps**

1. Read the "Brass Bracelet" entry and its two recipes (the brass cap from Create brass, the bracelet): judge clarity and typos.
2. Empty the bracelet by casting, then wear it (ring slot) and stand still for a minute; then hold it in the hand instead.
3. Put a brass cap on a wand at the arcane workbench and cast with it.

**Expect**

- [ ] The bracelet holds 18 of each primal and slowly refills from the aura (about 1 vis every second, its lowest primal first) when worn or held; it stops when full.
- [ ] The bracelet's band and rim look like Create brass, worn and in the hand.
- [ ] A wand with brass caps casts a little cheaper than gold (0.95).

<sub>Already covered by automated pack tests: `bases_brass_kind`, `bases_brass_aura_draw`, `bases_b4_recipes`, `bases_b4_research`</sub>

## 11. Crystal Clusters

Check id: `thaumic_bases.crystal_clusters`

**Steps**

1. Read the "Crystal Clusters" entry and its recipes: judge clarity and typos.
2. Look at the eight clusters in the inventory.
3. With the aura shown (goggles or a thaumometer), right-click a fire cluster, a mixed one and a tainted one.

**Expect**

- [ ] Each cluster is tinted its primal's colour; the mixed one fades through the six primals and vitium about once a second.
- [ ] Right-click breaks one with a glass sound and raises the chunk's vis (8 for a primal, 12 for mixed).
- [ ] The tainted one adds a random amount of vis and some flux.

<sub>Already covered by automated pack tests: `bases_clusters`, `bases_b4_recipes`, `bases_b4_research`</sub>

## 12. Magical Ukulele

Check id: `thaumic_bases.magical_ukulele`

**Steps**

1. Read the ten ukulele entries and their infusion recipes: judge clarity, typos and the substituted ingredients.
2. Hold right-click with each ukulele in turn (the look is checked in "Playing the ukulele"): plain, knowledge, calming, electric (look at the zombie), resistance (take a hit), bard's, demonic (look at the zombie), fairytale (next to planted seeds), comfortable (near the cows).
3. Empty one and recharge it on the recharge pedestal; carry one in the hotbar and watch the charge.

**Expect**

- [ ] Each ukulele plays its own tune while held, with notes floating up; the music stops soon after you let go.
- [ ] Knowledge drops XP orbs; calming gives Warp Ward; electric zaps the looked-at mob with arcs; resistance keeps your health from falling; bard's gives six buffs; demonic turns the mob on another; fairytale grows crops; comfortable makes the cows fall in love.
- [ ] Each effect uses vis (tooltip shows the pool and cost); with no vis only the music plays. The ukulele refills at the pedestal and from the aura in the hotbar.

<sub>Already covered by automated pack tests: `bases_ukulele_items`, `bases_ukulele_knowledge`, `bases_ukulele_calming`, `bases_ukulele_electric`, `bases_ukulele_resistance`, `bases_ukulele_buffing`, `bases_ukulele_confusion`, `bases_ukulele_growth`, `bases_ukulele_love`, `bases_ukulele_recharge`, `bases_b4_recipes`, `bases_b4_research`</sub>

## 13. Playing the ukulele

Check id: `thaumic_bases.ukulele_playing`

**Steps**

1. In first person, hold the ukulele without playing, then hold right-click to play for a while; switch hotbar slots and back.
2. Press F5 and play again in third person, front and back; have a second player watch you play if you can (LAN).
3. Look at the note particles while playing, in both views.

**Expect**

- [ ] First person: you look down at the top rim. The base sits in the crook of your right arm, the left arm is extended and its hand stays on the fretboard (never the headstock). The strumming hand moves across the strings in time with the music.
- [ ] No hand dip or re-equip bob while playing.
- [ ] Third person: the ukulele is held across the chest with a strumming arm; another player sees the same pose.
- [ ] Notes come out one per beat, spaced and drifting, and don't fill the view. Judge the feel and the motion.

<sub>Already covered by automated pack tests: `bases_ukulele_items`</sub>

---
Report each check with the [QA report form](../../../issues/new?template=qa-report.yml) (chapter `thaumic_bases`).
