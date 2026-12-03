# Free SmartRoute deployment

Deploy the original `main.py` Streamlit application on Streamlit Community Cloud. The route calculation, input controls, comparison table, route analysis and interactive map are preserved. This branch does not replace the application with the committed `route.html` file.

## Cloud settings

- Repository: `Varad2812/SmartRoute`
- Branch: `codex/free-streamlit-deployment`
- Entrypoint: `main.py`
- Python: `3.12`
- Dependency file: `requirements.txt` (pinned from `requirements.in`)
- Secrets: none required

Keep the deployed app public. Do not merge or push to `main` without the owner's explicit approval.

## Local verification

```sh
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/python -m streamlit run main.py --server.headless=true
```

To deliberately refresh the dependency lock, regenerate it and verify the application before committing:

```sh
uv pip compile requirements.in --python-version 3.12 --universal --output-file requirements.txt
```

## Data and free-hosting limits

This app downloads real OpenStreetMap road networks and stores the loaded graph in Streamlit's cache. It has no user account database or saved user project records in its current source. A cache reset causes another network download; it does not substitute a simulated route.

The initial network download can take time, and results depend on OpenStreetMap's geocoding and Overpass services. Very large city graphs may exceed Community Cloud's shared resource limits. Community Cloud also hibernates inactive applications. An uptime monitor can check availability; it does not guarantee unlimited compute or uninterrupted operation.
