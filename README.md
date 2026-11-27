# 🏀 Basketball Game



- **Name:** Mehedi Hassan Prince
- **Student ID:** 11230321512
- **Section:** 7A
- **Course Code:** 4108
- **Course Title:** Computer Graphics and Multimedia System
- 

## About the Game

Basketball Game is a simple 2D sports game. The player moves along the court and shoots a basketball toward the hoop. The game demonstrates graphical output, keyboard interaction, object movement, collision/goal detection, score display, and a game-over state.

## How to Play

- **Left Arrow:** Move player left
- **Right Arrow:** Move player right
- **Space / Enter:** Shoot the basketball
- **R:** Restart after game over
- **Esc:** Quit the game

## Features

- Graphical game window and basketball court
- Keyboard-controlled player movement
- Animated basketball movement with gravity
- Hoop/goal detection and score tracking
- Shots counter
- Game-over screen showing final score
- Restart and quit options

## Technologies Used

- C++
- WinBGIm (`graphics.h`)
- MinGW / GCC
- Git and GitHub

## Build and Run

This project uses **WinBGIm**, so it is intended for a Windows computer with a compatible MinGW/WinBGIm setup.

1. Install a MinGW compiler and configure WinBGIm.
2. Open a terminal in the project folder.
3. Compile:

```bash
g++ src/main.cpp -o BasketballGame.exe -lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
```

4. Run `BasketballGame.exe`.

> Library setup differs between MinGW distributions. If your compiler cannot find `graphics.h` or `libbgi`, configure the WinBGIm include and library paths first.



## Project Structure

```text
Basketball-Game/
├── src/
│   └── main.cpp
├── screenshots/
│   ├── gameplay.png
│   └── gameover.png
├── README.md
└── .gitignore
```

## Developer

**Mehedi Hassan Prince**  
Department of Computer Science & Engineering  
Northern University of Business and Technology Khulna (NUBTK)

