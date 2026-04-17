# Technical Guide

This document is for developers who want to understand, configure, build, or run the project.

## Requirements

- VS Code
- [PlatformIO extension](https://platformio.org/platformio-ide)
- Arduino Nano compatible board
- 4 LEDs
- 4 push buttons
- jumper wires / breadboard or equivalent wiring setup

## Build Environment

The project is configured in [`platformio.ini`](platformio.ini) for:

- `platform = atmelavr`
- `board = nanoatmega328`
- `framework = arduino`

## Configuration

### Board Pins

Update the pin mapping in [`src/board_config.h`](src/board_config.h) to match your hardware wiring.

Button pins:

- `BTN_RED`
- `BTN_GREEN`
- `BTN_BLUE`
- `BTN_YELLOW`

LED pins:

- `LED_RED`
- `LED_GREEN`
- `LED_BLUE`
- `LED_YELLOW`

### Gameplay Settings

You can tune the game behavior in [`src/game_config.h`](src/game_config.h).

- `INIT_LED_SHOW_DURATION_MS`: time an LED stays on, in milliseconds. Example: `1000 = 1 second`.
- `INIT_WAIT_BEFORE_NEW_LED_MS`: time between light displays.
- `MIN_LED_SHOW_DURATION_MS`: as the levels get harder, LEDs will stay on for less time, but never below this value.
- `MAX_WAIT_BEFORE_NEW_LED_MS`: as the levels get harder, the time before another LED appears can increase, but it will never go above this value.
- `SCORE_NEEDED_TO_LEVEL_UP`: every time the score increases by this amount, the player moves to a harder level. Example: if this is set to `10`, the player levels up at `10`, `20`, `30`, and so on.
- `SCORE_INCREMENT_PER_RIGHT_CLICK`: a "right" click means pressing the button that matches the LED color. Every correct click increases the score by this value.
- `SCORE_DECREMENT_PER_WRONG_CLICK`: a "wrong" click means pressing a button that does not match the LED color. Every wrong click decreases the score by this value.
- `MAKE_HARDER_FACTOR`: controls how much harder the game becomes on each level. Higher values make the lights display faster. The LED show duration will never go below `MIN_LED_SHOW_DURATION_MS`, and the wait time before a new LED appears will never go above `MAX_WAIT_BEFORE_NEW_LED_MS`.
- `BLINK_DURATION_MS`: when the game starts or the player levels up, all LEDs blink using this duration.

## How To Run

1. Open the project in VS Code.
2. Install the PlatformIO extension if it is not already installed.
3. Connect your Arduino Nano.
4. Adjust the pin mapping in [`src/board_config.h`](src/board_config.h) if needed.
5. Build and upload the firmware using PlatformIO.


## How The Code Is Organized

- [`src/main.cpp`](src/main.cpp): initializes serial, random seed, button modes, LED modes, and runs the main game loop
- [`src/state.h`](src/state.h): defines shared runtime state including score, level, timing values, LED state, and button state
- [`src/logic.h`](src/logic.h): handles spawning LEDs, hiding expired LEDs, scoring, and difficulty progression
- [`src/utils.h`](src/utils.h): contains helper functions such as LED toggling, blink sequences, percentage calculations, and button edge detection
- [`src/board_config.h`](src/board_config.h): defines the board pin mapping for buttons and LEDs
- [`src/game_config.h`](src/game_config.h): defines configurable gameplay values such as timing, score rules, and difficulty scaling

## Implementation Notes

- The project uses a state struct to keep gameplay state in one place.
- LED timing is handled with `millis()`-based checks rather than putting the main loop to sleep.
- Button handling tracks whether a button is already being held down so one press counts once.
- Startup and level-up feedback are handled by blinking all LEDs.

## Demo

The public demo video is linked from the main [README](README.md).
