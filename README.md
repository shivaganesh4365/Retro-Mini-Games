# 🎮 Game Studio

**Play Smarter, Not Longer.**

Game Studio is a browser-based mini-game platform built using **HTML, CSS, and JavaScript**. It combines a collection of interactive games with a built-in **screen-time manager**, allowing users to set a gaming session limit and automatically end the session when the timer expires.

The application provides a clean, responsive interface with navigation between the Home, Timer, and Games sections.

## ✨ Features

* 🎮 Collection of 10 interactive mini-games
* ⏱️ Built-in screen-time/session timer
* ▶️ Start, pause, resume, and reset timer
* ⚡ Quick timer presets
* 📊 Games played, wins, timer sessions, and best reaction statistics
* 🚨 Warning and danger states as the timer approaches zero
* 🔔 Automatic "Time's Up!" notification
* 📱 Responsive design for desktop and mobile screens
* 🎨 Clean and modern user interface
* 🧭 Simple navigation between Home, Timer, and Games

## 🕹️ Available Games

| Game             | Category  | Description                                                |
| ---------------- | --------- | ---------------------------------------------------------- |
| 🔢 Number Quest  | Logic     | Guess the hidden number between 1 and 100                  |
| ⚡ Reaction Blitz | Speed     | Test your reaction speed over multiple rounds              |
| 💡 Word Quiz     | Knowledge | Answer vocabulary, word, and general knowledge questions   |
| ⭕ Tic Tac Toe    | Strategy  | Play X vs O against another player or AI                   |
| 🐍 Snake         | Arcade    | Eat food, grow longer, and avoid collisions                |
| 🧱 Tetris        | Puzzle    | Arrange falling blocks and complete lines                  |
| 🐦 Flappy Bird   | Arcade    | Navigate through obstacles and survive as long as possible |
| 💣 Minesweeper   | Logic     | Find safe squares while avoiding hidden mines              |
| 🏓 Pong          | Arcade    | Classic paddle game against AI or another player           |
| 🚀 Space Shooter | Action    | Shoot enemy waves and survive as long as possible          |

The game launcher defines all ten games and dynamically loads the selected game.

## ⏱️ Screen-Time Manager

The timer allows users to configure:

* Hours
* Minutes
* Seconds
* 10-minute preset
* 15-minute preset
* 30-minute preset
* 1-hour preset
* 2-hour preset

A game can also be selected to launch automatically when the timer starts.

When the timer reaches zero, the current game is closed and a **Time's Up** screen is displayed.

## 📊 Statistics

The Home page displays:

* Games Played
* Wins
* Timer Sessions
* Best Reaction Time

These statistics are updated during the gaming session.

## 🛠️ Technologies Used

* **HTML5** — Page structure and game interfaces
* **CSS3** — Styling, responsive layouts, animations, cards, buttons, and game UI
* **JavaScript** — Game logic, timer functionality, navigation, statistics, and interactions
* **Google Fonts** — DM Sans and DM Mono

## 📱 Responsive Design

The application includes responsive CSS rules for smaller screens. The timer layout changes to a single-column layout, the hero section becomes vertically arranged, and quiz options adapt to a single-column layout on smaller devices.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/game-studio.git
```

### 2. Open the project

Open the HTML file in your browser.

For example:

```text
index.html
```

### 3. Start playing

No backend or installation is required. The project runs directly in a modern web browser.

## 📂 Project Structure

```text
Game-Studio/
│
├── index.html
└── README.md
```

The project can be maintained as a single HTML file containing the page structure, CSS styling, and JavaScript functionality.

## 🎯 Project Objective

The main objective of Game Studio is to create an engaging browser-based gaming experience while encouraging users to manage their gaming time through a built-in session timer.

> **Play smarter, not longer. 🎮⏱️**

## 🔮 Future Improvements

Possible future enhancements include:

* 💾 Save statistics using Local Storage
* 🏆 Global/high-score leaderboard
* 🔊 Sound effects and background music
* 🌙 Dark mode
* 👤 User profiles
* 📈 Detailed game performance history
* 🏅 Achievements and badges
* 🌐 Online multiplayer functionality
* 📲 Progressive Web App (PWA) support



Built as a front-end web development project using HTML, CSS, and JavaScript.
