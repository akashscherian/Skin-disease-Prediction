# Skin Disease Prediction (DermaNet + Telegram Bot)

Image-based skin disease classification using a TensorFlow/Keras model trained on the Kaggle **DermaNet** dataset, paired with a Telegram bot interface for real-time inference.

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
