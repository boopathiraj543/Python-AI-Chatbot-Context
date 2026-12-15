Python AI Chatbot with Context Memory

Project Description

Python AI Chatbot is a simple AI-powered chatbot developed using Python and Google's Gemini API. It allows users to interact with an AI assistant through the terminal.

The chatbot maintains conversation context by remembering previous questions and answers during the current session. This helps the AI provide relevant responses based on earlier conversations.

Features

- User name personalization.
- AI-powered responses using Gemini API.
- Context-aware conversations.
- Stores previous user questions and AI responses.
- Continuous conversation until the user exits.
- Error handling for API issues.
- Secure API key management using environment variables.

Technologies Used

- Python
- Google Gemini API
- Google GenAI SDK
- Python-dotenv

Project Structure

AI-Chatbot/
│
├── main.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md

Installation and Setup

Step 1: Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Navigate to Project Folder

cd AI-Chatbot

Step 3: Install Required Libraries

pip install google-genai python-dotenv

Step 4: Configure API Key

Create a ".env" file in the project folder.

Add your Gemini API key:

GEMINI_API_KEY=your_api_key_here

Step 5: Run the Application

python main.py

How It Works

1. Loads the Gemini API key from the ".env" file.
2. Connects to the Gemini API.
3. Asks the user to enter their name.
4. Accepts questions through the terminal.
5. Stores user questions in chat history.
6. Generates AI responses using previous conversation context.
7. Stores AI responses for future context.
8. Continues the conversation until the user types "exit".

Sample Interaction

=============================================
       PYTHON AI CHATBOT
=============================================

Enter your name: Boopathi

Welcome Boopathi!
Ask me anything. Type 'exit' to quit.

Boopathi: My name is Boopathi.

AI:
Nice to meet you, Boopathi!

Boopathi: What is my name?

AI:
Your name is Boopathi.

Boopathi: What did I tell you first?

AI:
You first told me that your name is Boopathi.

Boopathi: exit

Thank you for using the chatbot!

Context Memory

The chatbot uses a conversation history list to maintain context.

- User messages are stored in "chat_history".
- AI responses are also stored in "chat_history".
- Previous conversations are passed to Gemini when generating new responses.
- Context is maintained only while the program is running.

Future Enhancements

- Persistent conversation memory.
- Graphical User Interface (GUI).
- Voice-based interaction.
- Multilingual chatbot support.
- Chat history export.

Author

Developed as a Python Generative AI project.

License

This project is developed for educational purposes.
