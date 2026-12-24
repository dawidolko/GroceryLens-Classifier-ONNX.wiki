# Deployment

`docker compose up --build` builds one image with ONNX Runtime and publishes port 8000.

| Variable | Default | Meaning |
| --- | --- | --- |
| `MODEL_VARIANT` | `int8` | Which model to load: `fp32` or `int8` |
| `TOP_K` | `3` | Number of classes in the answer |
| `MAX_UPLOAD_MB` | `10` | Largest accepted file |
| `ORT_THREADS` | `2` | Threads of ONNX Runtime |

There is no hosted instance.
