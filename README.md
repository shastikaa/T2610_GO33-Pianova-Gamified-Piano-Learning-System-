# T2610_GO33-Pianova-Gamified-Piano-Learning-System-

## Why it may not work on another laptop

This project includes local virtual environment folders such as `venv/` and `.venv/`.
Those folders are machine-specific and contain references to the Python installation on the computer where they were created, so they should not be copied and reused on a different laptop.

This app also depends on Python packages that must be installed on the other machine.

## Run on another laptop

1. Install Python 3.11 or newer.
2. Open the project folder in a terminal.
3. Create a fresh virtual environment:

```powershell
py -m venv .venv
```

4. Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

5. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

6. Start the app:

```powershell
python app.py
```

7. Open this address in the browser on the same laptop:

```text
http://127.0.0.1:5000
```

## If you want another laptop on the same Wi-Fi to open it

The Flask development server only listens on the current computer by default.
If you want your friend to open the app from a different laptop on the same network, run Flask so it listens on all interfaces:

```powershell
flask --app app run --host=0.0.0.0 --port=5000
```

Then open `http://YOUR-IP-ADDRESS:5000` on the other laptop.

## Publish checklist (OTP + auth)

Use `.env.example` as the template for your host environment variables.
Do not commit real secrets to `.env`.

Before deploying, set these environment variables in your hosting panel:

- `PIANOVA_SECRET_KEY`: long random string for Flask sessions.
- `FLASK_DEBUG=0`: keep debug mode off in production.
- `PIANOVA_ADMIN_PASSWORD`: strong admin password (required for admin login).
- `PIANOVA_SMTP_USER`: your sender email (example: Gmail).
- `PIANOVA_SMTP_PASSWORD`: app password (for Gmail, use Google App Password).
- `PIANOVA_SMTP_FROM`: sender address shown in OTP emails.
- `PIANOVA_SMTP_HOST` and `PIANOVA_SMTP_PORT` if not using defaults.
- `PIANOVA_SMTP_USE_TLS=1` only when your SMTP provider requires STARTTLS.
- `PIANOVA_ALLOW_LOCAL_OTP_FALLBACK=0`: do not show OTP codes on the page in production. Set to `1` only for temporary demos when email delivery is blocked.
- `PIANOVA_SECURE_COOKIES=1` when serving over HTTPS.
- If your host blocks SMTP and shows `[Errno 101] Network is unreachable`, use Resend instead: set `PIANOVA_RESEND_API_KEY` and optionally `MAIL_FROM=Pianova <noreply@pianova.my>`. When `PIANOVA_RESEND_API_KEY` is present, the app sends OTP through Resend over HTTPS instead of Gmail SMTP.
- Auth API origins are explicitly allowlisted for `https://pianova.my`, `https://www.pianova.my`, and `https://t2610-go33-pianova-gamified-piano.onrender.com`. If additional origins are needed, add them to `PIANOVA_AUTH_ALLOWED_ORIGINS` as a comma-separated list.

Optional OTP tuning:

- `PIANOVA_AUTH_CODE_TTL_SECONDS` (default `300`)
- `PIANOVA_AUTH_CODE_RESEND_SECONDS` (default `30`)
- `PIANOVA_AUTH_CODE_MAX_ATTEMPTS` (default `5`)

Notes:

- OTP codes and successful email verifications are stored in SQLite, so the signup/reset step is not lost when a worker changes or restarts.
- If you deploy multiple app instances with separate storage, use a shared database/Redis for OTP consistency.
- If the page says email delivery failed after publishing, check your hosting platform's environment variables. Your local `.env` file is not automatically uploaded. For Gmail, `PIANOVA_SMTP_PASSWORD` must be a Google App Password, not your normal Gmail password.

## Production run command

Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

Run with a production server:

```powershell
waitress-serve --listen=0.0.0.0:5000 wsgi:app
```
