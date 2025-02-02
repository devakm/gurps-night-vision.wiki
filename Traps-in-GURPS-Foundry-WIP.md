This is unrelated to Night Vision. Organizing thoughts on how to handle traps.

Monk's Active Tile Triggers (MATT) makes it possible to handle many traps in Foundry, but the strategy for doing this in GURPS using GGA is sketchy. The typical approach examples given for MATT use an invisible tile "trigger zone" to automatically activate a trap tile and associated animation.

This simple approach works of course, but is less than ideal for GURPS since it bypasses any normal perception checks and evasion. Ideally, you want to give the hapless adventurer a chance to detect the trap before it gets triggered, and evade it if they failed to detect it.

One approach I have used with some success is to link several hidden tiles together using a standardized Tagger naming scheme. The first is a detection zone that runs a DetectTraps macro with definable arguments so that many different trap configurations can be handled. This works similar to the classic SpellDamage macro for GGA and is triggered by a MATT Chat Message:

`Usage: /:DetectTraps title="<title>"" dice=<dice> adds=<adds> type=<type> armordiv=<divisor> rsize=<rsize> attrib=<attribute> difmod=<difficulty> skill=<skill> detectwith=<detectWith> detectdif=<detectDif> traptag=<trapTag>`
-   Title - name to display on dialog; usually the type of trap, such as "Spike Trap", "Caltrops", "Pitfall Trap", "Poison Gas", "YellowMold", "AlchemistFire", etc.
-   Dice - dice of damage per energy point; may be a fraction
-   Adds - modifier to each die of damage, zero if none
-   Type - Damage type (cr, cut, burn, etc...)
-   Divisor - Reduce DR by (x)
-   Radius - spread to Radius hexes
-   Attribute - DX, ST, DX, IQ, Will, etc for Evade or Resist
-   DifMod - Difficulty Modifier; corresponds to margin of success when the trap was created;
-   Skill - Skill name Precheck to evade, i.e. Acrobatics
-   DetectWith - defaults to PER; could be vision, hearing, etc.
-   Detect Difficulty - defaults to DifMod; use this if detection is harder or easier than evasion/resistance
-   Trap Tag - the Tagger tag base string for this trap

`/:DetectTraps title="AxeTrap" dice=5d adds=2 type=cut armordiv=5 attrib=DX difmod=-4 skill=Acrobatics detectwith=!PER! detectdif=-6 tag=AxeTrap02` 

The success and fail outcomes for DetectTraps will either warn the player about the trap or trigger it. If triggered, depending on the "title type" of the trap, the result would be to spawn either EvadeTrap or ResistEffect macros using nearly the same format as DetectTraps:

- `/:EvadeTrap title="${title}" dice=${dice} adds=${adds} type=${type} armordiv=${armorDivisor} attrib=${attribName} difmod=${difMod} skill=${skillName}`
- `/:ResistEffect title="${title}" dice=${dice} adds=${adds} type=${type} rsize=${radius} attrib=${attribName} difmod=${difMod}`

This is WIP: more coming...
