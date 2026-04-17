# Arduino Whack-a-Mole

A college embedded-systems project that turns Whack-a-Mole into a playable Arduino prototype.

<a href="https://youtu.be/thHhsyNA35w">
  <img src="assets/demo-video-thumbnail.png" alt="Demo preview" width="320" />
</a>

This project combines Arduino hardware and embedded C++ to create a physical reaction game. LEDs light up at random, the player must press the matching colored button in time, and the firmware tracks score, level progression, and difficulty changes.

For setup, wiring, and build instructions, see [TECHNICAL.md](TECHNICAL.md).

## What This Demonstrates

- Hardware-software integration in a real physical prototype
- Embedded C++ game logic and state handling
- A state-based game loop with timed event handling
- Configurable firmware structure for board pins and gameplay tuning

## What It Does

- Lights one of several colored LEDs at random.
- Waits for the player to press the matching colored button.
- Rewards correct presses and penalizes wrong ones.
- Increases game difficulty as the score grows.
- Lets the board pins and gameplay settings be configured without changing the main logic.

## Technical Challenges Solved

- Managing game state across score, level, LED status, and button state.
- Coordinating multiple timed behaviors inside the game loop.
- Detecting single button clicks without repeatedly scoring while a button is held down.
- Scaling difficulty over time while keeping the behavior configurable.
- Separating board configuration, gameplay configuration, state, and game logic into different source files.

## Stack

- Arduino Nano
- Embedded C++
- PlatformIO
- LEDs and push buttons

## Project Structure

- [`src/main.cpp`](src/main.cpp): Arduino setup and main loop
- [`src/logic.h`](src/logic.h): game rules, level progression, LED timing, and button processing
- [`src/state.h`](src/state.h): shared game state
- [`src/utils.h`](src/utils.h): LED helpers, blink behavior, and click detection
- [`src/board_config.h`](src/board_config.h): board pin mapping
- [`src/game_config.h`](src/game_config.h): gameplay tuning values
