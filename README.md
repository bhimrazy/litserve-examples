# LitServe Examples

[![CI](https://github.com/bhimrazy/litserve-examples/actions/workflows/ci.yml/badge.svg)](https://github.com/bhimrazy/litserve-examples/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/bhimrazy/litserve-examples/blob/main/LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/bhimrazy/litserve-examples?style=social)](https://github.com/bhimrazy/litserve-examples/stargazers)
[![Discussions](https://img.shields.io/github/discussions/bhimrazy/litserve-examples?label=Start%20Discussion)](https://github.com/bhimrazy/litserve-examples/discussions)

<!-- site:start -->
Self-contained examples of serving AI models with [LitServe](https://github.com/Lightning-AI/litserve), Lightning AI's model serving engine. Each folder serves one model (speech, vision, an LLM or embeddings) and has its own server, client, requirements and README.

## Quick start

Every example runs the same way. With the Whisper speech-to-text API:

```bash
git clone https://github.com/bhimrazy/litserve-examples.git
cd litserve-examples/whisper-stt-api
pip install -r requirements.txt
python server.py
```

The API is now at `http://localhost:8000`. Send it the sample clip:

```bash
curl -X POST "http://localhost:8000/transcribe" -F "audio=@nova.wav"
```

Each example's README covers its endpoint, request format and options.

## Examples

Links to a folder are in this repo. Two examples live in their own repos, and Parler TTS is a Lightning Studio.

### Speech and audio

| Example | What it serves |
|---|---|
| [Whisper STT API](./whisper-stt-api/) | Speech to text with OpenAI Whisper |
| [Parler TTS](https://lightning.ai/bhimrajyadav/studios/deploy-a-speech-generation-api-using-parler-tts-powered-by-litserve) (Lightning Studio) | Text to speech with Parler TTS |
| [Chatterbox TTS](./chatterbox-tts/) | Text to speech with voice cloning and emotion control |

### LLMs and vision-language models

| Example | What it serves |
|---|---|
| [DeepSeek R1](./deepseek-r1/) | DeepSeek-R1-Distill-Qwen-1.5B behind an OpenAI-compatible chat API, with a Streamlit chat app |
| [Llama 3.2 Vision chat](https://github.com/bhimrazy/chat-with-llama-3.2-vision) (own repo) | Chat about images with Llama 3.2 Vision |
| [Qwen2-VL chat](https://github.com/bhimrazy/chat-with-qwen2-vl) (own repo) | Chat about images with Qwen2-VL |

### Embeddings

| Example | What it serves |
|---|---|
| [OpenAI-compatible embeddings](./embeddings-api/) | Text embeddings with `jina-embeddings-v2-small-en` through fastembed, with a batching variant |
| [Jina CLIP v2](./jina-clip-v2/) | Multilingual text and image embeddings |
| [ModernBERT embeddings](./modernbert-embed/) | Text embeddings with `nomic-ai/modernbert-embed-base`, OpenAI-compatible |

### Computer vision

| Example | What it serves |
|---|---|
| [Image recognition](./image-recognition-api/) | Image classification with ResNet-50 on ImageNet classes |
| [RF-DETR object detection](./rfdetr-object-detection/) | Real-time object detection with RF-DETR, COCO classes |

## Learning path

If you are new to serving models, go roughly in this order.

**Start here**

1. [Image recognition](./image-recognition-api/): a simple classifier
2. [Embeddings API](./embeddings-api/): vectors behind an OpenAI-compatible API
3. [Whisper STT](./whisper-stt-api/): a speech API with file uploads

**Next**

1. [ModernBERT embeddings](./modernbert-embed/): a newer text embedding model
2. [Jina CLIP v2](./jina-clip-v2/): text and images in one embedding space
3. [DeepSeek R1](./deepseek-r1/): a streamed chat API

**Larger models**

1. [Chatterbox TTS](./chatterbox-tts/): voice cloning
2. [RF-DETR object detection](./rfdetr-object-detection/): real-time detection
3. [Llama 3.2 Vision chat](https://github.com/bhimrazy/chat-with-llama-3.2-vision): a multimodal LLM

## How an example is built

Each `server.py` defines a `LitAPI` with four steps and hands it to a `LitServer`. The Whisper example, in full:

```python
import tempfile

import litserve as ls
import whisper


class WhisperAPI(ls.LitAPI):
    def setup(self, device):
        # Runs once per worker: load the model
        self.model = whisper.load_model("tiny", device=device)

    def decode_request(self, request):
        # Turn the HTTP request into model input
        with tempfile.NamedTemporaryFile() as temp_file:
            temp_file.write(request["audio"].file.read())
            audio_data = whisper.audio.load_audio(temp_file.name)
        return audio_data

    def predict(self, audio_data):
        return self.model.transcribe(audio_data, language="en")

    def encode_response(self, output):
        # Turn the model output into the HTTP response
        return {"text": output["text"]}


if __name__ == "__main__":
    api = WhisperAPI(api_path="/transcribe")
    server = ls.LitServer(api, timeout=60)
    server.run(port=8000)
```

LitServe adds the rest: the HTTP server, device selection, and options such as batching, streaming and OpenAI-compatible specs, which some examples use.
<!-- site:end -->

## LitServe documentation

- [Getting started](https://lightning.ai/docs/litserve/home/get-started)
- [Installation](https://lightning.ai/docs/litserve/home/install)
- [Features](https://lightning.ai/docs/litserve/features)
- [Speed up serving by 200x](https://lightning.ai/docs/litserve/home/speed-up-serving-by-200x)

## Community

- [Discussions](https://github.com/bhimrazy/litserve-examples/discussions): questions and ideas
- [Issues](https://github.com/bhimrazy/litserve-examples/issues): bugs
- [Ideas](https://github.com/bhimrazy/litserve-examples/discussions/categories/ideas): suggest a new example
- [Lightning AI Discord](https://discord.gg/WajDThKAur): the wider Lightning community

## Contributing

Contributions are welcome. Read the [contributing guidelines](./CONTRIBUTING.md) to get started.

## License

This project is licensed under the [Apache License 2.0](./LICENSE).
