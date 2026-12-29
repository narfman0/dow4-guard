# Imperial Guard for Dawn of War IV

A faction pack for [DoW4 Factions](https://github.com/narfman0/dow4-factions): **Imperial Guard** as its own entry in the
skirmish lobby, built on the Adeptus Mechanicus rules. Single-player skirmish only.

The game ships Cadians, Scout Sentinels and the Rogal Dorn for its campaign, with models, weapons, animations and voices, but no
Guard faction to play. This pack puts them into one. What the game does not have comes from Ultimate Apocalypse.

**Status:** playable, in development. All 36 borrowed models convert and 33 of them were photographed in the game (2026-12-29); the AI
plays it in matches. Not balanced and not played by hand yet.

## Commanders

| Commander | Rules of | |
|---|---|---|
| Lord General | `unit_adm_skimarshaluniq_default` | Commander of the regiment, with a plasma gunner bodyguard (Skitarii Marshal rules). |
| Primaris Psyker | `unit_adm_tchnoarchuniq_default` | Sanctioned battle psyker who throws lightning (Technoarcheologist rules). |

## Units

| Unit | Slot it fills | Model, weapons and voice |
|---|---|---|
| Cadian Shock Troops (10, plasma guns) | `unit_adm_skivanguard*` | the game's own |
| Cadian Infantry Platoon (20, grenade launchers) | `unit_adm_skiranger*` | the game's own |
| Scout Sentinel (multilaser, missile launcher) | `unit_adm_ironstrider*` | the game's own |
| Armoured Sentinels (pair; plasma cannon, missile launcher) | `unit_adm_kastelan*` | the game's own |
| Rogal Dorn Battle Tank | `unit_adm_skorpius_ferrumitecannon` | the game's own, its big cannon fires only as the cannon shot ability (that is how the game made it), the other guns by themselves |
| Cadian Castellan | extra unit, joins Cadian squads | the game's own |
| Commissar | extra unit, joins Cadian squads | Ultimate Apocalypse model, rules of the game's Veteran |
| Leman Russ, Vanquisher, Hydra | `unit_adm_dunecrawler*` | Ultimate Apocalypse models; Leman Russ and Vanquisher fire the Skorpius' shell cannon, the Hydra keeps the donor's anti-air guns |
| Chimera (no transport) | extra unit | Ultimate Apocalypse model, multilaser of the Sentinel |
| Basilisk | `unit_adm_skorpius_belleroscannon*` | Ultimate Apocalypse model, donor's weapon |
| Baneblade | `unit_adm_knightcastellan*` | Ultimate Apocalypse model, donor's weapons |
| Rough Riders | `unit_adm_sicarian*` | Ultimate Apocalypse model, donor's weapons |
| Ogryns | `unit_adm_electropriest*` | Ultimate Apocalypse model, donor's weapons |
| Heavy Weapons Team (heavy bolter, lascannon) | `unit_adm_katabreach*` | Ultimate Apocalypse model, donor's weapons |
| Kasrkin (hellgun, plasma, flamer) | `unit_adm_katadestroy*` | Ultimate Apocalypse model, donor's weapons |
| Techpriest Enginseer (builder) | `unit_adm_datasmith*` | Ultimate Apocalypse model, donor's rules |

The computer player plans in the donor's roster: it fields everything but the Castellan, the Commissar, the Chimera and the Basilisk.

## Buildings

| Imperial Guard | Adeptus Mechanicus building it is a twin of |
|---|---|
| Regimental Command | `bdg_adm_hq*` |
| Infantry Barracks | `bdg_adm_production1*` |
| Tactica Control | `bdg_adm_production2*` |
| Motor Pool | `bdg_adm_production3*` |
| Mars Pattern Command | `bdg_adm_production4*` |
| Vox Relay | `bdg_adm_pylon*` |
| Void Shield Generator | `bdg_adm_shieldsmall*` |
| Large Void Shield Generator | `bdg_adm_shieldlarge*` |
| Valkyrie Transport | `bdg_adm_katadelivery*` |
| Listening Post | `bdg_adm_listeningpost*` |
| Plasma Generator | `bdg_adm_powergenerator*` |
| Power Node | `bdg_adm_powernode*` |
| Heavy Bolter Emplacement | `bdg_adm_turretsmall*` |
| Heavy Flamer Emplacement | `bdg_adm_turretsmall_cognisflamer*` |
| Lascannon Emplacement | `bdg_adm_turretsmall_cognislascannon*` |
| Plasma Emplacement | `bdg_adm_turretsmall_plasmaculverin*` |

## Limits

- The colour schemes change the Ultimate Apocalypse models only. The game's own models keep the Cadian colours they come with.
- The Chimera carries nobody.
- Weapon numbers of the game's own units were made for the campaign and are scaled here with the simulator of [dow4-balance](https://github.com/narfman0/dow4-balance); nobody has balanced them in play.

## Install

1. Install the DoW4 Factions plugin (see its README).
2. Copy this repository's `pack/` folder to `BepInEx/plugins/DoW4Factions/packs/gua/`.
3. Pick **Imperial Guard** in the skirmish lobby's faction list.

## What is in this repository

Data tables only: identifiers, donor links, names and numbers (`pack/*.json`), MIT licence. No models,
pictures or audio are included or distributed. `mapping.json` and `voices.json` describe which model and
voice set go with which unit; the files themselves are built locally with the DoW4 Factions tools from art
you already have and stay on your machine.

Unofficial fan project. Warhammer 40,000 and Dawn of War are trademarks of Games Workshop; Dawn of War IV
is by KING Art Games.
