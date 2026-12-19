
# Basic Chatbot

A simple rule-based chatbot built with Python.
This is **Task 4** of the **CodeAlpha Python Programming Internship**.

## Description

The chatbot reads the user's message and replies based on predefined rules.
It cleans the input with `lower()` and `strip()`, so "Hello", "HELLO" and " hello " are all understood.

## ✨ Features

- Replies to greetings (`hello`, `hi`)
- Answers simple questions (`how are you`, `what is your name`)
- Responds to thanks (`thanks`, `thank you`)
- `help` command shows what the chatbot understands
- `bye` ends the conversation
- Friendly fallback message for unknown input

## 💬 Example

```
You: hello
Bot: Hi!

You: how are you
Bot: I'm fine, thanks!

You: what is your name
Bot: I'm a simple Python chatbot.

You: bye
Bot: Goodbye!
```

## 🛠️ Technologies Used

- Python 3
- Functions
- `if / elif / else` statements
- String methods (`lower()`, `strip()`)

## ▶️ How to Run

1. Make sure Python 3 is installed.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Run:

```bash
python Basic_chat_bot.py
```

5. Type your message and press Enter. Type `bye` to exit.

## 📚 What I Learned

- Writing functions that return responses
- Using conditional logic for decision making
- Cleaning and normalizing text input
- Keeping a conversation going with a loop

## 👤 Author

Yitayal Asaye

CodeAlpha Python Programming Intern
