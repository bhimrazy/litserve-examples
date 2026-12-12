<h1 align="center">RF-DETR Object Detection API</h1>
<div align="center">
  <a target="_blank" href="https://lightning.ai/bhimrajyadav/studios/deploy-rf-detr-a-sota-real-time-object-detection-model-using-litserve">
  <img src="https://pl-bolts-doc-images.s3.us-east-2.amazonaws.com/app-2/studio-badge.svg" alt="Open In Studio"/>
</a>
</div>

![Title card: Deploy RF-DETR, a real-time object detection model, using LitServe, with a taxi boxed as "car" and a cat boxed as "cat"](https://github.com/user-attachments/assets/9079e257-a48c-46c1-883e-49516624982e)

<!-- site:start -->
An object detection API for [RF-DETR](https://github.com/roboflow/rf-detr), Roboflow's real-time transformer detector, served with [LitServe](https://github.com/Lightning-AI/LitServe). Post an image and get back the objects it finds: COCO class, confidence and bounding box. RF-DETR predicts boxes directly, with no anchor boxes or non-maximum suppression.

![A busy street with cable cars, cars, a truck, people and traffic lights, each in a labelled box with its class and confidence](street_annotated.jpg)

*`street.jpg` after a request: the client draws the returned boxes and labels.*

## Features

- RF-DETR Base with COCO weights: 80 object classes
- One endpoint, `POST /predict`: send an image, get JSON
- A Python client that saves an annotated copy of the image
- Dockerfiles for local and production images

## Quick start

Needs Python 3.10 or later.

```bash
git clone https://github.com/bhimrazy/litserve-examples.git
cd litserve-examples/rfdetr-object-detection
pip install -r requirements.txt
python server.py
```

The server listens on `http://localhost:8000`, and the model weights download on first start.

## Usage

Send the image as a multipart form field named `request`:

```bash
curl -X POST "http://localhost:8000/predict" \
  -F "request=@sample.jpeg"
```

Or use the client, which also saves `<image>_annotated.jpg` next to the input:

```bash
python client.py --image sample.jpeg
```

The response lists each detection. `class_id` is the COCO category ID, and `bbox` is `[x1, y1, x2, y2]` in pixels. The values below show the shape, not real output:

```json
{
    "detections": [
        {
            "class_id": 1,
            "class_name": "person",
            "confidence": 0.98,
            "bbox": [50.0, 100.0, 200.0, 400.0]
        },
        {
            "class_id": 3,
            "class_name": "car",
            "confidence": 0.92,
            "bbox": [300.0, 150.0, 500.0, 300.0]
        }
    ]
}
```

## Resources

- [RF-DETR on GitHub](https://github.com/roboflow/rf-detr) and [Roboflow's announcement](https://blog.roboflow.com/rf-detr/)
- [LitServe](https://github.com/Lightning-AI/LitServe)
- [COCO dataset](https://cocodataset.org/#home)
<!-- site:end -->

## Contributing

Contributions are welcome. See the [contributing guidelines](../CONTRIBUTING.md).

## License

This project is licensed under the [Apache License 2.0](../LICENSE).
