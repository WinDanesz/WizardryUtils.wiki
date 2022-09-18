# Description
WizardryUtils currently registers 6 new [attribute modifiers](https://minecraft.fandom.com/wiki/Attribute) to the game.
All of these are a reimplementation of the spell modifiers of the Electroblob's Wizardry mod, and their purpose is to create armor, tools, baubles, or whatever item you'd like with custom modifiers that can affect spells!

Example give command:
```
/give @p minecraft:leather_boots 1 0 {AttributeModifiers:[{AttributeName:"wizardryutils.SpellPotency",Name:"wizardryutils.SpellPotency",Slot:"feet",Amount:0.05,Operation:0,UUIDMost:20828,UUIDLeast:107233}]}
```
# New Attributes
## Spell Potency
| Name | Minimum Value | Maximum Value (Configurable) | Default Value |
| - | - | - | - |
| `wizardryutils.SpellPotency` | -5 | 5 | 1 |

Increases (or decreases with a negative value) the "strength" of spells.
I intentionally said strength and not damage, because not all spells are affected by Potency and not all of them deal damage. If a spell was implemented in a way it utilizes Potency, it will be affected by this modifier. This usually means the damage of attacking spells, the healing amount of healing spells, the potion amplifier of some buff spells, etc.

## Spell Blast
Increases (or decreases with a negative value) the effect radius of spells.
This modifier scales the effect radius/blast radius of spells that make use of the modifier. Same effect as the [Wand Blast Upgrade Scroll](https://github.com/Electroblob77/Wizardry/wiki/Special-Wand-Upgrades#blast-upgrade).

## Spell Range
Increases (or decreases with a negative value) the reach of spells.
This modifier scales the effect range/reach of spells that make use of the modifier. Same effect as the [Wand Range Upgrade Scroll](https://github.com/Electroblob77/Wizardry/wiki/Special-Wand-Upgrades#range-upgrade).