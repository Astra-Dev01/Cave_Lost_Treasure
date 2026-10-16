# 🏴‍☠️ The Lost Treasure Cave

A text-based console adventure game written in **Python**. It is the **Module 1 Integrative Project**, focused on core programming logic: variables, conditionals, loops and menu-driven flow.

## 📌 Overview

An adventurer discovers an ancient cave full of hidden passages, buried treasure and unexpected dangers. The goal is to explore the cave, collect as much gold as possible and survive by managing health wisely.

## 🎮 Main Menu

```
1. Explore the cave
2. Search for treasure
3. Rest
4. View adventurer status
5. Exit
```

## 📜 Game Rules

| Option | Action | Effect |
|---|---|---|
| **1. Explore the cave** | Venture deeper into the cave | −10 health, +1 experience level |
| **2. Search for treasure** | Look for gold | +20 gold coins, −5 health |
| **3. Rest** | Recover energy | +15 health (maximum: 100) |
| **4. View status** | Show the adventurer's data | Name, health, gold and level |
| **5. Exit** | End the adventure | Closes the game |

> ☠️ **Game over:** if health drops to zero or below, the adventure ends.

## 🧩 Design Notes

- **State** of the adventurer: name, health, gold and level.
- **Main loop** that shows the menu and processes the player's choice until the game ends.
- **Rules enforced**: health capped at 100 and game-over check after each action.

## 📁 Repository Structure

| File | Description |
|---|---|
| `Cave_Lost_Treasure.py` | Game source code. |

## 🛠️ Tech Stack

- Python 3

## 🚀 Getting Started

1. Clone the repository:
```bash
   git clone https://github.com/Astra-Dev01/Cave_Lost_Treasure.git
   cd Cave_Lost_Treasure
```
2. Run the game:
```bash
   python Cave_Lost_Treasure.py
```

## 🔮 Possible Improvements

- Random events (traps, monsters, bonus treasure).
- Variable gold amounts and damage.
- Save and load progress.
- Level-based difficulty and a final score.

## 👤 Author

Developed by [Astra-Dev01](https://github.com/Astra-Dev01).
