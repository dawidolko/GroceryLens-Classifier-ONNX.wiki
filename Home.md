# GroceryLens

![GroceryLens: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/GroceryLens-Classifier-ONNX/images/banner.jpg)

Recognises groceries on a phone photo: fruit, vegetables and packaged products. The plan of the project is a PyTorch model trained by transfer learning, exported to ONNX, quantised to INT8 and served by FastAPI in a Docker image without PyTorch. A photo that fits no known product gets the answer `unknown`.

It is a course project in image analysis at the University of Rzeszów, 2026/2027. The README and the documents are in Polish.

## Features

- 81 classes of fruit, vegetables and packaged products in 43 groups
- An answer of `unknown` for a photo that fits no known product
- An HTTP API in FastAPI, in a Docker image that carries ONNX Runtime and no PyTorch
- The dataset is in the repository, so nothing has to be downloaded

## State

**In progress.** The dataset, the API, the preprocessing and the Docker image are ready. The trained model is not in the repository yet, so the API stops at the start with a message that says so. The stages are ticked off in the [README](https://github.com/dawidolko/GroceryLens-Classifier-ONNX#etapy-projektu).

## Dataset

[Grocery Store Dataset](https://arxiv.org/abs/1901.00711): 5 421 photos taken with a phone in 18 shops, 81 classes in 43 groups. A copy is in the repository under its MIT licence, © 2019 Marcus Klasson. The published reference result is 84.0% accuracy with a fine-tuned DenseNet-169.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture|Architecture]]
- [[Deployment|Deployment]]
- [[Support|Support]]

Dataset licence: [MIT](https://github.com/dawidolko/GroceryLens-Classifier-ONNX/blob/main/data/GroceryStoreDataset/LICENSE), © 2019 Marcus Klasson
