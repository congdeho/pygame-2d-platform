# Shovel Knight
A minimal clone of the game written in Python using the [pygame](https://www.pygame.org/) library.

## Preview
![](assets/demo.gif)

## Requirements
- Python 3.9+
- Pygame 2.0+

## Installation and Running

### Method 1: Using pip
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd shovel-knight-game

# Install pygame
pip install pygame

# Run the game
python main.py
```

### Method 2: Using Poetry
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd shovel-knight-game

# Install dependencies
poetry install

# Run the game
poetry run python main.py
```

## Controls
- Arrow keys or WASD: Move the knight
- Space: Jump
- Attack: Use mouse or designated key

## Features
- 2D platformer gameplay
- Sprite animations
- Level system
- Physics engine
- Sound effects and music

## Project Structure
```
├── assets/          # Game assets (images, sounds, levels)
├── engine/          # Game engine modules
├── main.py         # Main game file
├── config.py       # Game configuration
├── player.py       # Player logic
├── enemy.py        # Enemy logic
├── camera.py       # Camera system
└── pyproject.toml  # Poetry configuration
```

## License
MIT License
