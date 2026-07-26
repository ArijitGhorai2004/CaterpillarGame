# 🐛 Caterpillar Game

A simple Snake-style arcade game built with Python's built-in `turtle` graphics module. Guide the caterpillar around the screen to eat leaves — each leaf makes the caterpillar longer and faster. Hit the edge of the window and it's game over!

## Gameplay

- Press **SPACE** to start the game.
- Use the **arrow keys** to steer the caterpillar (Up, Down, Left, Right).
- Eat the red leaf to score points — the caterpillar grows longer and speeds up with every leaf.
- Going outside the game window ends the game.
- Press **SPACE** again to restart after Game Over.

## Requirements

- Python 3.x
- `turtle` (included in the Python standard library — no extra installation needed on most systems)

> **Note:** On some Linux distributions, `tkinter` (which `turtle` depends on) isn't installed by default. If you get an import error, install it with:
> ```bash
> sudo apt-get install python3-tk
> ```

## How to Run

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Run the game:
   ```bash
   python Caterpillar.py
   ```

## Project Structure

```
.
├── Caterpillar.py     # Main game script
├── README.md           # Project documentation
└── requirements.txt    # Python dependencies
```

## Known Notes

- The score display position is calculated relative to the window size, so it may shift slightly if the window is resized before starting.
- The game runs in an infinite loop while active — closing the turtle window will end the game.

## License

Feel free to use, modify, and share this project.
