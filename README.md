# Image Classification using Transfer Learning (Deployed with Flask API)

This project demonstrates the deployment of a **Transfer Learning-based Image Classification model** using Flask. The trained PyTorch model is served as a REST API that accepts image inputs and returns predicted class labels.

The model was fine-tuned using a pre-trained ResNet18 architecture and deployed for real-time inference.

---

## Project Overview

The objective of this project is to deploy a trained deep learning image classification model as a web API for real-time predictions.

The deployment includes:

* Loading the trained PyTorch model (`best_model.pth`)
* Defining image preprocessing transformations
* Creating a Flask API endpoint (`/predict`)
* Accepting image uploads via POST request
* Returning predicted class ID and class name in JSON format

The model is capable of classifying images into predefined categories.

---

## Model Details

The deployed model:

* Uses a pre-trained **ResNet18** backbone
* Fine-tuned for custom image classification
* Trained using Cross-Entropy Loss
* Optimized using Stochastic Gradient Descent (SGD)
* Saved as `best_model.pth`

The model runs on:

* GPU (if available)
* CPU (fallback option)

---

## Dataset / Classes

The deployed model predicts the following classes:

* ants
* bees

Class mapping is loaded from `image_class_index.json`.

This is a supervised binary classification problem.

---

## Original Training Notebook

The complete training workflow (data loading, transfer learning implementation, model training, and evaluation) is available in the original notebook repository:

🔗 [**GitHub Repository ↗**](https://github.com/kavyagarlapati/Image-Classification-using-Transfer-Learning)

---

## API Endpoint

### Endpoint:

`POST /predict`

### Request:

* Form-data with key: `file`
* Value: Image file (JPG/PNG)

### Response (JSON):

```
{
  "class_id": "0",
  "class_name": "ants"
}
```

---

## Image Preprocessing

The following transformations are applied before inference:

* Resize to 255
* Center Crop to 224×224
* Convert to Tensor
* Normalize using ImageNet mean and standard deviation

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* Flask
* PIL
* JSON

---

## How to Run

1. Ensure `best_model.pth` and `image_class_index.json` are in the same directory.
2. Run the Flask script:

   ```
   python flask_api.py
   ```
3. Send a POST request to:

   ```
   http://127.0.0.1/predict
   ```

---

## Training Credit

This project was completed as part of the **Machine Learning Training Program conducted by Codinza**.

**Learning Outcomes:**

* Understood model deployment using Flask
* Converted a trained PyTorch model into an API
* Implemented image preprocessing for inference
* Handled real-time predictions using REST API
* Integrated deep learning models with web frameworks

---

## Author

Kavya Garlapati || Developer || [LinkedIn ↗](https://www.linkedin.com/in/kavya-garlapati/)
