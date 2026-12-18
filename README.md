
# GitHub Repository Data Manager

A Streamlit application that collects and manages GitHub repository data. It is designed for users who want to view, search and manage repository information, with an AI assistant to answer questions about the data.

**Data:** GitHub API – https://api.github.com/

## Run it

```bash
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | Gets the data from the GitHub API |
| `load_data.py` | Copies it into the database |
| `main.py`, `pages/` | The Streamlit app |
| `app_model/` | The code: database, users, data, login state and AI |
