# 🎮 ORB ESCAPE — 3D Sliding Puzzle Game

### Think Strategically. Slide Precisely. Escape Successfully.

ORB ESCAPE is an interactive browser-based sliding-block puzzle game that combines algorithmic problem-solving, strategic gameplay, intelligent hints, and engaging visual effects.

Players must strategically move obstacles across a puzzle board to guide a glowing blue orb toward the green exit while staying within the move limit.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Algorithms](https://img.shields.io/badge/Algorithms-Puzzle_Solving-8A2BE2?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

<p align="center">
  🧩 Puzzle Solving &nbsp;•&nbsp; 🧠 Search Algorithms &nbsp;•&nbsp; 🎮 Interactive Gameplay &nbsp;•&nbsp; ✨ Visual Effects
</p>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Project Highlights](#-project-highlights)
- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Technical Skills Demonstrated](#-technical-skills-demonstrated)
- [Project Architecture](#-project-architecture)
- [Available Levels](#-available-levels)
- [Gameplay Instructions](#-gameplay-instructions)
- [Game Controls](#-game-controls)
- [Scoring System](#-scoring-system)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Testing and Validation](#-testing-and-validation)
- [Future Enhancements](#-future-enhancements)
- [Developer](#-developer)

---

## 🎮 About the Project

**ORB ESCAPE** is a browser-based sliding-block puzzle game that challenges players to guide a glowing blue orb toward a green exit by strategically moving obstacles across a 3D-style puzzle board.

The project combines:

- Python-based puzzle-solving functionality.
- JavaScript-powered gameplay interactions.
- HTML and CSS-based game interface.
- Search-based problem-solving logic.
- Intelligent hints and game-state tracking.
- Interactive visual effects and animations.

Players must analyze the board, understand movement constraints, plan their strategies, and reach the exit without exceeding the move limit.

### 🎯 Project Objectives

- Develop an interactive puzzle game.
- Apply algorithmic thinking to puzzle-solving problems.
- Implement search-based solution logic.
- Connect puzzle-solving functionality with gameplay hints.
- Create an engaging browser-based gaming experience.
- Demonstrate practical Python and JavaScript development skills.

---

## 🎯 Project Highlights

| Feature | Description |
|---|---|
| 🧩 Puzzle Solving | Explores puzzle states to find solutions. |
| 🧠 Optimal Solution Analysis | Determines minimum-move solutions for supported configurations. |
| 💡 Intelligent Hints | Recommends moves to help players progress. |
| 🎮 Interactive Gameplay | Move blocks along their designated paths. |
| 🗺️ Multiple Levels | Play puzzles with different layouts and difficulty levels. |
| ↩️ Undo and Restart | Reverse moves and restart puzzles. |
| ⏱️ Game-State Tracking | Track moves, elapsed time, and progress. |
| 📊 Dynamic Scoring | Evaluate gameplay performance. |
| ⭐ Star Ratings | Assess puzzle-solving performance. |
| 🏆 Leaderboard | Compare scores, where supported. |
| ✨ Visual Effects | Glowing elements, animated creatures, fireflies, and orb escape animations. |

---

## ✨ Features

### 🧩 1. Puzzle-Solving System

The Python-side puzzle-solving functionality explores possible moves to find a path toward the goal state.

Key capabilities include:

- Search-based puzzle solving.
- Exploration of valid puzzle states.
- Puzzle solvability verification.
- Minimum-move solution analysis.
- Move evaluation and constraint checking.

*The exact search algorithm should be identified from the implementation before being documented by name.*

### 💡 2. Intelligent Hint System

The hint system connects puzzle-solving logic with the player's gameplay experience.

- Get a recommended next move.
- Access a possible solution path.
- Receive guidance when stuck.
- Continue solving without immediately restarting the level.

### 🎮 3. Interactive Gameplay

Players can:

- Select available puzzle levels.
- Move blocks along permitted paths.
- Monitor gameplay progress.
- Undo previous moves.
- Restart the current puzzle.
- Request hints.
- Work toward the exit within the move limit.

### 🏆 4. Performance and Scoring

The game includes performance-oriented mechanics designed to encourage efficient puzzle-solving.

- Move tracking.
- Remaining move allowance.
- Hint usage tracking.
- Score calculation.
- Star-based performance evaluation.
- Leaderboard functionality, where supported.

### ✨ 5. Visual Experience

ORB ESCAPE combines puzzle mechanics with a visually engaging environment.

- Glowing blue orb.
- Tilted puzzle board.
- Sliding blocks and predefined grooves.
- Green exit gate.
- Animated visual effects.
- Glowing fireflies and animated creatures.
- Orb escape animation.

---

## 🛠️ Technologies Used

### Frontend

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

| Technology | Purpose |
|---|---|
| HTML5 | Structures the game interface |
| CSS3 | Styles the board and visual elements |
| JavaScript | Handles gameplay interactions and interface updates |

### Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

| Technology | Purpose |
|---|---|
| Python | Server-side functionality and puzzle-solving logic |
| Puzzle Logic | Solution search, validation, and hint generation |

### Development Tools

- Visual Studio Code
- Git
- GitHub

*Additional frameworks, libraries, and rendering technologies should only be listed after verifying the project dependencies.*

---

## 🧠 Technical Skills Demonstrated

### 1. Data Structures and Algorithms

- Search-based problem-solving.
- Puzzle-state representation.
- State-space exploration.
- Valid-move evaluation.
- Goal-state detection.
- Minimum-move solution analysis.

### 2. Python Programming

- Server-side application logic.
- Puzzle-solving functionality.
- Puzzle validation.
- Hint generation.
- Backend integration.

### 3. JavaScript Development

- User interaction handling.
- Browser-based gameplay.
- Block movement and controls.
- Game-state updates.
- Visual feedback.

### 4. Game Logic

- Move-limit management.
- Score calculation.
- Hint penalties.
- Performance evaluation.
- Puzzle progression.

### 5. Software Development

- Frontend and backend integration.
- Testing and verification.
- Debugging.
- Modular code organization.
- Git and GitHub version control.

---

## 🏗️ Project Architecture

ORB ESCAPE separates the browser-based gameplay experience from the Python-side puzzle-solving functionality.

```text
                    👤 PLAYER
                       |
                       v
              🌐 BROWSER INTERFACE
                       |
             +---------+---------+
             |                   |
             v                   v
        🎮 CONTROLS          ✨ VISUALS
             |
             v
          GAME STATE
             |
             v
        ⚙️ PYTHON SERVER
             |
             v
         🧩 PUZZLE LOGIC
             |
       +-----+------+
       |            |
       v            v
    🧠 SOLVER    ✅ VALIDATION
       |
       v
   💡 HINT / SOLUTION
       |
       v
   📊 GAME FEEDBACK
```

*This is a conceptual architecture diagram. Confirm the actual request flow and component responsibilities against the source code.*

---

## 🗺️ Available Levels

ORB ESCAPE documents three puzzle levels.

| Level | Name | Blocks | Optimal Moves | Move Limit |
|---|---|---:|---:|---:|
| 1 | Garden Gate | 7 | 9 | 17 |
| 2 | Crystal Maze | 13 | 18 | 31 |
| 3 | Midnight Vault | 10 | 19 | 32 |

### Understanding the Levels

- **Blocks:** Number of puzzle blocks in the level.
- **Optimal Moves:** Reported minimum number of moves required to solve the puzzle.
- **Move Limit:** Maximum permitted moves for the challenge.

*Verify these values against the actual puzzle definitions and solver output.*

---

## 🎯 Gameplay Instructions

The objective is simple: **guide the glowing blue orb to the green EXIT gate within the move limit.**

### How to Play

1. Select a puzzle level.
2. Examine the board and identify the obstacles.
3. Move blocks along their designated grooves.
4. Plan your moves to clear a path toward the exit.
5. Use the hint feature when necessary.
6. Reach the exit without exceeding the move limit.
7. Improve your score by solving the puzzle efficiently.

When the orb reaches the exit, the documented completion animation features the orb escaping with visual effects.

---

## 🎮 Game Controls

| Control | Function |
|---|---|
| Drag | Move blocks along permitted paths |
| Undo | Reverse the previous move |
| Hint 💡 | Request guidance for the next move |
| Restart | Reset the current puzzle |
| Pause ⏸️ | Pause gameplay |
| Level Selector | Switch between puzzles |

*Confirm that each listed control is available in the current implementation.*

---

## 📊 Scoring System

The documented scoring formula is:

**Score = (200 × Level) + (40 × Spare Moves) − (60 × Hints Used)**

| Component | Purpose |
|---|---|
| Level | Determines the base score |
| Spare Moves | Rewards efficient puzzle completion |
| Hints Used | Reduces the score when hints are requested |
| Star Rating | Provides an additional performance indicator |

*Verify the exact formula and star-awarding rules against the game's implementation.*

---

## 📂 Project Structure

The following is a conceptual representation of the project files.

```text
ORB-ESCAPE/
│
├── server.py
├── puzzles.py
├── README.md
│
└── static/
    ├── game.js
    ├── style.css
    └── index.html
```

*Update this structure to match the actual repository files.*

---

## 🚀 Installation and Setup

Follow these steps to run ORB ESCAPE locally.

### 1. Prerequisites

Install the following:

- Python 3.x
- A modern web browser
- Git (optional)

### 2. Clone the Repository

```bash
git clone https://github.com/bhanusri-manukonda/orb-escape-3d-puzzle-game.git
```

### 3. Navigate to the Project

```bash
cd orb-escape-3d-puzzle-game
```

### 4. Start the Server

**Windows**

```powershell
python server.py
```

**macOS / Linux**

```bash
python3 server.py
```

Run the command from the directory containing `server.py`.

Install any additional dependencies required by the project if the application reports missing packages.

### 5. Open the Game

Open the local address printed by the server in your browser.

For example, if the server listens on port 8000:

```text
http://localhost:8000
```

*Confirm the actual server port from `server.py` before relying on this address.*

---

## 🧪 Testing and Validation

The available project notes report Python-side verification for:

- Puzzle solvability.
- Minimum-move solution verification.
- Hint generation.
- Solver verification.

### Recommended Manual Tests

| Area | Verification |
|---|---|
| Level Loading | Confirm all levels load correctly |
| Puzzle Movement | Check block movement constraints |
| Solver | Verify generated solutions |
| Hints | Check recommended moves |
| Undo | Confirm previous moves can be reversed |
| Restart | Confirm the puzzle resets correctly |
| Exit Animation | Verify successful completion |
| Scoring | Check score calculations |
| Gameplay | Inspect browser console for errors |

*The statuses above are based on the supplied project description, not an independent test execution.*

---

## 💡 Challenges Addressed

ORB ESCAPE explores several software development challenges:

- Representing sliding-block puzzles as searchable states.
- Finding solutions across possible board configurations.
- Enforcing valid-move constraints.
- Connecting puzzle-solving logic to the hint system.
- Managing gameplay state and move limits.
- Integrating browser interactions with Python functionality.
- Combining game mechanics with visual feedback.

---

## 🔮 Future Enhancements

- [ ] Add more challenging puzzle levels.
- [ ] Document the exact search algorithm and its complexity.
- [ ] Add automated tests for puzzle constraints and edge cases.
- [ ] Improve mouse and touch-based dragging.
- [ ] Optimize the interface for mobile devices.
- [ ] Expand leaderboard functionality.
- [ ] Add solver performance benchmarks.
- [ ] Introduce difficulty-based level recommendations.
- [ ] Deploy a playable version online.
- [ ] Add gameplay screenshots and a demonstration GIF.

---

## 👩‍💻 Developer

### Bhanusri Manukonda

Computer Science and Engineering  
Aspiring Software Developer

[![GitHub](https://img.shields.io/badge/GitHub-bhanusri--manukonda-181717?style=for-the-badge&logo=github)](https://github.com/bhanusri-manukonda)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/bhanusri-manukonda-2a30233b3/)

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-6C63FF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dulcet-semolina-aac8d1.netlify.app/)

---

## 📄 Project Purpose

ORB ESCAPE is a software development project focused on puzzle-solving logic, interactive gameplay, and algorithmic problem-solving.

It demonstrates the practical application of Python programming, JavaScript development, search-based problem-solving, and interactive interface design.

---

<p align="center">
  ⭐ If you find ORB ESCAPE interesting, consider starring the repository!
</p>

<p align="center">
  <strong>🎮 ORB ESCAPE — Think Strategically • Slide Precisely • Escape Successfully 🚀</strong>
</p>
