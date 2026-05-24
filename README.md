# Supertonic TTS — Home Assistant Local Add-on

Lightning-fast on-device TTS powered by [supertonic-3](https://github.com/supertone-inc/supertonic) (ONNX). Exposes a `/v1/tts` HTTP API on port `7788` — no cloud, no GPU required.

---

## Files
Create the following files via Terminal App on Home Assistant

```
/addons/
  supertonic_tts/
    Dockerfile     ← builds the add-on image (python:3.11-slim + supertonic[serve])
    config.yaml    ← HA add-on manifest (slug, port, arch)
```

> **Note:** The `slug` in `config.yaml` (`supertonic_tts`) must match the folder name exactly.

---

## Installation

### 1. Copy the files

Via Samba or SSH, place both files so your structure matches the tree above.

---

### 2. Open the HA App Store

Go to **Settings → Apps → App Store** (bottom-right button).

---

### 3. Refresh local add-ons

Click the **⋮ menu** (three dots, top right) → **Check for updates**.

Your add-on will appear under a **"Local add-ons"** section at the top of the store.

---

### 4. Install

Click **Supertonic TTS** → **Install**.

HA will build the Docker image from the `Dockerfile`. This takes a few minutes — it runs `pip install supertonic[serve]` inside the container on the Pi.

---

### 5. Start

Once installed, on the add-on page:

- Toggle **Start on boot** → on
- Toggle **Watchdog** → on (auto-restarts if it crashes)
- Click **Start**

---

### 6. Verify it's running

Click the **Log** tab — you should see:

```
INFO:     Started server process
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:7788
```

> **First boot:** Before those lines appear there will be a longer pause while the ~400 MB supertonic-3 model downloads from Hugging Face into `/data/huggingface`. Your Pi needs internet access for this one-time download. After that the add-on runs fully offline. Watch progress in the **Log** tab.

---

### 7. Quick sanity check

Open the **SSH & Web Terminal** add-on (or any terminal) and run:

```bash
curl http://localhost:7788/v1/health
```

Expected response:

```json
{"status": "ok", "model": "supertonic-3", "sample_rate": 44100, ...}
```

That confirms the API is up and reachable from Home Assistant.

---

## Using in Home Assistant

### REST command (`configuration.yaml`)

Add the following to call the TTS API from automations and scripts:

```yaml
rest_command:
  supertonic_tts:
    url: "http://localhost:7788/v1/tts"
    method: POST
    content_type: "application/json"
    payload: >-
      {"text": "{{ text }}", "voice": "{{ voice | default('M1') }}", "lang": "{{ lang | default('en') }}"}
```

Required payload fields: `text`, `lang` (e.g. `en`, `de`, `fr`, `es`, `ja`, `ko`, …), `voice` (`M1`–`M5`, `F1`–`F5`).

### OpenAI-compatible integration

There is also an OpenAI-compatible alias at `/v1/audio/speech`. If you use any HA integration that targets the OpenAI TTS API, just swap its base URL to `http://localhost:7788` — no other changes needed.
