# Animal-faces-classification
This project implements a Multi-Image Classification model using PyTorch to identify animal faces (Cats, Dogs, and Wildlife). It features a custom data pipeline with Label Encoding, image transformations, and a deep learning architecture trained on the Animal Faces dataset from Kaggle.
🐾 Animal Faces Multi-image Classification
This project implements a deep learning pipeline using PyTorch to classify animal faces into three categories: Cats, Dogs, and Wildlife. It handles everything from dataset acquisition to real-time image prediction.

🚀 Project Overview
The core objective of this project is to build a robust image classifier capable of distinguishing between different animal groups using the Animal Faces dataset. The workflow includes data ingestion via the Kaggle API, custom dataset class construction, and a training loop designed for multi-class classification.

🛠️ Tech Stack
Deep Learning Framework: PyTorch

Data Augmentation & Vision: Torchvision

Data Processing: NumPy, Pandas, Scikit-learn (LabelEncoder)

Imaging Library: PIL (Pillow)

Environment: Google Colab / Jupyter Notebook

📂 Dataset Details
The model is trained on the Animal Faces dataset, which is automatically fetched from Kaggle:

Classes: Cat, Dog, Wildlife.

Processing: Images are resized, converted to RGB, and normalized to ensure consistent input for the neural network.

⚙️ Key Modules
1. Data Ingestion
The notebook includes a pre-configured block to download the dataset using Kaggle credentials and extract the contents into a local directory.

2. Custom Dataset Pipeline
A custom Dataset class is implemented to:

Read image paths from the directory structure.

Apply torchvision.transforms for resizing and tensor conversion.

Utilize LabelEncoder to map text labels to numerical indices for training.

3. Training Logic
The project defines a training loop that iterates through data batches, calculates loss, and updates model weights to minimize classification error.

4. Inference & Prediction
A dedicated predict_image function is provided to test the model on new, unseen images. This function:

Loads and converts the image to RGB.

Applies the same transformations used during training.

Passes the image through the model.

Uses inverse_transform to return the human-readable label (e.g., "Dog").

📝 How to Use
Environment Setup: Provide your Kaggle API credentials when prompted in the notebook to download the data.

Preprocessing: Run the cell defining the transform object to set up resizing and normalization parameters.

Training: Execute the model training cells to fit the neural network to the animal face data.

Testing: Call the predict_image() function with the path to any local image to see the model's prediction.
