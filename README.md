# Meio DPS

Which rank gives the most damage for your mana? Every spell tooltip shows its damage, DPS
and what it really hit for in your fights.

For WoW Forever. Does one job: what your spells are worth, on their tooltips. An alternative to
Dynamic Tooltips: use one of the two.

![Shadow Bolt and Sinister Strike tooltips: before, only the game's text; with Meio DPS,
damage, DPS, damage per mana or energy, expected damage, the measured damage per cast and
the GCD](docs/before-after.png)

## What it does

Hover a damage spell or attack and see what it does for you now, worked out from the
tooltip and your character sheet. After a few fights, the measured line shows what it
really did.

- Spells: damage, DPS per second of casting, DoT rate, damage per mana
- Turn on Casts left in Settings to see how many casts your current and full mana buy
- Weapon attacks (Sinister Strike, Mortal Strike, Aimed Shot...): your weapon plus attack
  power
- Attack, Auto Shot and wand Shoot: damage per swing or shot, and DPS
- Weapons: their DPS with your attack power
- Measured: real damage per cast from Blizzard's damage meter
- GCD on every spell and ability: the global cooldown it starts, or none (handy for
  macros)
- Action buttons, off by default: each damage spell's damage per cast on its button (or
  measured, or DPS), on Blizzard's bars, Bartender4, ElvUI and Dominos. Turn on with
  `/meiodps buttons on` or Settings > Action buttons
- Every client language: on non-English clients the numbers come from the game's spell
  data, and your talents still count

![A hunter's Auto Shot tooltip with damage per shot, DPS, expected and measured, beside a
bow's tooltip with its DPS with your attack power](docs/hunter.png)

Hold Shift for the maths, and on spells your ranks side by side per mana. On action bars and
bags the tooltip updates as you press Shift; elsewhere, hover again with Shift held.

![Shadow Bolt with Shift held: how its damage is worked out, then every rank you know per
mana and per cast second, Rank 3 in green as the best per mana](docs/ranks.png)

Settings: Esc > Options > AddOns > MeioDPS, or `/meiodps`. New extras start off.

- `/meiodps casts`: everything measured so far
- `/meiodps forget`: clear the measured damage
- `/meiodps on`, `/meiodps off`: all tooltip lines
- `/meiodps buttons on`, `/meiodps buttons off`: numbers on action buttons (off by default); `/meiodps buttons expected|measured|dps` picks what they show
- `/meiodps help`: every command, each line on or off

## Coming soon

- A table of every damage spell you know, side by side: damage, per cast second, per mana
  and measured; click a column to sort (`/meiodps spells`)

![Coming soon: MeioDPS spell table: 14 Warlock spells with damage, per cast second, per
mana and measured, best in each column in green](docs/soon.png)

## Install

Use your addon manager (CurseForge, Wago), or unzip a GitHub release into
`World of Warcraft\_forever_\Interface\AddOns` and restart WoW fully.

## Feedback

Bugs, ideas or just a thumbs up: leave a comment on the CurseForge or Wago page you got it from. [GitHub issues](https://github.com/MeioNeiz/MeioDPS/issues) are welcome too.

## More Meio addons

[Meio Trainer Compare](https://www.curseforge.com/wow/addons/trainercompare) | [Meio Next Stop](https://www.curseforge.com/wow/addons/leavebutton) | [Meio Auto Rank](https://www.curseforge.com/wow/addons/meio-autorank) | [Meio Meter Hover](https://www.curseforge.com/wow/addons/meterhover) | [Meio Map](https://addons.wago.io/addons/meiomap) | [Meio Alts](https://addons.wago.io/addons/meioalts) | [Meio Nameplates](https://addons.wago.io/addons/meioplates) | [Meio Hub](https://addons.wago.io/addons/meiohub) | [Meio Pets](https://addons.wago.io/addons/meiopets) | [Meio Stats](https://addons.wago.io/addons/meiostats) | [Meio Bags](https://addons.wago.io/addons/meiobags) | [Meio Fixes](https://addons.wago.io/addons/meiofixes) | [Meio Flight Times](https://addons.wago.io/addons/meioflighttimes) | [Meio Tooltips](https://addons.wago.io/addons/meiotooltipfold) | [Meio Autorun](https://addons.wago.io/addons/meioautorunturn) | [Meio Mail](https://addons.wago.io/addons/meiomail) | [Meio QoL](https://addons.wago.io/addons/meioqol) | [Meio TSM Browse](https://addons.wago.io/addons/tsmbrowse) | [Meio Shards](https://addons.wago.io/addons/meioshards) | [Meionomics](https://www.curseforge.com/wow/addons/meionomics) | [Meio Spike Check](https://addons.wago.io/addons/meiospikecheck) | [Meio BiS Extras](https://addons.wago.io/addons/meiobisextras) | [Meio Buff Thanks](https://addons.wago.io/addons/meiobuffthanks) | [Meio Flare Fixes](https://addons.wago.io/addons/meioflarefixes) | [Meio Flare Questie](https://addons.wago.io/addons/meioflarequestie) | [Meio Deaths](https://addons.wago.io/addons/meiodeaths) | [Meio Ding](https://addons.wago.io/addons/meioding) | [Meio Dungeons](https://addons.wago.io/addons/meiodungeons) | [Meio Errors](https://addons.wago.io/addons/meioerrors) | [Meio Escort](https://addons.wago.io/addons/meioescort) | [Meio Guild Race](https://addons.wago.io/addons/meioguildrace) | [Meio Notes](https://addons.wago.io/addons/meionotes) | [Meio Quests](https://addons.wago.io/addons/meioquests) | [Meio Rares](https://addons.wago.io/addons/meiorares) | [Meio Rolls](https://addons.wago.io/addons/meiorolls)

## Licence

[MIT](LICENSE)
