# Minesweeper AI

A Python implementation of the classic Minesweeper game with a built-in AI agent.  
The project combines game logic, a Pygame graphical interface, and an inference-based AI that plays Minesweeper by reasoning about safe moves and mines.

## Overview
- Full implementation of Minesweeper rules (grid, mines, nearby counts, win/loss detection).  
- Graphical interface built with **Pygame**, including user play and AI move options.  
- AI agent uses **propositional logic inference** to deduce safe moves and identify mines.  
- Knowledge base updates dynamically with each move, supporting inference of new facts.  
- User can play manually, let the AI make safe/random moves, or mix both.

## Usage

### Windows
```
py runner.py
```

### macOS/Linux
```
python3 runner.py
```

## Example Session
- Start the game: a Minesweeper board appears with instructions.  
- Left-click cells to reveal them.  
- Right-click to flag potential mines.  
- Use the **AI Move** button to let the AI make a move:
  - If a safe move is inferred, it will be chosen.  
  - Otherwise, the AI falls back to a random valid move.  
- Use the **Reset** button to restart the game.  
- Win by flagging all mines correctly, or lose if a mine is revealed.

## Project Structure
```
minesweeper.py   # Core game logic, Sentence class, and AI agent
runner.py        # Pygame interface for interactive play
assets/          # Fonts and images (flags, mines)
```

## Dependencies
- Python 3.8+  
- pygame  

Install requirements with:
```
pip install pygame
```
