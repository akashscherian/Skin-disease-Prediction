# Skin Disease Prediction (DermaNet + Telegram Bot)

A two-class skin image classifier (fungal infections vs. urticaria/hives) with a Telegram bot: send a photo, get a prediction. It fine-tunes **InceptionV3** on two classes of the Kaggle **DermaNet** dataset.

**Result:** 86% validation accuracy, but the model labelled all 378 validation images as fungal. It got all 325 fungal images right and all 53 hives images wrong, so 86% is just the share of the larger class. See the confusion matrix in the notebook. It was trained on 1,512 images.

> Learning project only. It knows only two conditions, does not reliably tell them apart, and must not be used for medical advice.

---

## How It Works

1. **Model Training (`ML_Model.ipynb`):** Trains a Keras image classification model on DermaNet skin condition images and saves the trained model locally (`model_test.keras`).
2. **Telegram Bot Interface (`telegram_bot_interface_new.py`):** Accepts user-submitted photos on Telegram, preprocesses the image (`300x300`), runs inference with the saved Keras model, and replies with the predicted condition.

---

## Repository Structure

```text
Skin-disease-Prediction/
├── ML_Model.ipynb                   # Model training notebook (DermaNet dataset)
├── telegram_bot_interface_new.py    # Telegram bot inference script
└── README.md
```

---

## Setup & Usage

1. Train or place your saved Keras model (`model_test.keras`) in the project directory.
2. Install dependencies:
   ```bash
   pip install python-telegram-bot tensorflow numpy pillow
   ```
3. Set your Telegram bot token as an environment variable and run the bot:
   ```bash
   export TELEGRAM_BOT_TOKEN="your-bot-token"
   python telegram_bot_interface_new.py
   ```
