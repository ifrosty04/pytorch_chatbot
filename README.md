# Simple PyTorch & NLTK Chatbot

This is a simple, intent-based chatbot built with PyTorch and NLTK. It reads a list of intents and patterns from `intents.json`, trains a neural network to classify user input, and provides a relevant response.

## Features

* **Intent Classification:** Uses a feed-forward neural network to classify user messages into predefined tags (e.g., "greeting", "goodbye").
* **Bag-of-Words:** Uses a bag-of-words model to vectorize input sentences.
* **Function Mapping:** Can map specific intents (like "stocks") to Python functions.
* **JSON-Based:** Intents and responses are easily customizable by editing `intents.json`.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
    cd YOUR_REPOSITORY_NAME
    ```

2.  **Create a virtual environment (Recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Download NLTK data:**
    You need to download the `punkt` and `wordnet` packages for NLTK's tokenizer and lemmatizer. Run this command in your terminal:
    ```bash
    python -c "import nltk; nltk.download('punkt'); nltk.download('wordnet')"
    ```

## Usage

To run the chatbot, simply run the `main.py` script.

```bash
python main.py