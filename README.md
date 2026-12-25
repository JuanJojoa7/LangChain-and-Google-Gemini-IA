# LangGraph agent with tools and memory

A notebook that builds an agent with LangChain, LangGraph and Google Gemini. It was a practice for the Artificial Intelligence II course at Universidad Icesi.

## What it does

- Connects to Gemini 2.5 Flash and builds a simple prompt chain
- Gives the model two tools, Wikipedia and YouTube search, and lets it choose which one to call
- Builds a ReAct agent with LangGraph (`create_react_agent`)
- Adds memory with `MemorySaver`: the agent remembers inside a thread, and starts from zero in a new one
- Traces every run with LangSmith, to see the calls and the steps the agent took

## Run it

Open `LangChain.ipynb` in Google Colab and run the cells in order. It asks for a Google API key and a LangSmith API key, and does not save them in the notebook.

## Stack

Python, LangChain, LangGraph, LangSmith, Google Gemini
