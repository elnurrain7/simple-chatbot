# Agentic Chatbot with LangGraph and Streamlit

A conversational AI chatbot built with **LangGraph, LangChain and Streamlit**, demonstrating how conversation state and memory checkpointing can be managed across interactions.

The project combines a LangGraph-powered backend with a Streamlit frontend to provide an interactive chatbot experience.

## 🚀 Project Overview

This application demonstrates how LangGraph manages conversation state using a graph-based workflow and a checkpointer.

The chatbot uses `MemorySaver()` to store conversation checkpoints in memory and a configurable `thread_id` to identify a conversation.

Streamlit provides the user interface, allowing users to submit messages and view the chatbot's responses in a conversational layout.

## ✨ Features

- Interactive chatbot interface built with Streamlit.
- LangGraph-powered conversational workflow.
- OpenAI language model integration through `ChatOpenAI`.
- Conversation state management using `TypedDict`.
- Message management using the `add_messages` reducer.
- In-memory checkpointing with `MemorySaver()`.
- Thread-based conversation identification.
- Streaming AI responses in the Streamlit interface.
- Frontend conversation history management using Streamlit Session State.

## 🛠️ Technologies Used

- **Python** – Backend programming language.
- **LangGraph** – Building and managing the chatbot workflow.
- **LangChain** – Language model integration and message handling.
- **OpenAI** – Language model provider.
- **Streamlit** – Interactive frontend.
- **MemorySaver** – In-memory checkpoint management.
- **Python-dotenv** – Environment variable management.

## 📁 Project Structure

```text
simple-chatbot/
│
├── agentic_chatbot_backend.py
├── app_simple.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env
│
└── screenshots/
    └── conversation-memory-test.png
```

**File descriptions:**

- `agentic_chatbot_backend.py` – Defines the LangGraph workflow, chatbot node, conversation state and memory checkpointing.
- `app_simple.py` – Implements the Streamlit frontend, handles user input, displays conversation history and streams chatbot responses.
- `requirements.txt` – Contains the Python dependencies required to run the project.
- `.env` – Stores environment variables such as the OpenAI API key. This file should not be committed to GitHub.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/elnurrain7/simple-chatbot.git
```

### 2. Navigate into the project directory

```bash
cd agentic-chatbot
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file in the project root directory and add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key
```

Replace the placeholder with your actual API key.

### 6. Run the application

Start the Streamlit application using:

```bash
streamlit run app_simple.py
```

Streamlit will launch the application in your default web browser.

## 🧠 Understanding Conversation Memory

This project demonstrates two important concepts in conversation management:

### 1. In-Memory Checkpointing

The backend uses LangGraph's `MemorySaver()` to save conversation checkpoints in application memory.

This allows LangGraph to maintain conversation state between successive interactions.

However, checkpoint data stored by `MemorySaver()` is temporary and is lost when the application process restarts.

### 2. Thread-Based Conversation Management

The application uses a `thread_id` within the LangGraph configuration to identify a conversation.

```python
CONFIG = {'configurable': {'thread_id': 'thread-1'}}
```

LangGraph uses this identifier to retrieve and update the corresponding conversation state.

Reusing the same thread ID allows the chatbot to continue an existing conversation, while a different thread ID represents a separate conversation.

**Note:** The current implementation uses a fixed thread ID. Multiple user-selectable conversation threads can be introduced as a future improvement.

## 🔄 Application Workflow

1. The user enters a message through the Streamlit chat interface.
2. Streamlit captures the message and adds it to the session history.
3. The message is passed to the LangGraph chatbot backend.
4. LangGraph executes the chatbot node.
5. The chatbot node sends the conversation messages to the OpenAI language model.
6. The model generates a response.
7. LangGraph updates the conversation state through the message reducer.
8. The response is streamed back to the Streamlit interface.
9. Streamlit displays the response and updates the frontend conversation history.

## 📸 Screenshots

### 1. Chatbot Conversation Interface

![Chatbot Conversation Interface](screenshots/conversation-memory-test.png)

### 2. Conversation Memory Recall

![Conversation Memory Recall](screenshots/memory-recall-test.png)

## 🔮 Future Improvements

- Implement multiple conversation threads.
- Allow users to switch between existing conversations.
- Add a conversation reset feature.
- Introduce persistent checkpoint storage using a database-backed LangGraph checkpointer.
- Improve conversation history management.
- Add configurable language model settings.
- Enhance the Streamlit interface.

## 👨‍💻 Author

**Muhammad Nurrain**

A project exploring conversational AI, LangGraph workflows and memory management using Python.

---

_Built with Python, LangGraph, LangChain and Streamlit._
