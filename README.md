# 🎮 Tic Tac Toe — JavaFX Desktop Game

A sleek, interactive **Tic Tac Toe** desktop application built with **Java 22** and **JavaFX 22**, featuring a Human vs. AI game mode with a dark-themed UI and round tracking.

---

## 📸 Preview

| Game Board | Winner Announced |
|---|---|
| Black background with yellow-bordered 3×3 grid | Color-coded result label (green = You win!, blue = AI wins!, red = Draw!) |

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Architecture Overview](#-architecture-overview)
- [Class Descriptions](#-class-descriptions)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [How to Play](#-how-to-play)
- [Game Logic](#-game-logic)
- [Running Tests](#-running-tests)
- [Build & Package](#-build--package)
- [Known Limitations](#-known-limitations)
- [License](#-license)

---

## ✨ Features

- 🤖 **Human vs. AI** — Play against a computer opponent that picks random legal moves
- 🎯 **Win Detection** — Checks rows, columns, and both diagonals after every move
- 🤝 **Draw Detection** — Detects a full board with no winner and announces a draw
- 🔁 **Round Tracking** — Keeps a running round counter; restart the board without closing the app
- 🚨 **Invalid Move Alert** — Pops an error dialog if you click an already-occupied cell
- 🎨 **Dark Themed UI** — Black background, yellow borders, color-coded pieces (green X / blue O)
- 🖥️ **Fixed Window Size** — Non-resizable 494 × 504 px window for a consistent look

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| Java | 22 | Core language |
| JavaFX | 22.0.1 | UI framework (controls + FXML) |
| JavaFX FXML | 22.0.1 | Declarative UI layout |
| Lombok | 1.18.34 | Boilerplate reduction (`@Getter`) |
| JUnit Jupiter | 5.10.2 | Unit testing |
| Maven | 3.x | Build & dependency management |
| JavaFX Maven Plugin | 0.0.8 | Run/package JavaFX apps via Maven |

---

## 📁 Project Structure

```
tictactoe-game/
├── pom.xml                                   # Maven build configuration
├── mvnw / mvnw.cmd                           # Maven wrapper scripts
├── src/
│   └── main/
│       ├── java/
│       │   ├── module-info.java              # Java module descriptor
│       │   └── com/assignment/tictactoe/service/
│       │       ├── Main.java                 # Application entry point (JavaFX)
│       │       ├── Board.java                # Board interface (contract)
│       │       ├── BoardImpl.java            # Board implementation + UI logic
│       │       ├── BoardController.java      # FXML controller (event handling)
│       │       ├── BoardUI.java              # UI update interface
│       │       ├── Player.java               # Abstract Player base class
│       │       ├── HumanPlayer.java          # Human player (places X)
│       │       ├── AiPlayer.java             # AI player (places O, random moves)
│       │       ├── Piece.java                # Enum: X | O | EMPTY
│       │       └── Winner.java               # Winner data holder (piece + coords)
│       └── resources/
│           └── view/
│               └── tictactoe.fxml            # JavaFX UI layout
└── target/                                   # Compiled output (generated)
```

---

## 🏛️ Architecture Overview

The project follows a clean **MVC-like layered architecture**:

```
┌──────────────────────────────────────────────────┐
│                   VIEW LAYER                     │
│          tictactoe.fxml (JavaFX FXML)            │
└─────────────────────┬────────────────────────────┘
                      │ FXML binding
┌─────────────────────▼────────────────────────────┐
│               CONTROLLER LAYER                   │
│         BoardController.java                     │
│   - Handles button click events                  │
│   - Manages turn flow (human → AI → human…)      │
│   - Updates UI labels (winner, round)            │
└──────┬───────────────────────┬───────────────────┘
       │                       │
┌──────▼──────┐       ┌────────▼────────┐
│ HumanPlayer │       │   AiPlayer      │
│  (Piece.X)  │       │  (Piece.O)      │
└──────┬──────┘       └────────┬────────┘
       │  extends              │ extends
       └───────────┬───────────┘
                   │
┌──────────────────▼────────────────────────────────┐
│                  DOMAIN LAYER                     │
│  Player (abstract) → move(row, col)               │
│  Board (interface) → updateMove, checkWinner…     │
│  BoardImpl         → 3×3 Piece[][] state machine  │
│  Winner            → winning piece + cell coords  │
│  Piece (enum)      → X | O | EMPTY                │
└───────────────────────────────────────────────────┘
```

---

## 📖 Class Descriptions

### `Main.java`
The JavaFX application entry point. Loads `tictactoe.fxml`, creates the `Scene`, sets the stage title to **"Tic Tac Toe"**, makes the window non-resizable, and shows it.

---

### `Board.java` _(Interface)_
Defines the contract for any board implementation:

| Method | Description |
|---|---|
| `getBoardUI()` | Returns the associated `BoardUI` instance |
| `initializeBoard()` | Resets the 3×3 grid to all `EMPTY` |
| `isLegalMove(row, col)` | Returns `true` if the cell is in-bounds and `EMPTY` |
| `updateMove(row, col, piece)` | Places a `Piece` on the board if the move is legal |
| `checkWinner()` | Returns a `Winner` object or `null` |
| `printBoard()` | Prints the current board state to stdout |

---

### `BoardImpl.java`
Implements both `Board` and `BoardUI`. Holds the canonical `Piece[3][3]` game state and contains:

- **`checkRowWin()`** — scans all 3 rows for 3-in-a-row
- **`checkColWin()`** — scans all 3 columns for 3-in-a-column
- **`checkDiagonalWin()`** — checks both diagonals (top-left→bottom-right, top-right→bottom-left)
- **`notifyWinner()`** — calls `checkWinner()` and `isBoardFull()`, then updates the UI label via `Platform.runLater()`
- **`isBoardFull()`** — returns `true` when no `EMPTY` cell remains
- **`buttonSetDisable()`** — disables all 9 grid buttons when the game ends

---

### `BoardController.java`
The FXML controller wired to `tictactoe.fxml`. Key responsibilities:

- **Turn management** — `isHumanTurn` boolean toggles after each valid move
- **`currentButtonClick(button, row, col)`** — validates the move, places the human piece, triggers AI move
- **`aiMove()`** — delegates to `AiPlayer.move()` then calls `notifyWinner()`
- **`setBtnRestart()`** — shows a confirmation dialog, increments round counter, resets board & buttons
- **`setLabelWinner(winner)`** — sets `lblWin` text and applies color (green / blue / red)
- **`getButtonAt(row, col)`** — maps grid coordinates to FXML button references

---

### `BoardUI.java` _(Interface)_
Contract for UI update callbacks:

| Method | Description |
|---|---|
| `update(col, row, isHuman)` | Signals a cell update to the UI |
| `notifyWinner()` | Triggers winner/draw UI notification |

---

### `Player.java` _(Abstract Class)_
Base class for all players. Holds a reference to the `Board` and declares:
- `move(row, col)` — overridden by subclasses
- `getPiece()` — abstract; returns the player's `Piece`

---

### `HumanPlayer.java`
- Piece: **X** (displayed in green `#90EE90`)
- `move(row, col)` calls `board.updateMove(row, col, Piece.X)`

---

### `AiPlayer.java`
- Piece: **O** (displayed in blue `#6e91ea`)
- `move(row, col)` generates random `(row, col)` until `isLegalMove()` returns `true`, then places `Piece.O` on that cell and updates the corresponding button's text and style

> **Note:** A commented-out Minimax algorithm exists in `AiPlayer.java` — it is ready to be enabled for unbeatable AI logic.

---

### `Piece.java` _(Enum)_
```java
public enum Piece { X, O, EMPTY }
```

---

### `Winner.java`
Data class annotated with Lombok `@Getter`. Stores:
- `winningPiece` — the `Piece` that won
- `col1, row1, col2, row2, col3, row3` — coordinates of the three winning cells

---

## ✅ Prerequisites

Ensure the following are installed before running the project:

| Requirement | Version | Notes |
|---|---|---|
| JDK | **22+** | `java -version` to verify |
| Apache Maven | **3.6+** | `mvn -version` to verify |
| JavaFX SDK | bundled via Maven | Pulled automatically by `pom.xml` |

> ⚠️ If you run from an IDE (IntelliJ IDEA), make sure the JavaFX SDK VM options are **not** required manually — the Maven plugin handles this automatically.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/tictactoe-game.git
cd tictactoe-game
```

### 2. Build the Project

```bash
mvn clean compile
```

### 3. Run the Application

```bash
mvn clean javafx:run
```

The Tic Tac Toe window will launch automatically.

---

### Running via IntelliJ IDEA

1. Open the project folder in **IntelliJ IDEA**.
2. Let Maven import the `pom.xml` dependencies.
3. Right-click `Main.java` → **Run 'Main'**, **or** use the Maven tool window to run:
   ```
   Plugins → javafx → javafx:run
   ```

---

## 🕹️ How to Play

1. **Launch** the app using `mvn clean javafx:run`.
2. You are **Player X** (green). Click any empty cell to place your mark.
3. The **AI** (Player O, blue) immediately responds with a random legal move.
4. Play continues until:
   - A player gets **three in a row** (row, column, or diagonal) → winner announced
   - The board is **full with no winner** → Draw announced
5. Click **Restart** to start a new round (round counter increments).

### Color Key

| Color | Meaning |
|---|---|
| 🟢 Green (`#90EE90`) | Your piece (X) |
| 🔵 Blue (`#6e91ea`) | AI piece (O) |
| 🟡 Yellow border | Active / Winning cell highlight |
| 🟢 Green label | "You win!" |
| 🔵 Blue label | "Ai win!" |
| 🔴 Red label | "Draw!!!" |

---

## 🧠 Game Logic

### Win Detection (BoardImpl)

Every time a move is made, `checkWinner()` performs three checks:

```
checkColWin()       → pieces[0][i] == pieces[1][i] == pieces[2][i]
checkRowWin()       → pieces[i][0] == pieces[i][1] == pieces[i][2]
checkDiagonalWin()  → (0,0)-(1,1)-(2,2)  OR  (0,2)-(1,1)-(2,0)
```

If any check finds matching non-EMPTY pieces, a `Winner` object is returned with the winning piece and the three cell coordinates.

### Turn Flow

```
Human clicks cell
        │
        ▼
isLegalMove(row, col)?
    │ NO  → showInvalidMoveAlert()
    │ YES
        ▼
HumanPlayer.move(row, col)   →   board[row][col] = X
        │
        ▼
notifyWinner()   →  Winner? → announce & disable board
        │ No winner
        ▼
isBoardFull()? → Yes → Draw, disable board
        │ No
        ▼
AiPlayer.move(-1, -1)  →  random(row, col) until legal
        │
        ▼
notifyWinner()   →  Winner? → announce & disable board
        │ No
        ▼
isHumanTurn = true   (next human turn)
```

### AI Strategy

Currently uses a **random strategy**:
```java
do {
    row = random.nextInt(3);
    col = random.nextInt(3);
} while (!board.isLegalMove(row, col));
```

A **Minimax algorithm** is already stubbed out (commented) in `AiPlayer.java` and can be activated to make the AI unbeatable.

---

## 🧪 Running Tests

```bash
mvn test
```

Tests use **JUnit Jupiter 5.10.2**. Test sources should be placed in:
```
src/test/java/com/assignment/tictactoe/service/
```

---

## 📦 Build & Package

### Compile Only

```bash
mvn clean compile
```

### Package as JAR

```bash
mvn clean package
```

The JAR will be output to `target/tictactoe-1.0-SNAPSHOT.jar`.

### Create a Native Image (jlink)

The JavaFX Maven Plugin is pre-configured for `jlink`:

```bash
mvn clean javafx:jlink
```

This creates a self-contained runtime image in `target/app/` that can be distributed without requiring a JDK on the target machine.

---

## ⚠️ Known Limitations

| Limitation | Detail |
|---|---|
| AI is random | No strategic intelligence — the Minimax implementation is commented out |
| No score tracking | Win/loss counts are not persisted across restarts |
| Single game mode | Human vs. AI only; Human vs. Human is not implemented |
| Fixed window | The 494×504 px window is non-resizable |
| No animations | No winning line highlight or cell animation on win |

---

## 🗺️ Roadmap / Future Improvements

- [ ] Activate Minimax AI for unbeatable difficulty
- [ ] Add Human vs. Human mode
- [ ] Add difficulty levels (Easy / Medium / Hard)
- [ ] Persist win/loss/draw score across rounds
- [ ] Animate the winning line
- [ ] Add sound effects
- [ ] Add a settings screen (player names, piece colors)

---

## 📜 License

This project is developed as an **academic assignment** for IJSE (Institute of Java & Software Engineering).

```
© 2024 — All rights reserved.
```

---

<p align="center">Made with ☕ Java & JavaFX</p>
