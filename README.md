🐍 Snake Game – Python (OOP with Inheritance)

## 📌 Project Overview

This is a classic **Snake Game** built using **Python** and the built-in `turtle` graphics module.
The project follows **Object-Oriented Programming (OOP)** principles and uses **Inheritance** to organize the game components effectively.

The game includes:

* Snake movement
* Food generation
* Score tracking
* Collision detection
* Game over condition


## 🏗️ Project Structure

```
Snake-Game/
│
├── main.py
├── snake.py
├── food.py
├── scoreboard.py
└── README.md
```

### 📄 File Descriptions

#### 1️⃣ `main.py`

* Entry point of the game.
* Sets up the screen.
* Controls game loop.
* Handles collision detection (wall & tail).
* Connects all classes together.

#### 2️⃣ `snake.py`

* Contains the `Snake` class.
* Manages:

  * Snake creation
  * Movement
  * Direction control
  * Extending snake body
* Implements core game mechanics.

#### 3️⃣ `food.py`

* Contains the `Food` class.
* Inherits from `Turtle`.
* Randomly generates food positions.
* Detects collision with snake.

#### 4️⃣ `scoreboard.py`

* Contains the `Scoreboard` class.
* Inherits from `Turtle`.
* Tracks and updates score.
* Displays "Game Over" message.

---

## 🧠 OOP Concepts Used

* ✔ Classes and Objects
* ✔ Inheritance (`Food` and `Scoreboard` inherit from `Turtle`)


## 🎮 How to Play

* Use **Arrow Keys** to move the snake:

  * ⬆ Up
  * ⬇ Down
  * ⬅ Left
  * ➡ Right
* Eat the food to increase your score.
* Avoid:

  * Hitting the wall
  * Colliding with your own tail

Game ends when collision occurs.

```

#  Run the Game

Open terminal inside project folder and run
python main.py

