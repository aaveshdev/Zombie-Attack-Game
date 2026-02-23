# Zombie Attack Game

## Made with Dragon

An action-packed zombie survival game developed entirely in the **Dragon** programming language.

This project demonstrates the power of Dragon's **Foreign Function Interface (FFI)** and **Memory Management** systems. It renders graphics by directly communicating with **Allegro 5** and **OpenGL**, and handles player movement and input natively without external wrappers.

## Requirements

- **Operating System:** Windows (Required)
  - This example relies on specific Windows libraries (`allegro-5.2.dll`, `allegro_image-5.2.dll`, `allegro_font-5.2.dll`, `allegro_ttf-5.2.dll`, `opengl32.dll`, `glu32.dll`).
- **Dragon:** Version **1.0.3** or higher.
  - _Note: This game requires Dragon's newly modularized `ffi`, `math`, `mem`, `struct`, and `file` standard libraries._

## Dependencies

To run this game, ensure the following files are present in the same directory as the script:

- `allegro-5.2.dll`
- `allegro_image-5.2.dll`
- `allegro_font-5.2.dll`
- `allegro_ttf-5.2.dll`
- `floor.png` (Texture file)
- `sand.png` (Texture file)
- `arial.ttf` (Font file)
- _Note: `opengl32.dll` and `glu32.dll` are standard Windows system files and do not need to be downloaded or moved._

## How to Run

1. Place the required Allegro `.dll` files and the assets (`floor.png`, `sand.png`, `arial.ttf`) in your project folder alongside your game script.
2. Open your terminal or command prompt.
3. Run the game using the Dragon:

```bash
dragon game.dgn
```
