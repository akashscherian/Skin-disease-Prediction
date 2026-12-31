# Skin Disease Prediction

A Telegram bot that takes a skin photo and replies with one of two conditions, fungal infection or hives, using an image classifier. The classifier didn't learn to tell them apart, and this page explains how I know.

**Result:** the model labelled all 378 validation images as fungal. It got all 325 fungal images right and all 53 hives images wrong. The confusion matrix is in the [notebook](ML_Model.ipynb).

This is a learning project. Don't use it for medical advice.

## How it works

1. `ML_Model.ipynb` fine-tunes InceptionV3 on two classes of the DermNet image dataset from Kaggle (1,512 training images) and saves the model as `model_test.keras`.
2. `telegram_bot_interface_new.py` receives a photo, resizes it to 300 x 300, runs the model and sends back the predicted condition.

## Run it

The dataset and the trained model aren't in this repo, so you have to train first.

1. Put the training images in `train2/` and the validation images in `test2/`, with one folder per class.
2. Install the packages and run the notebook:
   ```bash
   pip install notebook tensorflow matplotlib scikit-learn scipy numba pillow
   jupyter notebook ML_Model.ipynb
   ```
3. Create a bot with Telegram's BotFather, then start it:
   ```bash
   pip install python-telegram-bot
   export TELEGRAM_BOT_TOKEN="your-bot-token"
   python telegram_bot_interface_new.py
   ```

## Limits

- The classes are unbalanced (325 to 53 in the validation set), so always answering "fungal" looks good on overall accuracy. Balanced classes or class weights would be the first thing to try.
- It only knows two conditions and gives one of them for any photo, even one without skin in it.
