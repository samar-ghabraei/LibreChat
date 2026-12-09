## LibreChat

A Retrieval-Augmented Generation (RAG) application built with Python and LangChain that uses multiple data sources to retrieve relevant information and answer user questions using Large Language Models (LLMs).

Overview

In this project, we develop a chatbot that can answer users' questions based on information collected from various sources, including PDF files, Wikipedia pages, websites, and other resources.
The collected data focuses on the philosophy of Linux, free and open-source software, and the influential figures who have played important roles in this field. For this reason, we have chosen the name LibreChat for our chatbot.
To build this chatbot, we implement a Retrieval-Augmented Generation (RAG) architecture, which allows the model to retrieve relevant information from a collection of documents before generating an answer.

Technologies

Python

LangChain

Cohere API

Retrieval-Augmented Generation (RAG)

PDF and HTML processing

JSON


Project Structure

LibreChat/

├── librechat.py

├── answers.json

├── data/

│   ├── justforfun_persian.pdf

│   └── html/

│       └── ... (179 HTML files)

└── README.md
