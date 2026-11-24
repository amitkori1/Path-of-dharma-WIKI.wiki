# Configuration Commands

View all configuration settings:
```text
/scriptevent bg:config
```

Change a setting:
```text
/scriptevent bg:config nonVeg.penalty 2
```
This changes the non-vegetarian food penalty from 1 to 2 Karma.

## Useful Configuration Settings
| Setting | Purpose |
|---|---|
| `nonVeg.enabled` | Enable or disable food penalties |
| `nonVeg.penalty` | Non-vegetarian food Karma penalty |
| `kindness.enabled` | Enable kindness rewards |
| `kindness.dailyCap` | Daily kindness Karma limit |
| `trade.enabled` | Enable trading rewards |
| `trade.karma` | Karma gained from trades |
| `emotes.enabled` | Enable or disable emotes |
| `events.enabled` | Enable or disable world events |
| `events.omenSpawns` | Enable optional hostile omen spawns |
| `gandiva.draw` | Enable Gandiva charging mechanics |

Example:
```text
/scriptevent bg:config emotes.enabled false
```

Reset all settings:
```text
/scriptevent bg:config reset
```

Toggle debug mode:
```text
/scriptevent bg:debug
```

Configuration changes are saved with the world and survive restarts.