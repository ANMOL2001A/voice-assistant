# Voice Assistant

This project is a voice-based assistant that answers questions based on the information contained in a provided set of documents.

## Setup

1.  **Install System Dependencies:**
    You may need to install `portaudio` for microphone access.
    - On Debian/Ubuntu: `sudo apt-get install portaudio19-dev`
    - On Mac: `brew install portaudio`

2.  **Create a Virtual Environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install Python Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up Environment Variables:**
    - Get a free API key from [Groq](https://console.groq.com/keys) and add it to the `.env` file.

## Usage

1.  **Ingest Data:**
    First, run the ingestion script to process your documents and load them into the vector database.
    ```bash
    python ingest.py
    ```

2.  **Run the Assistant:**
    Start the voice assistant application.
    ```bash
    python app.py
    ```
    The assistant will say "Listening..." when it's ready for your query.
# voice-assistant
