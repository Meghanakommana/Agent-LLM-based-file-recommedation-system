# LLM based file recommendation system for mac: Local AI File Search Engine 🔍

MetaTrack is an intelligent, local file search engine that uses **Retrieval-Augmented Generation (RAG)** and **Semantic Search** to help you find files based on their *content*, not just their filenames. It acts like a private "Google Search" for your local documents, powered by Google Gemini.

> **"Find files by describing what's inside them."**

---

## 🚀 Key Features

* **🧠 Semantic Search:** Finds files by meaning (e.g., "financial report" finds `budget_2024.xlsx`).
* **🤖 AI-Powered:** Uses Google Gemini to summarize file contents and answer questions.
* **📂 Multi-Format:** Supports PDF, DOCX, TXT, MD, and Python scripts.
* **⚡ Live Indexing:** Automatically detects changes in your folders (add/edit/delete).
* **🖥️ Cross-Platform:** Works on macOS and Windows.

---

## How to run 
This application has two parts: the Server (Watcher) and the Dashboard (App). You must run them in two separate terminal windows.

## Step 1: Start the Server (The Brain)
This script monitors your files and powers the search engine.

Open your first terminal.

## Run:python -m tracker.watcher
Wait until you see Watcher started or Server starting on port 5000.

## Step 2: Start the Dashboard (The Interface)
Open a new terminal window (and activate your venv again).

## Run:python app.py

The GUI window will appear. You can now configure folders in the "Settings" tab and start searching!
---
🛠️ Project Structure
-> app.py - The GUI Dashboard (CustomTkinter).

-> tracker/watcher.py - The Backend Server & File Watcher.

-> tracker/embedder.py - Handles text-to-vector conversion.

-> tracker/vectorstore.py - Custom local vector database.

-> db/ - Stores the SQLite metadata and vector embeddings.
