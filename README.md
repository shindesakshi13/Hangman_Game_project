 Hangman Game

 Project Description

This is a simple **text-based Hangman Game** created using Python.

The player has to guess a hidden word by entering one letter at a time. The game selects one word randomly from a small list of 5 predefined words.

 Goal

Create a simple Hangman game where the player guesses a word one letter at a time.

 Simplified Scope

- Uses 5 predefined words.
- No external file or API is required.
- The player can make a maximum of 6 incorrect guesses.
- Uses basic console input/output.
- No graphics or audio are used.

Predefined Words

The game uses these 5 words:

1. python
2. computer
3. program
4. keyboard
5. internet

Key Concepts Used

- `random` – selects a random word.
- `while` loop – keeps the game running until the word is guessed or attempts are finished.
- `if-else` – checks whether the guessed letter is correct.
- `strings` – stores and processes the word and letters.
- `lists` – stores the predefined words and guessed letters.
- `input()` – accepts the player's guess.
- `print()` – displays game information.

How to Run

 Step 1: Install Python

Make sure Python is installed on your computer.

 Step 2: Open the project

Open the `Hangman_Game` folder in VS Code.

 Step 3: Run the program

Open the terminal in VS Code and run:

```bash
python hangman.py
```

If your system uses `python3`, run:

```bash
python3 hangman.py
```

 How to Play

1. Run the program.
2. The computer randomly selects one word.
3. The hidden word is displayed using `_`.
4. Enter one letter at a time.
5. If the letter is correct, it appears in the word.
6. If the letter is wrong, the incorrect guess count increases.
7. You have a maximum of **6 incorrect guesses**.
8. Guess the complete word before all 6 incorrect guesses are used.

Example

```text
================================
       HANGMAN GAME
================================
Guess the word one letter at a time!
You have 6 incorrect guesses.

Word: _ _ _ _ _ _
Incorrect guesses: 0 / 6
Enter a letter: p
Correct guess!

Word: p _ _ _ _ _
Incorrect guesses: 0 / 6
Enter a letter:
```

 Project Structure

```text
Hangman_Game/
│
├── hangman.py
└── README.md
```

 Requirements

- Python 3.x
- VS Code or any Python-supported editor
- No external libraries are required.

 Learning Outcome

After completing this project, you will understand how to use:

- Lists
- Strings
- Random selection
- Loops
- Conditional statements
- User input
- Basic game logic
