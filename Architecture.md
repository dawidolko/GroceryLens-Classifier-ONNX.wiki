# Architecture

```text
photo -> preprocessing (Pillow, NumPy) -> ONNX Runtime -> top classes or "unknown"
```

| Folder | What it holds |
| --- | --- |
| [`api/`](https://github.com/dawidolko/GroceryLens-Classifier-ONNX/tree/main/api) | FastAPI app and preprocessing without PyTorch |
| [`data/`](https://github.com/dawidolko/GroceryLens-Classifier-ONNX/tree/main/data) | The dataset |
| [`docker/`](https://github.com/dawidolko/GroceryLens-Classifier-ONNX/tree/main/docker) | Dockerfile |
| [`docs/`](https://github.com/dawidolko/GroceryLens-Classifier-ONNX/tree/main/docs) | Dataset, plan, decisions, use of AI |
| `models/`, `notebooks/`, `src/`, `tests/` | Model files, training, export and tests as they are finished |

`POST /predict` answers with `label`, `unknown_threshold` and `top_k`. A wrong file type gives 415, a broken image 400 and a file over the limit 413.

The reasons behind the choices are in the [decision log](https://github.com/dawidolko/GroceryLens-Classifier-ONNX/blob/main/docs/DECISIONS.md).
