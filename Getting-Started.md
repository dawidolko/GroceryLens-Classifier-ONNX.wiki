# Getting Started

```bash
git clone https://github.com/dawidolko/GroceryLens-Classifier-ONNX.git
cd GroceryLens-Classifier-ONNX
./start.sh            # Windows: start.bat
```

`start.sh` runs `docker compose up --build`; with the argument `local` it uses a `.venv` instead of Docker. Until the model files are in `models/`, the API reports that they are missing.

With a model in place the API is at http://localhost:8000 and its documentation at http://localhost:8000/docs:

```bash
curl http://localhost:8000/health
curl http://localhost:8000/model-info
curl -F "file=@data/GroceryStoreDataset/test/Fruit/Banana/Banana_001.jpg" http://localhost:8000/predict
```

## Work on the code

Python 3.12 is recommended.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python tools/check_dataset.py          # checks the copy of the dataset
```
