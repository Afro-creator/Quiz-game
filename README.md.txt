📘 Python Quiz Game  

A simple interactive **multiple-choice quiz game** built with Python.  
Players answer questions and get instant feedback with a final score at the end.  

✨ Features
- Multiple-choice questions (A/B/C/D)  
- Validates user input (rejects empty/invalid answers)  
- Keeps track of score  
- Easy to extend with more questions  


# Project Structure
python-quiz-game/
quiz.py # Main Python script
README.md # Project documentation

▶ How to Run the Quiz

1. Clone the Repository
```bash
git clone https://github.com/YOUR-USERNAME/python-quiz-game.git
cd python-quiz-game

2. Run the Game
python quiz.py

📝 Example Gameplay
Which data type is immutable in Python?
A. List
B. Dictionary
C. Tuple
D. Set
Your answer (A/B/C/D): c
✅ Correct!

Final Score: 1/1

🛠️ How to Add More Questions
Open quiz.py and edit the questions list:

questions = [
    {
        "question": "What is the capital of France?",
        "options": ["A. Paris", "B. London", "C. Rome", "D. Berlin"],
        "answer": "A"
    },
    {
        "question": "Which data type is immutable in Python?",
        "options": ["A. List", "B. Dictionary", "C. Tuple", "D. Set"],
        "answer": "C"
    }
]

🤝 Contributing
Pull requests are welcome! If you have new quiz questions or improvements, feel free to contribute.

📜 License
This project is licensed under the MIT License — you are free to use, modify, and share.