# JGuesser – City Guessing Game (Java)

## Overview

JGuesser is an interactive Java-based game where players must identify a hidden city from an image progressively revealed on screen.

The player can remove panels to uncover parts of the image, but doing so reduces the final score. The game also incorporates time pressure, encouraging quick and accurate guesses.

This project focuses on object-oriented design, graphical user interfaces, and interactive game logic.

---

## Gameplay

* A city image is initially covered by multiple panels
* The player must guess the city based on the visible parts
* The player can:

  * Remove panels to reveal more of the image (reduces score)
  * Guess the city at any time
* The final score depends on:

  * Number of panels removed
  * Time taken to answer

---

## Game Modes

* **Easy Mode**

  * Fewer panels covering the image
  * More visual information available

* **Hard Mode**

  * More panels
  * Higher difficulty
  * Greater scoring potential

---

## Features

* Image-based guessing system
* Panel reveal mechanics
* Time-based scoring system
* Two difficulty levels (Easy / Hard)
* Sound effects for game feedback
* Graphical interface using Java

---

## Project Structure

```bash
src/
├── JGuesser.java          → main game logic
├── Window.java            → main application window
├── MenuPanel.java         → main menu screen
├── WelcomePanel.java      → initial screen
├── EasyCityPanel.java     → gameplay (easy mode)
├── HardCityPanel.java     → gameplay (hard mode)
├── EndPanel.java          → end game screen
├── ThankYouForPlaying.java→ closing screen
```

Additional resources:

```bash
recursos/                  → images and assets
easy.png / hard.png        → UI images
guessthecity.png           → gameplay assets
gameover.png               → end screen
```

---

## Architecture

The project follows Object-Oriented Programming (OOP) principles:

* **Separation of concerns**: UI panels and game logic are organized into different classes
* **Modularity**: Each screen is implemented as an independent panel
* **Reusability**: Components such as panels and game flow are reusable
* **Encapsulation**: Game state is managed within specific classes

---

## Technologies

* Java
* Java Swing (GUI)
* Object-Oriented Programming (OOP)
* Java Sound API (for audio effects)

---

## How to Run

1. Compile the project:

```bash
javac src/*.java
```

2. Run the main class:

```bash
java src.JGuesser
```

*(Make sure resource files are correctly located if required)*

---

## Key Concepts Demonstrated

* Object-Oriented Design (OOP)
* GUI development in Java
* Event-driven programming
* Game state management
* User interaction handling

---

## Possible Improvements

* Add more cities and images
* Implement a leaderboard system
* Improve UI design and animations
* Add difficulty scaling
* Optimize scoring system

---

## Author

Hugo Raggini Paternain
