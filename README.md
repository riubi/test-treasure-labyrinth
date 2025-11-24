# Treasure Labyrinth

Simple console text adventure. You walk through rooms, solve puzzles, collect items and look for the treasure.

## How to run

```bash
make install
make project
```

## Commands


- `go <direction>` or `<direction>` - Move in a direction (north/south/east/west)
- `look` - Examine the current room
- `take <item>` - Pick up an item from the room
- `use <item>` - Use an item from your inventory
- `inventory` - Show your inventory
- `solve` - Attempt to solve a puzzle in the current room
- `help` - Show available commands
- `quit` - Exit the game

## Demo

[![asciicast](https://asciinema.org/a/MxBGTNzaom26KAyXYj73h1pwG.svg)](https://asciinema.org/a/MxBGTNzaom26KAyXYj73h1pwG)

## Structure

```
game/
├── __init__.py
├── constants.py         # rooms, commands, constants
├── main.py              # entry point and game loop
├── player_actions.py    # player actions
└── utils.py             # room descriptions, puzzles, events
```

## Requirements

- Python 3.9+
- Poetry
