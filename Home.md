# Kokoro TTS Flask Application

A Flask web application for text-to-speech synthesis using the Kokoro-82M model.

## Features

- Web-based TTS interface
- RESTful API endpoint for programmatic access
- Support for multiple voices
- Real-time audio generation

## Requirements

- Python 3.10 (Python 3.11-3.12 also supported)
- See `requirements.txt` for dependencies

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd kokoro-80.py
```

2. Create a virtual environment:
```bash
python -m venv .venv
# On Windows
.venv\Scripts\activate
# On Linux/Mac
source .venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the Flask application:
```bash
python kokoro-80.py
```

The application will be available at:
- **Local**: http://localhost:5001
- **Network**: http://0.0.0.0:5001

### Web Interface

Open your browser and navigate to http://localhost:5001. Enter text in the textarea and click "Generate Speech" to synthesize audio.

### API Endpoint

POST to `/tts` with text data:

**Form data:**
```bash
curl -X POST http://localhost:5001/tts \
  -F "text=Hello, this is a test"
```

**JSON:**
```bash
curl -X POST http://localhost:5001/tts \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, this is a test"}'
```

Response: Audio WAV file

## GitHub Actions CI/CD

This repository includes a GitHub Actions workflow (`.github/workflows/python-app.yml`) that:

- Runs on pushes and pull requests to `main`/`master` branches
- Tests with Python 3.10
- Lints code with flake8
- Validates imports and syntax

### Deployment Options

The workflow includes commented-out deployment options for:
- Railway
- Render
- Heroku

To enable deployment, uncomment the relevant section and add the required secrets to your GitHub repository.

## Development

### Linting

The project uses flake8 for linting. Configuration is in `.flake8`.

Run linting locally:
```bash
pip install flake8
flake8 .
```

## License

MIB

