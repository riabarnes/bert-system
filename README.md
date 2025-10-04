BERT Attention Visualization (Explainable NLP)

This project demonstrates how to visualize attention weights from a pretrained BERT model (bert-base-uncased).
Attention visualization helps us understand which words in a sentence influence each other, making NLP models more interpretable.

📌 Features

Uses Hugging Face Transformers (bert-base-uncased).

Extracts attention weights from BERT layers and heads.

Visualizes attention as heatmaps using Matplotlib/Seaborn.

Allows users to input custom sentences for visualization.

Demonstrates explainable AI in NLP.

⚙️ Installation

Make sure you have Python 3.8+ installed. Then run:

pip install torch transformers matplotlib seaborn

▶️ Usage

Run the script:

python bert_attention_visualization.py


It will:

Load a pretrained BERT model.

Tokenize a sample input sentence.

Extract attention scores from each layer and head.

Plot heatmaps showing word-to-word attention.

📊 Example Output

For the sentence:

The cat sat on the mat.


The model might show high attention between "cat" ↔ "sat" and "mat" ↔ "sat", highlighting syntactic and semantic relations.

📁 Project Structure
├── bert_attention_visualization.py   # Main script
├── README.md                         # Project documentation

🚀 Future Improvements

Build a Streamlit app for interactive attention visualization.

Compare attention patterns across different transformer models.

Add layer selection for deeper analysis.

📖 References

Hugging Face Transformers

BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding (Devlin et al., 2019