# Alexander: Chess Engine Overview

## What is Alexander?

Alexander is a free UCI chess engine derived from the Stockfish family of chess engines. Unlike modern neural network implementations, which are often impenetrable even for Grandmasters, Alexander uses a classic evaluation function to provide transparent and understandable gameplay. Its ultimate goal is to act as an "Expert Mentor" that explains its reasoning, rather than an "Inscrutable Oracle" that only pronounces final verdicts.

## 🧠 Philosophy: The "Glass Box" Approach

The technological triumph of neural network (NNUE) engines ushered in the "black box era" of chess analysis. While these engines are immensely powerful, their pattern-recognition approach is inherently opaque to human users.

Alexander deliberately adopts a different philosophy:

- **Transparent Architecture**: Alexander's evaluation function is designed as a "glass box."
- **Human Logic**: Its decision-making process relies on a linear combination of explicit, classic chess principles (like mobility, king safety, and pawn structure) rather than abstract machine-learned patterns.
- **Explainable AI (XAI)**: It aims to bridge the "pedagogical debt" by helping players understand the _why_ behind a move, transforming artificial intelligence into a true collaborative mentor.

## 🔍 Core Features

### 1\. The Evaluation Trace (eval command)

Alexander's true innovation lies in making its classic evaluation function fully accessible to the user.

- Through a sophisticated evaluation trace accessible via the eval command, it offers a revolutionary "thinking system".
- Instead of just providing a single number (e.g., +0.75), it breaks down the score into specific categories: Material, Mobility, King's Safety, Pawn Structure, and Positional Factors.
- This system allows players to interact with the engine dialectically, understanding exactly why a position is favorable.

### 2\. Handicap Mode & Simulate Human Blunders (Release 4.1)

Alexander introduces a realistic handicap mode tailored for training. Version 4.1 enhances this with a groundbreaking "Simulate Human Blunders" feature.

- **Dynamic Error Simulation**: The engine introduces natural and unpredictable mistakes, adjusting their frequency and severity based on the complexity of the position.
- **Adaptive Elo Levels**: The playstyle dynamically adapts to the user's skill level: Beginner (< 2000 Elo), Intermediate (2000-2199 Elo), Advanced (2200-2399 Elo), and Expert (≥ 2400 Elo).
- **Handicapped Depth**: The calculation depth is realistically modulated based on the Elo level to simulate human calculation limits.

### 3\. Avatar Player

Alexander can act as a player's chess alter ego.

- By uploading an .avt (avatar) file, users can customize the engine's evaluation parameters to create opponents with specific strengths and weaknesses.
- A proprietary tool can generate this file by analyzing a user's past games, allowing Alexander to replicate their unique playing style and mistakes.

### 4\. Shashin Theory & MCTS

Alexander dynamically determines the position's type based on Alexander Shashin's theory.

- Positions are classified according to Win/Draw/Loss probabilities into _Tal_ (Attack), _Capablanca_ (Strategy), or _Petrosian_ (Defense) zones.
- For highly specific positions (like Petrosian defensive setups), Alexander can utilize a MonteCarlo Tree Search (MCTS) algorithm to enhance the search process.

### 5\. Persisted Learning

Alexander utilizes reinforcement learning algorithms (Standard and Q-Learning).

- Game experiences and best moves are stored in .exp files.
- This allows the engine to update its performance based on pattern recognition and avoid repeating mistakes in future games.

### 6\. GoldDigger Mode (Tactical Solver)

The GoldDigger variant is a specialized compilation designed for maximum tactical depth.

- It modifies key search heuristics: Null Move Pruning is drastically reduced, and Late Move Reductions (LMR) are softened in positions with tactical potential.
- While it slightly drops in pure match play strength (-3 Elo vs Standard), it solves significantly more complex tactical puzzles, making it the perfect tool for correspondence chess and sharp opening preparation.

## 🎯 Use Cases

- **For the Improving Player (Under 2200 Elo)**: Turns post-game analysis into an interactive lesson by pinpointing the exact moment a positional assessment (like "Space" or "Pawn Structure") began to deteriorate.
- **For Advanced Players and Coaches (2200+ Elo)**: Invaluable for opening preparation. The evaluation trace can reveal the positional _character_ of different lines, helping human players choose variations that suit their practical style rather than just trusting a numerical evaluation.
- **For the Chess Enthusiast**: Allows users to analyze historical games and witness a superhuman intelligence explain the positional genius of past champions in understandable, human terms.
Rendered
Alexander: Chess Engine Overview
What is Alexander?
Alexander is a free UCI chess engine derived from the Stockfish family of chess engines. Unlike modern neural network implementations, which are often impenetrable even for Grandmasters, Alexander uses a classic evaluation function to provide transparent and understandable gameplay. Its ultimate goal is to act as an "Expert Mentor" that explains its reasoning, rather than an "Inscrutable Oracle" that only pronounces final verdicts.

🧠 Philosophy: The "Glass Box" Approach
The technological triumph of neural network (NNUE) engines ushered in the "black box era" of chess analysis. While these engines are immensely powerful, their pattern-recognition approach is inherently opaque to human users.

Alexander deliberately adopts a different philosophy:

Transparent Architecture: Alexander's evaluation function is designed as a "glass box."
Human Logic: Its decision-making process relies on a linear combination of explicit, classic chess principles (like mobility, king safety, and pawn structure) rather than abstract machine-learned patterns.
Explainable AI (XAI): It aims to bridge the "pedagogical debt" by helping players understand the why behind a move, transforming artificial intelligence into a true collaborative mentor.
🔍 Core Features
1. The Evaluation Trace (eval command)
Alexander's true innovation lies in making its classic evaluation function fully accessible to the user.

Through a sophisticated evaluation trace accessible via the eval command, it offers a revolutionary "thinking system".
Instead of just providing a single number (e.g., +0.75), it breaks down the score into specific categories: Material, Mobility, King's Safety, Pawn Structure, and Positional Factors.
This system allows players to interact with the engine dialectically, understanding exactly why a position is favorable.
2. Handicap Mode & Simulate Human Blunders (Release 4.1)
Alexander introduces a realistic handicap mode tailored for training. Version 4.1 enhances this with a groundbreaking "Simulate Human Blunders" feature.

Dynamic Error Simulation: The engine introduces natural and unpredictable mistakes, adjusting their frequency and severity based on the complexity of the position.
Adaptive Elo Levels: The playstyle dynamically adapts to the user's skill level: Beginner (< 2000 Elo), Intermediate (2000-2199 Elo), Advanced (2200-2399 Elo), and Expert (≥ 2400 Elo).
Handicapped Depth: The calculation depth is realistically modulated based on the Elo level to simulate human calculation limits.
3. Avatar Player
Alexander can act as a player's chess alter ego.

By