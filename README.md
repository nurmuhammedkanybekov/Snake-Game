# Modular Snake Game

![Java](https://img.shields.io/badge/Language-Java-orange.svg)
![Swing](https://img.shields.io/badge/GUI-Swing-red.svg)
![Architecture](https://img.shields.io/badge/Pattern-MVC-blue.svg)

> **Overview:** A high-performance arcade game engineered in Java. Unlike typical beginner projects, this implementation focuses on architectural purity (MVC), memory efficiency, and a stable 60 FPS rendering loop.

## 🛠 Tech Stack
* **Language:** Java 11+
* **GUI Framework:** Java Swing (Custom Graphics2D painting)
* **Build Tool:** Maven
* **Architecture:** Model-View-Controller (MVC)

## 🏗 System Architecture
The project decouples game logic from rendering to ensure maintainability and testability.

### 1. The Model (Logic Layer)
* Manages the coordinate system, snake growth algorithm, and collision detection.
* **Key Feature:** Uses a custom `LinkedList` implementation for O(1) tail movement updates.

### 2. The View (Rendering Layer)
* Handles `Graphics2D` drawing.
* **Performance:** Implements a strict **60 FPS game loop** using `Timer` to prevent screen tearing and input lag.

### 3. The Controller (Input Layer)
* Listens for keyboard inputs and updates the Model state.
* Prevents "suicide moves" (e.g., trying to turn 180 degrees instantly).

## 🚀 Performance & Data
* **Data Storage:** Instead of a heavy database, a custom **CSV Serialization Layer** was written to handle high scores.
* **Latency:** Achieves **<10ms read/write times** for game state persistence.

## 🎮 How to Run

### Prerequisites
* Java JDK 11 or higher.
* Maven (optional, can run via standard Java command).

### Build & Run
```bash
# Compile the project
javac -d bin src/main/java/com/snake/*.java

# Run the game
java -cp bin com.snake.Main
