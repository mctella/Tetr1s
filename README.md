## Tetris

# Tetris - T1tanEngine

A C++ Tetris clone built on **[T1tanEngine](https://github.com/mctella/T1tanEngine)**, exercising grid-based state management, timed piece drops, and custom audio/visual assets.

![Tetris Gameplay](https://github.com/user-attachments/assets/25864f62-7a17-450f-842b-59e53f16fd50)

## Technical Highlights
- **Grid & Piece Mechanics:** Playfield matrix management, SRS, rendering and collision detection all done through bitwise operations on uint16 bitmaps.
- **Frame-Independent Timing:** Uses `T1tanEngine`'s `Timer` and deltaTime loop to scale drop intervals as the player advances levels.
- **Custom Assets Formats:** Block sprites, SFX and Music are done in custom formats with [TextEdit](https://github.com/mctella/TextEdit)

- ## Controls
- | A - D / D-Pad Left - Right | Move Horizontally |
- | W / D-Pad Up | Hard Drop |
- | S / D-Pad Down | Soft Drop |
- | Left - Right / Cross - Square | Rotate |
- | G / Triangle | Hold |
- | P / Options | Pause |
- | Esc / Share | Quit |

## Prerequisites
- C++17 compiler
- SDL2 & SDL2_ttf
- **[T1tanEngine](https://github.com/mctella/T1tanEngine)**

### Build
```bash
cmake -S . -B build
cmake --build build
