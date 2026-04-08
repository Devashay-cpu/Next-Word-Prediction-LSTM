## LSTM Model Results and Limitations

This project implements a Next Word Prediction model using LSTM.
The model is trained on a 10k mixed conversational dataset.

### Sample Outputs

Input: `i am`
Output: `i am going to college for learning`

Input: `machine learning`
Output: `machine learning is about data and models`

Input: `python is`
Output: `python is used for building ai systems`

### Observed Issues

While testing the LSTM model, the following issues were observed:

* Some words repeat multiple times (e.g., "data data data")
* Some sentences are grammatically incorrect
* Some outputs lack semantic meaning
* Sentence structure is not always coherent

### Why This Happens

These issues occur because:

* LSTM predicts only the **next word**, not the full sentence
* Dataset size is relatively small (~10k sentences)
* No attention mechanism is used
* Model does not understand grammar rules
* No transformer-based context modeling

LSTM models are limited in capturing long-range dependencies in text generation tasks.

### Improvement Plan

To overcome these limitations, I implemented:

1. Bidirectional LSTM
2. Transformer-based Next Word Predictor (Mini GPT)

The Transformer model significantly improved sentence coherence and reduced repetition.
