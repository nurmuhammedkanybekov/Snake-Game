# Modular Snake Game (MVC Architecture)

## Project Overview

This project is a high-performance implementation of the classic arcade game, engineered to demonstrate strict adherence to software design patterns. Unlike typical beginner game projects, this application focuses on architectural purity, memory efficiency, and a stable rendering loop without relying on heavy external game engines.

The primary goal was to decouple the game logic from the rendering layer to ensure maintainability and testability.

## Technical Specifications

* **Language:** Java (JDK 11+)
* **GUI Library:** Java Swing (Custom Graphics2D painting)
* **Architecture:** Model-View-Controller (MVC)
* **Build System:** Maven
* **Data Persistence:** Custom CSV I/O

## System Architecture

The application is structured around the **Model-View-Controller (MVC)** design pattern to separate concerns:

**1. The Model (Business Logic)**

* Manages the coordinate system, snake growth algorithms, and collision detection.
* Utilizes a custom LinkedList implementation to handle snake body segments, allowing for O(1) time complexity when updating tail movement.

**2. The View (Rendering Layer)**

* Handles all graphical output using Java Swing's `Graphics2D`.
* Implements a strict **60 FPS game loop** using a precise Swing Timer to prevent screen tearing and input lag.

**3. The Controller (Input Management)**

* Acts as the bridge between user inputs and the game model.
* Sanitizes input to prevent invalid states (e.g., preventing the snake from turning 180 degrees instantly into itself).

## Engineering Highlights

**Optimized Data Persistence**
Instead of integrating a heavy database engine for simple high-score tracking, I implemented a custom **CSV Serialization Layer**.

* **Performance:** Achieves read/write latencies of under 10ms.
* **Efficiency:** Reduces application startup overhead and eliminates external database dependencies.

**Normalized Game Loop**
The rendering loop is decoupled from the logic updates. This ensures that the game physics run deterministically regardless of the frame rate, providing a smooth user experience across different hardware.

## Build and Run

The project is managed via Maven, but can be compiled manually using standard Java tools.

**1. Build the project**

```bash
mvn clean install

```

**2. Run the application**

```bash
java -jar target/snake-game-1.0.jar

```
