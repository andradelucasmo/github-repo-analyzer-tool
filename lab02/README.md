# Java Maven Stars Analyzer 🔍

A Python tool that fetches and analyzes the top 1000 most-starred Java repositories using Maven from GitHub GraphQL API.

## 📁 Project Structure

```
lab02/
├── .env # Environment variables (GitHub token)
├── requirements.txt # Python dependencies
├── src/
│ ├── csvFiles/ # Generated CSV files (auto-created)
│ └── services/
│ └── github_repos.py # Main Python script
└── README.md # This file
```

## ⚙️ Prerequisites

- Python 3.8+
- GitHub Personal Access Token
- pip (Python package manager)

## 📦 Dependencies Installation

### Option 1: Using requirements.txt
```bash
    cd lab02/src
    pip install -r requirements.txt
```

### Option 2: Manual installation
```bash
    pip install requests python-dotenv python-dateutil
```

## 🔐 GitHub Token Setup
### 1. Generate a GitHub Token:

* Go to: GitHub → Settings → Developer settings → Personal access tokens
* Click "Generate new token"
* Select permissions: repo and read:org
* Copy the generated token

### 2. Configure Environment:
* Create a .env file in the lab02/ directory:
```bash
    TOKEN=ghp_your_actual_token_here
```

## 🚀 How to Run
Step-by-Step Execution
```bash
    # 1. Navigate to the services directory
    cd lab02/src/services

    # 2. Run the Python script
    python github_repos.py
```