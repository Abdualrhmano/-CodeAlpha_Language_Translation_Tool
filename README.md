# Language Translation Tool

A Streamlit application for translating text between languages, detecting the input language, and optionally generating speech audio from the translated result.

## Features

- Source-language selection or automatic language detection.
- Target-language selection from a curated language list.
- Translation through the `googletrans` client.
- Text-to-speech audio generation with gTTS.
- Copy and download-oriented UI helpers.
- Logging and user-facing error handling for network or translation failures.

## Technology

Python, Streamlit, googletrans, gTTS, Requests, and the Python standard library.

## Setup

Python 3.9+ is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open the local address printed by Streamlit (usually `http://localhost:8501`).

## How it works

The application constructs a curated display-name-to-language-code mapping, sends the text to the translation client, and can pass the translated text to gTTS for speech output. Translation and detection require an active network connection and depend on the upstream service's availability and behavior.

## Limitations and privacy

- `googletrans` is an unofficial client and may break when the upstream service changes; it is not a guaranteed commercial translation API.
- Translation quality and language coverage depend on the upstream provider.
- Text entered into the application is sent to an external service for translation. Do not submit confidential, personal, or regulated data unless the provider terms and your data-handling requirements permit it.
- gTTS also relies on an external service and network connectivity.
- The repository does not currently include a test suite or a service-level reliability guarantee.

## License

No license file is currently present.
