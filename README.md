# Persistent AI Chatbot with LangChain v0.3 & Groq

A smart, contextual AI chatbot built using the latest LangChain framework and Groq's high-speed Llama-3.3 model. This bot features localized session-based memory tracking.

## 🚀 Features
- **Stateless to Stateful:** Upgraded to use LangChain's modern LCEL (`|` operator) and `RunnableWithMessageHistory`.
- **Persistent Memory:** Automatically logs and updates user chat history into separate JSON files using `FileChatMessageHistory`.
- **Blazing Fast:** Powered by `Llama-3.3-70b-versatile` through Groq API.

## 🛠️ Tech Stack
- LangChain v0.3
- LangChain Community
- LangChain Groq
- Python (Conda Environment)

## 📋 Setup Instructions
1. Clone this repository.
2. Install dependencies: `pip install langchain langchain-core langchain-community langchain-groq python-dotenv`
3. Create a `.env` file in the root directory and add your API key:
```text
   GROQ_API_KEY=your_groq_api_key_here
