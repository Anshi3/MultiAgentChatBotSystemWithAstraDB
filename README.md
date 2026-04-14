# MultiAgentChatBotSystemWithAstraDB
A multi-source routing chatbot built using LangGraph that intelligently routes user queries between Wikipedia and AstraDB to provide accurate and context-aware responses using Retrieval Augmented Generation (RAG) and Langgraph


# Routing RAG Chatbot using LangGraph

## Overview
This project implements a multi-source intelligent chatbot using LangGraph. The system dynamically routes user queries to the most relevant data source—either an external knowledge base (Wikipedia) or an internal vector database (AstraDB).

## Key Features
- Intelligent query routing using LLM
- Integration with Wikipedia for general knowledge
- AstraDB vector store for custom/private data retrieval
- Retrieval Augmented Generation (RAG) pipeline
- Modular agent-based architecture using LangGraph

## Architecture
The system follows an agentic workflow:
User Query → Router → (Wikipedia / AstraDB) → Response Generation

## Tech Stack
- LangChain
- LangGraph
- AstraDB (Vector Database)
- HuggingFace Embeddings
- Groq LLM

## Use Cases
- AI Assistants
- Customer Support Bots
- Enterprise Knowledge Systems

## How It Works
1. User enters a query
2. Router (LLM) decides the best data source
3. Relevant documents are retrieved
4. Final response is generated using LLM

## Future Improvements
- Confidence-based routing
- Fallback mechanisms
- Response evaluation metrics
