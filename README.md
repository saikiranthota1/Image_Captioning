Please find dataset for captions : https://drive.google.com/drive/folders/1Cku217q3PKGgwzD3wrD4n0oqN7ttXVf2?usp=sharing
Please find data for images  here : https://drive.google.com/drive/folders/1bGcjCnPMJVirfXn6F1rVuGsNt9WeLnT1?usp=sharing


# Image Captioning App

This project implements an **Image Captioning System** using **VGG16 + LSTM**. It extracts image features using a pre-trained VGG16 model and generates captions with an LSTM-based decoder.

---

## 🔹 Project Overview

1. **Feature Extraction**: Preprocess images and extract 4096-dimensional features from VGG16 (without the classification layer). Features are saved for faster training.
2. **Text Preparation**: Clean and standardize captions by:
   - Lowercasing
   - Removing punctuation
   - Removing numeric and single-character tokens
   - Adding `startseq` and `endseq` tokens
3. **Model Training**: An LSTM-based caption generator is trained on the pre-extracted image features and cleaned captions.
4. **Evaluation**: Model is evaluated using BLEU scores (1-4).
5. **Prediction**: Generate captions for new images by extracting VGG16 features and passing them to the trained model.

---

## 📁 Folder Structure

project-root/
├── app.py # Streamlit app
├── features.pkl # Pre-extracted VGG16 image features
├── descriptions.txt # Cleaned captions
├── caption_model.keras # Trained captioning model
├── tokenizer.pkl # Fitted tokenizer
├── requirements.txt
├── Flickr8k_Dataset/ # Folder containing test images
└── README.md


---

## ⚡ Setup Instructions



```bash
1. Clone the repository
git clone https://github.com/saikiranthota1/Image_Captioning.git
cd Image_captioning

2. **Install dependencies**:

pip install -r requirements.txt


Check pre-trained files:

caption_model.keras (trained LSTM model)

features.pkl (pre-extracted image features)

tokenizer.pkl (tokenizer)

descriptions.txt (cleaned captions)

If these files are missing, run the feature extraction, text preprocessing, and model training scripts first.

🚀 Running Locally with Streamlit

Run the Streamlit app:

streamlit run app.py


The app will open in your browser (default http://localhost:8501).


Upload an image to generate a caption.
