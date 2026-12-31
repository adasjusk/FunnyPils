[![GitHub release](https://flat.badgen.net/github/release/adasjusk/FunnyPils)](https://github.com/adasjusk/FunnyPils/)
[![LabAPI Version](https://flat.badgen.net/static/LabAPI%20Version/v2.0.0)](https://github.com/northwood-studios/LabAPI)
[![License](https://flat.badgen.net/github/license/adasjusk/FunnyPils/)](https://github.com/adasjusk/FunnyPils/blob/main/LICENSE)
# About FunnyPils
The SCP-500 but redesigned to give funny effects similar to Chaos Theory server plugin (LabApi)<br>
This plugin is used in OrangLT SCP server! 
Effect chances, the leaky scientist settings and the steal range are in `config.yml`.<br>
Items that do not fit in the inventory drop on the floor.<br>

### Good effects
| EFFECT NAME        | CHANCE | DESCRIPTION                                     |
|--------------------|--------|-------------------------------------------------|
| NORMAL             | 25     | Nothing happens                                 |
| COCACOLA           | 25     | Gives Coca Cola (SCP-207)                       |
| HEALTH_BOOST       | 50     | Full heal                                       |
| INCREASE_MAX_HP    | 25     | +100 max health, fully healed                   |
| GIVE_ITEMS         | 20     | Medkit + Painkillers                            |
| SPEED_BOOST        | 40     | Movement boost for 10s                          |
| ARTIFICIAL_HEALTH  | 20     | +50 AHP                                         |
| REGENERATION       | 30     | Vitality regen + instant 50 HP                  |
| ADRENALINE_RUSH    | 30     | Adrenaline + stamina + speed                    |
| IRON_SKIN          | 25     | Heavy damage + bodyshot reduction               |
| CANDY_RUSH         | 20     | Rainbow candy buff                              |
| MEDIC_KIT          | 25     | Medkit + Adrenaline + Painkillers + AHP         |
| SCP1853            | 12     | Dexterity (enhanced perception)                 |

### SCP gifts
| EFFECT NAME        | CHANCE | DESCRIPTION                                     |
|--------------------|--------|-------------------------------------------------|
| KEYCARD_O5         | 8      | Best keycard                                    |
| SCP127_GUN         | 15     | SCP-127 talking gun                             |
| SCP268             | 10     | Invisible hat                                   |
| SCP2176            | 8      | Magic bulb                                      |
| SCP018             | 10     | Bouncing ball                                   |

### Team / PvP
| EFFECT NAME        | CHANCE | DESCRIPTION                                     |
|--------------------|--------|-------------------------------------------------|
| SPAWN_ALLY         | 30     | Summons a spectator as an ally                  |
| SWITCH_TEAM        | 25     | Switches player to the enemy team               |
| STEAL_HEALTH       | 30     | Steals HP from up to 3 enemies within 20 m      |
| VAMPIRE            | 18     | Drains 40 HP from enemies within 20 m + AHP     |

### Very OP (rare)
| EFFECT NAME        | CHANCE | DESCRIPTION                                     |
|--------------------|--------|-------------------------------------------------|
| GODMODE            | 5      | 500 HP, full AHP, near-invincible, fast         |
| JUGGERNAUT         | 7      | +300 HP, bodyshot immunity, Logicer + ammo      |
| ARSENAL            | 8      | E-11 + Revolver + grenade + supplies            |
| O5_PACKAGE         | 6      | O5 card + SCP-268 + SCP-207 + Adrenaline        |
| SUPER_SPEED        | 8      | Max movement boost for 30s                      |

### Bad effects
| EFFECT NAME        | CHANCE | DESCRIPTION                                     |
|--------------------|--------|-------------------------------------------------|
| POISONED           | 25     | Poison damage                                   |
| BLEEDING           | 25     | Heavy hemorrhage                                |
| ON_FIRE            | 25     | Burn damage                                     |
| CONCUSSION         | 20     | Concussed + deafened                            |
| BLINDED            | 20     | Blindness + flash                               |
| SLOWED             | 25     | Movement slowed                                 |
| ROOTED             | 15     | Cannot move for 6s                              |
| EXHAUSTED          | 20     | No stamina + slowed                             |
| HEALTH_DRAIN       | 20     | Loses two-thirds of current HP                  |
| CORRODING          | 8      | Pocket dimension damage                         |
| HEART_ATTACK       | 6      | Cardiac arrest                                  |
| AMNESIA            | 15     | Amnesia vision                                  |
| GLASS_CANNON       | 10     | 15 HP but a loaded Revolver                     |

### Leaky scientists
Each round there is a **20%** chance (configurable) that all scientists become "leaky" — every **10 seconds** while alive they drop an SCP-500 pill on the floor, up to **5** pills per player each round.