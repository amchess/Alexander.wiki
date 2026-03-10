# Deep Dive into the Avatar & Technical Report Concept

## 1\. Introduction to the Avatar System

The Avatar system in Alexander is a highly advanced feature designed to transform the engine from a standard, objective calculator into a customizable, human-like opponent. By uploading a specific player profile file (with an .avt extension), the user instructs Alexander to become their "chess alter ego".

This feature allows the user to fine-tune the engine's internal evaluation parameters to create unique opponents with distinct strategies, strengths, and weaknesses. Consequently, you can train against a variety of playstyles, each designed to challenge you in new ways.

## 2\. The Technical Report and Generation Process

The creation of an Avatar is closely tied to a deeper analytical process involving a "Technical Report." While a user can manually edit the .avt file, the true power of this system lies in its automated generation.

- **Game Analysis:** A proprietary private tool analyzes the past games of a specific player.
- **The Technical Report (Data Sheet):** Based on the game analysis, the tool generates a comprehensive technical report (e.g., my_report.html) that maps out the player's specific stylistic tendencies and recurring weaknesses.
- **Avatar Generation:** The tool automatically translates the findings of the technical report into the numeric weights required for the .avt avatar file, allowing the engine to replicate the player's unique style and mistakes.
- **The Virtual Trainer (NLG):** To accompany this data, Alexander utilizes a private Natural Language Generation (NLG) software acting as a "Virtual Trainer". This allows the engine to verbally explain the player's mistakes, simulating a live human instructor and offering clear, immediate feedback.

## 3\. Architecture of the Avatar File (Code Analysis)

Looking at the engine's source code, the Avatar feature works by directly manipulating the weights of Stockfish's classic evaluation terms.

### A. The Weighting System (evaluate_handicap.h)

The engine defines an array of specific evaluation terms (Weights\[AVATAR_NB\]) that can be individually tweaked. Each term has a distinct value for the Middlegame (mg) and the Endgame (eg). By default, all weights are set to **100** (representing 100% of the standard engine evaluation).

The 13 customizable terms are:

- **Material** (Material(mg) / Material(eg))
- **Imbalance** (Imbalance(mg) / Imbalance(eg))
- **Pawn Structure** (PawnStructure(mg) / PawnStructure(eg))
- **Knight** (Knight(mg) / Knight(eg))
- **Bishop** (Bishop(mg) / Bishop(eg))
- **Rook** (Rook(mg) / Rook(eg))
- **Queen** (Queen(mg) / Queen(eg))
- **Mobility** (Mobility(mg) / Mobility(eg))
- **King Safety** (KingSafety(mg) / KingSafety(eg))
- **Threats** (Threats(mg) / Threats(eg))
- **Passed Pawns** (PassedPawns(mg) / PassedPawns(eg))
- **Space** (Space(mg) / Space(eg))
- **Winnable** (Winnable(mg) / Winnable(eg))

### B. File Parsing Logic (evaluate_handicap.cpp)

When the UCI option Avatar File is triggered, the engine executes the loadAvatar(const std::string& fname) function.

- The function reads the .avt text file line by line.
- It searches for a strict Name=Value syntax (e.g., KingSafety(mg)=85).
- **Validation:** The numeric values must strictly fall within the **0 to 100** range. If a value is outside this range, the engine throws an out_of_range error, issues a console warning, and skips the malformed value, ensuring the engine's stability is never compromised.

## 4\. Practical Applications for Training

The Avatar system fundamentally solves the issue of frustration for the over-the-board (OTB) player. Standard engines play perfect chess, meaning the human user will always lose.

By loading an Avatar file (especially one modeled after the user's own Technical Report or a specific real-life opponent), the engine replicates human imperfections. Consequently, the user is provided with an ideal, realistic sparring partner. Because the engine inherits human-like blind spots (e.g., a low weight in KingSafety(mg) or PawnStructure(eg)), the human player will not always lose, making the training process highly rewarding and highly targeted.