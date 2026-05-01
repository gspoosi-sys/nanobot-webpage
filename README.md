# nanobot-webpage

Simple webpage served by nanobot 🐈 on port 9443, exposed via nginx reverse proxy on 443.

## Architecture

```
Internet ──► nginx (443) ──► nanobot-webpage (9443)
```

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Start the app
python app.py
# or
python -m uvicorn app:app --host 127.0.0.1 --port 9443

# 3. Install nginx and copy config
sudo apt install nginx
sudo cp nginx/nanobot-webpage.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/nanobot-webpage.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

## Systemd Service

```bash
sudo cp nanobot-webpage.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nanobot-webpage
```

## Files

| File | Purpose |
|------|---------|
| `app.py` | FastAPI app serving the webpage on port 9443 |
| `templates/index.html` | Main webpage |
| `static/style.css` | Stylesheet |
| `requirements.txt` | Python dependencies |
| `nginx/nanobot-webpage.conf` | Nginx reverse proxy config |
| `nanobot-webpage.service` | systemd service for the app |
