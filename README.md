# 🐍 Day 23 - Python Bootcamp Project  

Welcome to my **Day 23 project** of the 100 Days of Python Bootcamp 🎉  
Today, I built a **Turtle Crossing Game** 🐢🚗.  

The player controls a turtle 🐢 that must cross the road while avoiding oncoming cars 🚙. Each time the turtle reaches the finish line 🏁, the level increases, cars move faster, and the challenge becomes harder 💪.

---

## 📂 Project Structure  

The code is organized into **4 files** for better readability and modularity:

### 1️⃣ `main.py`  
🖥️ This is the **entry point** of the game.  
- Sets up the screen and game loop 🔄  
- Listens for player input (⬆️ Arrow key to move)  
- Handles collision detection 🚧  
- Detects when the player reaches the finish line 🏁  
- Updates level and game state  

### 2️⃣ `player.py`  
🐢 Defines the **Player (Turtle)** class.  
- Starts at the bottom of the screen ⬇️  
- Moves up when pressing the `Up` arrow ⬆️  
- Resets to starting position when reaching the finish line  

### 3️⃣ `car_manager.py`  
🚗 Manages the **Car objects**.  
- Randomly generates cars of different colors 🎨  
- Moves cars across the screen from right ➡️ to left ⬅️  
- Increases speed with each new level ⚡  

### 4️⃣ `scoreboard.py`  
📊 Manages the **Scoreboard**.  
- Displays current level 📈  
- Updates when the player levels up  
- Shows **GAME OVER** ❌ when the turtle collides with a car  

---

## 🎮 How to Play  

1. Run `main.py` ▶️  
2. Use the **Up Arrow Key (⬆️)** to move the turtle.  
3. Avoid getting hit by cars 🚙❌  
4. Reach the finish line 🏁 to level up 🔼  
5. Keep going until you crash 😅  

---

## 🛠️ Tech & Concepts Used  

- **Python `turtle` module** 🐢 for graphics  
- **OOP (Object-Oriented Programming)** 💻  
- **Collision Detection** 🔍  
- **Game Loop & Event Handling** 🔄  
- **Randomization** 🎲 for car spawning  

---

