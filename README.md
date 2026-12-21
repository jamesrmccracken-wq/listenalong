# ListenAlong

> **Status (21 December 2026): parked.** `main` is the 18 August 2026 build
> (4 commits, untouched since); this is a personal prototype, not a
> maintained or supported product. A draft hardening PR (#1, November 2026:
> bounded imports, compressed-document safeguards, hosted secret validation,
> password-bound sessions) is **not merged**, so `main` does not have those
> fixes. There are no tests or CI on `main`.
>
> **Before hosting this:** set both `APP_PASSWORD` and a long random
> `APP_SECRET`. On `main`, if `APP_SECRET` is unset the session cookie is
> signed with a known development default from this public repo, so sessions
> can be forged. Narration uses Microsoft's online Edge TTS service
> (`edge-tts`), so document text is sent to that external service to
> generate audio — "private" means password-gated and single-user, not
> fully on-device.

A private audiobook app for your own documents. Import a file or folder, listen anywhere, and follow the highlighted text while it plays.

Hosted on the public internet, so your phone does not need to be on the same Wi‑Fi as your computer.

## Local

```powershell
cd $HOME\listenalong
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

Optional password for local use:

```
APP_PASSWORD=your-password
APP_SECRET=long-random-string
```

## Phone

Open the hosted URL, sign in, then **Add to Home Screen**. Use **Save offline** on a title before a commute if you might lose signal.

## Import

PDF, EPUB, Word, markdown, text, code, zip, or a folder. On iPhone, zip the folder first.
