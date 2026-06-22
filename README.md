# 🚀 Galaxy Wars

A C++ space shooter game built with SFML. Battle through waves of enemies, dodge asteroids, collect power-ups, and take down a boss to win.

---

## 📋 Requirements

- Windows (x64)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) with the **Desktop development with C++** workload
- [SFML 3](https://www.sfml-dev.org/) — DLLs are included in this repository

---

## 🎮 How to Run

1. Clone or download this repository
2. Open `proj_oop2.sln` in Visual Studio
3. Set the build configuration to **Release** or **Debug** (x64)
4. Build and run (`Ctrl+F5`)

> The SFML DLLs and all game assets must be in the same directory as the executable. If you run the `.exe` directly, make sure they are in the same folder.

---

## 🕹️ Controls

| Key | Action |
|-----|--------|
| **Arrow Keys** | Move spaceship |
| **Space** | Shoot |
| **P** | Pause / Resume |
| **ESC** | Quit |

---

## 🌟 Features

- OOP design with a full class hierarchy
- Custom exception handling (`GameException` and subclasses)
- Multiple enemy types including a boss enemy
- Collectible coins, diamonds, and power-ups
- Background music and sound effects via SFML Audio
- Save / load system for game progress
- Asteroid obstacles

---

## 📁 Project Structure

```
GalaxyWars/
├── main.cpp              # Entry point and game loop
├── Header.h              # All class definitions and game logic
├── proj_oop2.sln         # Visual Studio solution file
├── proj_oop2.vcxproj     # Visual Studio project file
├── *.png                 # Game sprites (spaceship, enemies, asteroids, etc.)
├── *.mpeg                # Audio files (background music, bullet, power-up sounds)
└── sfml-*.dll            # SFML runtime DLLs (required to run the game)
```

---

## 🔧 Dependencies

This project uses **SFML 3** for graphics, audio, and window management. The required DLLs are bundled:

- `sfml-graphics-3.dll`
- `sfml-audio-3.dll`
- `sfml-window-3.dll`
- `sfml-system-3.dll`
- `sfml-network-3.dll`

---

## 👤 Author

**24i0840** — Computer Science Assignment (CSA)
