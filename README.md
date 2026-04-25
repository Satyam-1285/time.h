# Number Combat: A C-Language Guessing Game

A polished, terminal-based guessing game built in C. This features a health/lives system, input validation to prevent crashes, and randomized gameplay.

## 🚀 Features
- **Dynamic Randomization:** Uses the system clock to ensure a new experience every run.
- **Health System:** You start with 5 lives. Every wrong guess costs you health.
- **Input Validation:** Prevents crashes if a user enters a letter instead of a number.

## 🛠️ How to Compile and Run
1. **Save the code:** Save the C code into a file named `main.c`.
2. **Compile:**
   ```bash
   gcc main.c -o number_combat
