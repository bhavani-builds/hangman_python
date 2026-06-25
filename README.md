# 🎮 Hangman Game

A classic command-line Hangman game built in Python. Guess letters one at a time to reveal a hidden word before you run out of lives — with ASCII art to track your progress!

## 📋 Features

- Random word selection from a customizable word list
- ASCII art logo and hangman stages that update as you lose lives
- Tracks correctly guessed letters and prevents duplicate-guess confusion
- Win/lose detection with a clear end-of-game message

## 🛠️ Requirements

- Python 3.x
- No external dependencies — uses only the standard library

## 📁 Project Structure

```
.
├── main.py            # Game logic (the script above)
├── hangman_words.py   # Contains word_list (list of possible words)
└── hangman_art.py     # Contains logo and stages (ASCII art)
```

> **Note:** `hangman_words.py` and `hangman_art.py` are not included in the snippet but are required for the game to run. See [Setup](#-setup) below.

## 🚀 Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/hangman-game.git
   cd hangman-game
   ```

2. Make sure `hangman_words.py` and `hangman_art.py` are present in the project folder.

   **`hangman_words.py`** should define a list of words:
   ```python
   word_list = ["apple", "banana", "python", "elephant"]
   ```

   **`hangman_art.py`** should define a `logo` string and a `stages` list with **7 entries** (indices `0` through `6`, matching `lives`):
   ```python
   logo = """ ... ASCII art ... """

   stages = [
       """ stage for 0 lives """,
       """ stage for 1 life """,
       # ... up to 6 lives
   ]
   ```

3. Run the game:
   ```bash
   python main.py
   ```

## 🕹️ How to Play

1. A random word is chosen and displayed as a row of underscores (`_`).
2. You start with **6 lives**.
3. At each prompt, type a single letter and press Enter.
4. If the letter is in the word, it's revealed in its correct position(s).
5. If the letter is **not** in the word, you lose a life and the hangman art advances a stage.
6. **You win** if you reveal the entire word before running out of lives.
7. **You lose** if your lives reach 0 — the word is revealed at the end either way.

## 📝 Example

```
****************************6/6 LIVES LEFT****************************
Guess a letter: a
Word to guess: a____a

****************************6/6 LIVES LEFT****************************
Guess a letter: z
You guessed z, that's not in the word. You lose a life.
****************************5/6 LIVES LEFT****************************
```

## ⚠️ Known Issues

- The chosen word is currently printed to the console at the start of the game (`print(chosen_word)`), which spoils the answer. Remove this line for a real playthrough.
- Repeated guesses of the same correct letter will append duplicates to `correct_letters` (purely cosmetic — doesn't affect gameplay).

## 🤝 Contributing

Pull requests are welcome! Feel free to open an issue for bugs or feature suggestions (e.g. input validation, difficulty levels, score tracking).

## 📄 License

This project is licensed under the [MIT License](LICENSE).
