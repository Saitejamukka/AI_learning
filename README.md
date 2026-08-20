# Gemini AI Python Chatbot

A beginner-level AI application built with **Python** and the **Google Gemini API**.

This project was created as part of my journey to learn **Generative AI, LLMs, APIs, and AI Agents**.

## What This Project Does

This program allows the user to enter questions in the terminal and receive responses from the Gemini LLM.

Example:

```text
You: What is an LLM?

Gemini: An LLM (Large Language Model) is...
```

The user can continue asking questions until they type `exit`.

## Technologies Used

* Python
* Google Gemini API
* Gemini Python SDK
* Environment Variables
* Command Prompt (CMD)

## Project Structure

```text
AI_learning/
│
├── main.py
└── README.md
```

## How It Works

The application follows this flow:

```text
User
  ↓
Python Application
  ↓
Gemini API
  ↓
Gemini LLM
  ↓
AI Response
  ↓
Terminal
```

## API Key Setup

The Gemini API key is stored as an environment variable instead of being written directly inside the Python code.

### Windows CMD

```cmd
set GEMINI_API_KEY=YOUR_API_KEY
```

Verify it with:

```cmd
echo %GEMINI_API_KEY%
```

> Never share your API key or commit it to GitHub.

## Running the Application

Open CMD in the project directory:

```cmd
cd Desktop\AI_learning
```

Then run:

```cmd
python main.py
```

The program will display:

```text
You:
```

Enter your question and Gemini will generate a response.

To exit:

```text
exit
```

## Example

```text
You: What is Machine Learning?

Gemini: Machine Learning is a branch of AI that allows computers to learn patterns from data...

You: What is an API?

Gemini: An API is an interface that allows different software applications to communicate with each other...
```

## Key Concepts Learned

Through this project, I learned:

* What an LLM is
* What Generative AI is
* How APIs work
* How to use an API from Python
* How API keys authenticate applications
* How to use environment variables
* How to send prompts to an LLM
* How to receive and display AI responses
* How to build a basic interactive AI application

## Current Limitation

At this stage, each question is handled independently. Conversation history/memory has not yet been implemented.

The next step is to add **conversation history** so the application can understand follow-up questions based on previous messages.

## Future Learning

The planned learning path is:

```text
Gemini API
    ↓
Conversation History
    ↓
Structured Output / JSON
    ↓
Function Calling / Tools
    ↓
RAG
    ↓
Memory Architecture
    ↓
Orchestration
    ↓
Guardrails & Permissions
    ↓
Evals
    ↓
Observability & Tracing
    ↓
Human-in-the-Loop
    ↓
AI Agent
```

## Goal

The long-term goal of this learning project is to understand how modern **LLM applications and AI Agents** are built, starting from a simple API call and gradually progressing toward a fully functional AI agent.
