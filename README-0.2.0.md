# API Rate Limiter (Python)

## 📌 Description
This project implements a simple API Rate Limiter using Python.  
It restricts the number of requests a user can make within a specific time window to prevent overuse.

## 🚀 Features
- Limits number of requests per user
- Blocks requests after limit is reached
- Simple and easy to understand implementation
- Lightweight and efficient

## 🛠️ Tech Stack
- Python
- Time module
- Dictionary (for tracking users)

## ⚙️ How It Works
The system keeps track of how many requests a user makes.  
If the user exceeds the allowed number of requests within a time period, further requests are blocked.

## ▶️ How to Run
1. Clone the repository
2. Navigate to project folder
3. Run the file:
   ```bash
   python main.py