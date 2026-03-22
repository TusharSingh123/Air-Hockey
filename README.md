# Air Hockey Game

A hand gesture-based Air Hockey game built with Python and computer vision. Control the paddles using hand gestures detected through a webcam!

## Overview

This project implements an interactive Air Hockey game where players control paddles using hand gestures detected via OpenCV. The game tracks hand movements and translates them into paddle positions in real-time.

## Features

- **Hand Gesture Control**: Control paddles using hand gestures from your webcam
- **Real-time Detection**: Uses OpenCV for real-time hand detection and tracking
- **Color-based Tracking**: Trackbar-based HSV color threshold adjustment for accurate hand detection
- **Score Tracking**: Keeps track of player A and B scores
- **Collision Detection**: Realistic ball-paddle collision physics
- **Speed Dynamics**: Ball speed increases with each paddle hit

## Project Structure

```
Air Hockey/
├── main.py                 # Main application entry point
├── requirements.txt        # Project dependencies
├── utils/
│   ├── __init__.py
│   ├── Ball.py            # Ball class and physics
│   ├── Paddle.py          # Paddle class definition
│   ├── Score.py           # Score tracking system
│   ├── hand_detection.py  # Hand detection using color masks
│   ├── collision.py       # Collision physics
│   └── constants.py       # Game constants and configurations
└── README.md              # This file
```

## Libraries Used

### Core Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| **opencv-python** | 4.8.1.78 | Computer vision library for webcam access, image processing, hand detection, and game rendering |
| **numpy** | 1.24.3 | Numerical computing library used for array operations in hand detection |

### Python Standard Library (Built-in)
- **random**: Used for random number generation

## Installation

### Prerequisites
- Python 3.7 or higher
- Webcam/Camera connected to your computer

### Setup

1. Clone or download the project:
   ```bash
   cd "Air Hockey"
   ```

2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the game:
   ```bash
   python main.py
   ```

## How to Play

1. **Start the Game**: Run `python main.py`

2. **Control Paddles**: 
   - Move your hand(s) in front of the webcam
   - The game detects hand positions and controls the paddles
   - One hand controls the left paddle (Player A - Blue)
   - Two hands control both paddles (Player A - Blue, Player B - Green)

3. **Adjust Detection**: 
   - A "Trackbars" window will appear for color calibration
   - Use the trackbars to adjust HSV values for better hand detection
   - Find the values that best detect your hand's color

4. **Win Condition**: 
   - First player to reach 5 points wins
   - Score is displayed on the screen

5. **Exit**: Press 'Q' to quit the game

## Game Constants

All game constants are defined in `utils/constants.py`:

- **Window Size**: 700x500 pixels
- **Ball Radius**: 15 pixels
- **Ball Color**: White (255, 255, 255)
- **Initial Ball Velocity**: 2 pixels/frame
- **Paddle Dimensions**: 20x100 pixels
- **Speed Increment Factor**: 1.25x per paddle hit
- **Max Score**: 5 points to win

## Game Components

### Ball
- Moves with constant velocity
- Bounces off top and bottom walls
- Increases speed on paddle collision
- Resets to center when scoring

### Paddles
- Controlled by hand gesture positions
- Move vertically within screen bounds
- Blue paddle (Left) - Player A
- Green paddle (Right) - Player B

### Hand Detection
- Uses HSV color space for hand detection
- Real-time contour tracking
- Supports detection of 1-2 hands
- Adjustable via trackbars

### Score System
- Tracks points for both players
- Detects winner at 5 points
- Resets ball after scoring

## Controls

| Input | Action |
|-------|--------|
| Hand Motion | Move paddles |
| Trackbar Adjustment | Calibrate hand detection |
| Q Key | Quit game |

## Collision Physics

The game includes:
- Ball-to-paddle collision detection
- Ball bouncing off top and bottom walls
- Speed increase on each paddle hit (1.25x factor)
- Score increment on missed balls

## Troubleshooting

### Hand Detection Not Working
- Adjust the HSV trackbars in the "Trackbars" window
- Ensure good lighting conditions
- Make sure your hand contrasts well with the background

### Ball Moving Too Fast/Slow
- Modify `BALL_VEL` in `utils/constants.py`
- Adjust `SPEED_INCREMENT` for collision speed increase

### Webcam Not Found
- Ensure your webcam is properly connected
- Check that no other application is using the webcam
- Try disconnecting and reconnecting the webcam

## Future Enhancements

- Two-player network multiplayer support
- Different difficulty levels
- Sound effects and background music
- AI opponent for single-player mode
- Customizable game rules and difficulty settings
- Start/Pause menu

## Author Notes

This project demonstrates:
- Real-time computer vision with OpenCV
- Object-oriented game design in Python
- Color-based object detection and tracking
- Basic physics and collision detection

## License

This project is open source and available for educational purposes.
