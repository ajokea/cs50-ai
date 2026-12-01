# CS50 AI Projects

A collection of AI projects completed as part of Harvard's CS50 Introduction to Artificial Intelligence with Python course. These projects explore search algorithms, game theory, propositional logic, and knowledge representation.

## Tic-Tac-Toe AI

An AI-powered Tic-Tac-Toe game featuring an opponent that uses the minimax algorithm with alpha-beta pruning to determine optimal moves.

### Features

- Play Tic-Tac-Toe against an AI opponent.
- AI evaluates possible game states to select optimal moves.
- Minimax algorithm explores possible moves and their outcomes.
- Alpha-beta pruning skips branches that cannot affect the final decision, reducing unnecessary computation.

### How It Works

The AI uses the minimax algorithm to evaluate possible game states and select the move that leads to the best possible outcome.

Alpha-beta pruning improves the search process by eliminating branches that cannot influence the final decision. This reduces the number of states the algorithm needs to evaluate while preserving the optimal result.

The implementation includes:

- Game-state management and transitions.
- Detection of terminal states, including wins, losses, and draws.
- Utility evaluation of completed game states.
- Minimax-based decision-making.
- Alpha-beta pruning to improve search efficiency.

### Technologies and Concepts

- Python
- Minimax algorithm
- Alpha-beta pruning
- Game theory
- Adversarial search

### Getting Started

#### Prerequisites

- Python 3
- pip

#### Installation

Clone the repository:

```bash
git clone https://github.com/ajokea/cs50-ai.git
cd cs50-ai/tictactoe
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

#### Run the Game

```bash
python runner.py
```

### Project Scope

The CS50 assignment provided the game framework and graphical interface. My contribution focused on implementing the game logic and AI decision-making, including the minimax algorithm and alpha-beta pruning.

### Key Concepts

- Adversarial search
- Recursive algorithms
- Game-state evaluation
- Search optimization

---

## Minesweeper AI

An AI agent that plays Minesweeper by representing game knowledge as logical statements and using inference to identify safe cells and mines.

### Features

- Represents game knowledge using logical statements.
- Identifies safe cells and mines through logical inference.
- Updates its knowledge base as new information is revealed.
- Uses subset inference to derive additional information from existing statements.
- Selects known safe moves when available and makes a random move when no safe move is known.

### How It Works

The AI maintains a knowledge base containing information about the board and the cells that have been revealed.

When a cell is revealed, the AI records the move and uses the neighboring cells and their mine counts to construct logical statements. It then updates its knowledge base and applies inference rules to identify additional safe cells and mines.

The implementation includes:

- Tracking previously made moves.
- Maintaining sets of known mines and safe cells.
- Representing unknown neighboring cells and mine counts as logical statements.
- Updating and simplifying statements as new information becomes available.
- Applying subset inference to derive new statements.
- Selecting a known safe move or falling back to a random move.

### Technologies and Concepts

- Python
- Sets and data structures
- Propositional logic
- Knowledge representation
- Logical inference
- Subset inference

### Getting Started

#### Prerequisites

- Python 3
- pip

#### Installation

Clone the repository:

```bash
git clone https://github.com/ajokea/cs50-ai.git
cd cs50-ai/minesweeper
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

#### Run the Game

```bash
python runner.py
```

### How to Play

- **Reveal a cell:** Left-click a cell.
- **Flag a cell:** Right-click a cell.
- **AI Move:** Allow the AI to select and reveal a move.
- **Reset:** Start a new game.

### Project Scope

The CS50 assignment provided the Minesweeper game environment, interface, and underlying game mechanics. My contribution focused on implementing the AI agent, including its knowledge representation, logical inference, and move-selection strategies.

### Key Concepts

- Knowledge representation
- Propositional logic
- Logical inference
- Constraint-based reasoning
- Set operations