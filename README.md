# SecureByte

SecureByte is a small password-generator demo with a browser interface and an optional Flask backend. The interface lets you choose the length and character sets, copy a generated value, and see a rough strength indicator.

## Run the browser demo

From the repository root:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). If the backend is unavailable, the page generates passwords locally with the browser's Web Crypto API.

## Optional: run the Flask API

In a second terminal from the repository root, install the requirements in a virtual environment and start Flask on loopback:

```sh
python -m pip install -r Backend/requirements.txt
python -m flask --app Backend/logic.py run --host 127.0.0.1 --port 5000
```

The UI will use the local API when available. The backend exposes `GET /health` and `GET /generate`, which accepts a length from 8 to 64 and optional `upper`, `numbers`, and `symbols` flags. The backend uses Python's `secrets.choice`.

- [`index.html`](index.html): browser UI and local fallback
- [`Backend/logic.py`](Backend/logic.py): Flask API and generator
- [`Backend/requirements.txt`](Backend/requirements.txt): Python dependencies

**Limitations:** The browser strength indicator is a heuristic, not an entropy estimate. The browser fallback's character selection is not perfectly uniform, and enabling a character set does not guarantee that the password contains every selected type. When the API is reachable, generation occurs on the server. Keep this demo local and use a trusted password manager for production credentials.

Built by [Shreeharsh Patil](https://github.com/shreeharsh-patil).
