# Battleship Game (Java)

A classic console Battleship game implemented in Java. Place your fleet, take shots, and sink all enemy ships to win.

- Java 11+
- Maven

## Features
- Player vs. computer gameplay on grid-based boards
- Random ship placement with collision/overlap rules
- Hit/miss feedback and win detection
- Simple, readable code organized by responsibilities

## Quick Start
1. Clone the repo
   - `git clone https://github.com/divyapatil711/Battleship-game`
   - `cd Battleship-game`
2. Build
   - `mvn -q clean compile`
3. Run
   - From an IDE: run `org.example.Main`
   - Or package a jar: `mvn -q package` then run the built jar under `target/`

## Screenshot
![Battleship](img/battle_ship.png)

## Project Structure
- `src/main/java/org/example/Main.java` — entry point
- `src/main/java/org/example/BattleshipGame.java` — core game loop
- `src/main/java/org/example/Grid.java` — board representation
- `src/main/java/org/example/GridElement.java` — cell state

## License
This project is for learning and demonstration purposes.
