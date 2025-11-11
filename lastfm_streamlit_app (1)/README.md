
# Last.fm Explorer — Streamlit App (Enriched Artist Cards)

Now the **Artist search** shows **image + bio summary + tag pills + similar artists**, plus the original charts & search features.

## Run locally
```
pip install -r requirements.txt
streamlit run app.py
```

## Deploy to Streamlit Community Cloud
1. Create a new GitHub repo and upload these files.
2. In Streamlit Cloud, click **New app**, select the repo & branch, and set `app.py` as the entry point.
3. No secrets required (the app asks the user for a key per session).
