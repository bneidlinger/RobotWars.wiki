# Robot Wars - Combat Coding Arena

Welcome to the Robot Wars wiki! This guide will help you understand, set up, and contribute to the Robot Wars project - a browser-based coding combat arena where players write JavaScript algorithms to control battle robots.

## Table of Contents

- [[Overview](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#overview)](#overview)
- [[Features](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#features)](#features)
- [[Technology Stack](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#technology-stack)](#technology-stack)
- [[System Architecture](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#system-architecture)](#system-architecture)
- [[Getting Started](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#getting-started)](#getting-started)
- [[Game Mechanics](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#game-mechanics)](#game-mechanics)
- [[Robot API Reference](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#robot-api-reference)](#robot-api-reference)
- [[Deployment Guide](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#deployment-guide)](#deployment-guide)
- [[Contributing](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#contributing)](#contributing)
- [[Future Roadmap](https://claude.ai/chat/45fd6a97-7900-45ea-b3b7-a02efbd79f6b#future-roadmap)](#future-roadmap)

## Overview

Robot Wars is an online multiplayer game inspired by classic programming games like CROBOTS. Players write JavaScript code that controls a robot in a 2D arena, competing against other player-programmed robots in real-time battles.

Rather than relying on reflexes or timing, success in Robot Wars depends entirely on the quality of your algorithm - how well your robot can scan for enemies, navigate the arena, aim weapons, and react to damage.

The game features a client-server architecture with authoritative server-side simulation to ensure fair play, combined with smooth, responsive client-side rendering.

![Robot Wars Arena Screenshot](https://example.com/screenshot.png) *(Replace with actual screenshot)*

## Features

### Core Gameplay
- **Algorithmic Combat**: Write JavaScript code to control your robot's behavior
- **Real-time Multiplayer**: Battle against other players' robots online
- **Authoritative Server**: Server-side physics and collision detection prevent cheating
- **Multiple Robot Types**: Choose from different robot appearances with unique characteristics
- **Rich Visual Feedback**: See your algorithm in action with detailed battle animations

### Player Experience
- **Code Editor**: Built-in JavaScript editor with syntax highlighting
- **Robot Console**: Real-time console output from your robot's code for debugging
- **Stats Panel**: Live battle statistics and robot health monitoring
- **Game History**: Track recent match results and performance

### Advanced Features
- **Code Loadouts**: Save and load different robot algorithms
- **Test Mode**: Practice against AI opponents to refine your strategies
- **Self-Destruct Protocol**: Emergency termination option during battles
- **Spectator Mode**: Watch ongoing battles when you join mid-game

## Technology Stack

### Frontend
- **HTML5/CSS3**: Responsive game interface
- **Canvas API**: For rendering the game arena and robots
- **JavaScript (ES6+)**: Core game logic and user interface
- **CodeMirror**: In-browser code editor
- **Socket.io Client**: Real-time communication with server

### Backend
- **Node.js**: JavaScript runtime for the server
- **Express.js**: Web framework for serving assets and API endpoints
- **Socket.io**: WebSocket-based real-time communication
- **VM Module**: Sandboxed execution of player code

## System Architecture

Robot Wars follows a client-server model with clear separation of concerns:

### Server-Side Components
- **Game Manager**: Handles player connections, matchmaking, and game instantiation
- **Game Instance**: Manages individual game sessions and state
- **Robot Interpreter**: Safely executes player code in a sandboxed environment
- **Collision System**: Detects and resolves interactions between robots and missiles

### Client-Side Components
- **Network Handler**: Manages WebSocket communication with the server
- **Game Renderer**: Draws the arena, robots, missiles, and visual effects
- **User Interface**: Controls input, displays stats, and manages code editor
- **Audio Manager**: Handles sound effects for game events

### Data Flow
1. Player submits robot code through the browser interface
2. Server validates and compiles the code into executable functions
3. Game loop executes robot logic in a secure sandbox
4. State updates (positions, health, etc.) are broadcast to all clients
5. Clients render the updated game state and play appropriate feedback

## Getting Started

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/bneidlinger/RobotWars.git
   cd RobotWars
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

### Quick Start Guide

1. **Write Your Robot Code**: Use the in-browser editor to program your robot's behavior
2. **Choose Appearance**: Select your preferred robot type
3. **Enter Your Name**: Identify yourself to other players
4. **Test Your Code**: Use the "Test Code" button to battle against an AI opponent
5. **Ready Up**: Click "Ready Up" when you're prepared to battle other players
6. **Battle!**: Watch your algorithm in action and analyze the results

## Game Mechanics

### The Arena
- The battle arena is a 900×900 grid
- Robots are confined within the boundaries of the arena
- Collisions between robots cause minor damage to both

### Robot Properties
- **Health**: Robots start with 100% health and are destroyed at 0%
- **Position**: X,Y coordinates within the arena
- **Direction**: Facing angle in degrees (0 = East, 90 = North)
- **Speed**: Movement rate in units per second
- **Appearance**: Visual representation and special characteristics

### Battle Flow
1. Each robot executes its code on regular "ticks" (30 times per second)
2. Robots can scan for enemies, change direction, adjust speed, and fire missiles
3. Collisions and hits are detected and damage is applied
4. When a robot is destroyed, a visual explosion occurs
5. The last robot standing wins the match

## Robot API Reference

Your robot code has access to the following API methods:

### Movement and Information
- `robot.drive(direction, speed)`: Set movement direction (degrees) and speed (-5 to 5)
- `robot.getX()`: Get current X coordinate
- `robot.getY()`: Get current Y coordinate
- `robot.getDirection()`: Get current facing direction in degrees
- `robot.damage()`: Get current damage percentage (0-100)

### Scanning and Combat
- `robot.scan(direction, resolution)`: Scan for enemies in a given direction with specified arc width
- `robot.fire(direction, power)`: Fire a missile in the specified direction with power level (1-3)

### Debugging
- `console.log()`: Output debug information to your robot's console

### Example Code

```javascript
// Initialize robot state
if (typeof state.scanDirection === 'undefined') {
    state.scanDirection = 0;
    state.lastDamage = 0;
    console.log('Robot initialized');
}

// Rotate scan direction
state.scanDirection = (state.scanDirection + 10) % 360;

// Scan for enemies
let scanResult = robot.scan(state.scanDirection, 30);

// If enemy detected, fire and move
if (scanResult) {
    console.log(`Enemy detected at distance: ${scanResult.distance}`);
    robot.fire(scanResult.direction, 2);
    robot.drive(scanResult.direction, 3);
} else {
    // Otherwise, patrol
    robot.drive(state.scanDirection, 2);
}

// Evade when damaged
if (robot.damage() > state.lastDamage) {
    state.lastDamage = robot.damage();
    robot.drive((state.scanDirection + 120) % 360, 5);
}
```

## Deployment Guide

The game is currently deployed at: [https://robotwars-c198.onrender.com/](https://robotwars-c198.onrender.com)

### Self-Hosting Options

#### Render
1. Create a new Web Service on Render
2. Connect your GitHub repository
3. Set the Build Command: `npm install`
4. Set the Start Command: `npm start`
5. Set Environment Variable: `PORT=10000` (or your preferred port)

#### Heroku
1. Create a new app on Heroku
2. Connect your GitHub repository or use Heroku CLI:
   ```bash
   heroku create
   git push heroku master
   ```

#### Local Network
To run on your local network:
1. Update the server to listen on `0.0.0.0` instead of `localhost`
2. Configure your router to port-forward to your machine
3. Use a dynamic DNS service if your IP address changes

## Contributing

Contributions to Robot Wars are welcome! Here are some ways you can help:

### Development
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Bug Reports
If you find a bug, please create an issue with:
- Detailed description of the bug
- Steps to reproduce
- Expected behavior
- Screenshots if applicable
- Browser and device information

### Feature Requests
Have ideas for new features? Create an issue with the "enhancement" label!

## Future Roadmap

Planned enhancements for upcoming versions:

### Short-Term Goals
- Improved test bot AI with varied strategies
- Arena power-ups (health packs, speed boosts, etc.)
- Meaningful differences between robot types

### Medium-Term Goals
- Tournament mode with brackets
- Code library for sharing and forking robot AIs
- Replay system for match playback

### Long-Term Vision
- Mobile-friendly interface
- Team battles (2v2, 3v3)
- Custom arena creation tools
- Achievement system

---

*This wiki is maintained by the Robot Wars community. Last updated: April 2025*