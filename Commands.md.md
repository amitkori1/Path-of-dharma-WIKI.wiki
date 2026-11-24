
# Commands Guide

Commands require cheats or operator permissions.

## Basic Commands
| Command | Description |
|---|---|
| `/scriptevent bg:help` | Display all available commands |
| `/scriptevent bg:status` | Display Dharma Journal |
| `/scriptevent bg:quests` | Display quest progress |
| `/scriptevent bg:meditate` | Start meditation |
| `/scriptevent bg:verse` | Display a random spiritual verse |
| `/scriptevent bg:hud` | Toggle Karma HUD |
| `/scriptevent bg:foods` | Display vegetarian and non-vegetarian food information |

## Emote Commands
| Command | Description |
|---|---|
| `/scriptevent bg:emote` | List available emotes |
| `/scriptevent bg:emote wave` | Perform Wave |
| `/scriptevent bg:emote dance` | Perform Dance |
| `/scriptevent bg:emote namaste` | Perform Namaste |
| `/scriptevent bg:emote cheer` | Perform Cheer |

## NPC Commands
Spawn all six NPCs:
```text
/scriptevent bg:shrine
```

Spawn an individual NPC:
```text
/scriptevent bg:spawn krishna
/scriptevent bg:spawn arjuna
/scriptevent bg:spawn rishi
/scriptevent bg:spawn yogi
/scriptevent bg:spawn protector
/scriptevent bg:spawn guardian
```
NPCs spawn approximately two blocks in front of the player.

## Item Commands
Format:
```text
/scriptevent bg:give <item>
```
Item IDs:
```text
sudarshan_chakra
gandiva
brahmastra
divine_amulet
lotus_essence
ancient_scroll
portal_key
khanda
vajra
emote_charm
```
Examples:
```text
/scriptevent bg:give gandiva
/scriptevent bg:give lotus_essence
/scriptevent bg:give vajra
```

## Karma and Energy Commands
Set Karma:
```text
/scriptevent bg:setkarma 800
```
Add or subtract Karma:
```text
/scriptevent bg:karma 50
/scriptevent bg:karma -20
```
Set Divine Energy:
```text
/scriptevent bg:energy 100
```
Reset player progress:
```text
/scriptevent bg:reset
```
This resets the player's saved Path of Dharma progress.

## Quest Administration
Manually complete a quest:
```text
/scriptevent bg:complete warrior_trial
/scriptevent bg:complete village_service
/scriptevent bg:complete path_of_peace
/scriptevent bg:complete scholar
/scriptevent bg:complete temple_trial
```
These are administrative/testing commands, not normal quest progression.