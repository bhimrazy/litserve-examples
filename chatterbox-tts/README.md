<h1 align="center">Chatterbox TTS API powered by LitServe</h1>
<div align="center">
<a target="_blank" href="https://lightning.ai/bhimrajyadav/studios/build-a-production-ready-tts-api-with-chatterbox-powered-by-litserve">
  <img src="https://pl-bolts-doc-images.s3.us-east-2.amazonaws.com/app-2/studio-badge.svg" alt="Open In Studio"/>
</a>
</div>

![Title card: Build a production-ready TTS API with Chatterbox by Resemble AI, using LitServe](https://github.com/user-attachments/assets/dfa9d07b-b293-441b-be31-375d997116ef)

<!-- site:start -->
A text-to-speech API built on Resemble AI's [Chatterbox](https://huggingface.co/ResembleAI/chatterbox) model and served with [LitServe](https://github.com/Lightning-AI/litserve). Send text, get a WAV file back. Add a short reference clip to speak in that voice.

## Features

- Zero-shot voice cloning from a reference clip, sent as base64 or a URL
- Emotion control with `exaggeration`, and pacing with `cfg`
- One endpoint, `POST /speech`, that returns `audio/wav`
- A command-line client that can play the result
- Runs on CUDA, Apple MPS or CPU, picked automatically

## Quick start

```bash
git clone https://github.com/bhimrazy/litserve-examples.git
cd litserve-examples/chatterbox-tts
pip install -r requirements.txt
python server.py
```

The server listens on `http://localhost:8000`. In a second terminal:

```bash
python client.py --text "Hello from Chatterbox!" --play
```

## Usage

### Command-line client

```bash
# Text to speech, saved to output.wav
python client.py --text "Deploy any AI model, Lightning fast. Focus on models, not serving infrastructure."

# Speak in the voice of a reference clip
python client.py --text "Clone my voice!" --audio-prompt reference.wav

# More expressive, and play it when done
python client.py --text "Excited speech!" --audio-prompt reference.wav --cfg 0.3 --exaggeration 0.7 --play
```

| Option | Default | Meaning |
|---|---|---|
| `--text` | | Text to synthesize (needed) |
| `--audio-prompt` | | Reference audio file for voice cloning; the client sends it as base64 |
| `--output`, `-o` | `output.wav` | Where to save the audio |
| `--play` | off | Play the audio after it is saved |
| `--exaggeration` | `0.5` | Emotion intensity, 0.0 to 1.0 |
| `--cfg` | `0.5` | CFG weight, 0.0 to 1.0 |
| `--temperature` | `0.8` | Sampling temperature, 0.0 to 1.0 |

### HTTP API

`POST /speech` takes JSON and returns a WAV file.

| Field | Default | Meaning |
|---|---|---|
| `text` | | Text to synthesize, 1 to 500 characters (required) |
| `audio_prompt` | none | Reference audio for voice cloning: a base64 string or an `http(s)` URL |
| `exaggeration` | `0.5` | Emotion intensity, 0.0 to 1.0 |
| `cfg` | `0.5` | CFG weight, 0.0 to 1.0; affects pacing (see Tips) |
| `temperature` | `0.8` | Sampling temperature, 0.0 to 1.0 |

```python
import requests

url = "http://127.0.0.1:8000/speech"
data = {
    "text": "Hello! This is a test of the Chatterbox TTS API.",
    "exaggeration": 0.5,
    "cfg": 0.5,
    "temperature": 0.8,
}

response = requests.post(url, json=data)
response.raise_for_status()

with open("output.wav", "wb") as f:
    f.write(response.content)
```

Voice cloning with a local file, sent as base64:

```python
import base64

with open("reference.wav", "rb") as f:
    audio_base64 = base64.b64encode(f.read()).decode("utf-8")

data = {
    "text": "This will sound like the reference speaker!",
    "audio_prompt": audio_base64,
    "exaggeration": 0.6,
    "cfg": 0.4,
}

response = requests.post(url, json=data)
```

Or pass a URL, and the server downloads the clip:

```python
data = {
    "text": "Voice cloning from a URL.",
    "audio_prompt": "https://example.com/reference.wav",
}
```

### Tips

- The defaults (`exaggeration=0.5`, `cfg=0.5`) work well for most text.
- If the reference speaker talks fast, lower `cfg` to about `0.3`.
- For expressive or dramatic speech, lower `cfg` to about `0.3` and raise `exaggeration` to `0.7` or more. Higher `exaggeration` speeds speech up; a lower `cfg` evens it out.

## Model

- [ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox), 0.5B parameters, Llama backbone, MIT license
- Trained on 0.5M hours of cleaned audio
- Outputs carry Resemble AI's watermark
<!-- site:end -->

## Contributing

Contributions are welcome. See the [contributing guidelines](../CONTRIBUTING.md).

## License

This example is licensed under the Apache License 2.0; see [LICENSE](../LICENSE). The Chatterbox model is MIT licensed.

## Acknowledgments

- [Chatterbox TTS](https://huggingface.co/ResembleAI/chatterbox) by Resemble AI
- [LitServe](https://github.com/Lightning-AI/litserve) by Lightning AI
