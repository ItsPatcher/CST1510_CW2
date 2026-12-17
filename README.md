# Historic

This app provides any user with a database of their own, paired with a dashboard, a managing page, and an AI assistant that can
answer queries in regards to the former. Its target audience consists of programmers, IT teams, database administrators and small to medium sized companies. 

**Data:** https://github.com/ItsPatcher/CST1510_CW2

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |