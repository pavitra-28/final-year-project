# Fine-Tuning Open-Source Language Models for Text Classification

This project explores the application of open-source language models for sentiment analysis and text classification. It investigates how different prompting strategies, fine-tuning techniques, and data augmentation methods can improve model performance on sentiment classification tasks.

The project initially evaluates **zero-shot and few-shot prompting using FLAN-T5**, followed by supervised fine-tuning of transformer-based models such as **RoBERTa and DistilBERT**. Parameter-Efficient Fine-Tuning (PEFT) techniques are also explored to optimize the fine-tuning process while reducing computational requirements.

The implementation includes:
- **Zero-Shot & Few-Shot Learning:** Evaluating FLAN-T5 models using different prompting strategies.
- **Model Fine-Tuning:** Fine-tuning RoBERTa and DistilBERT for sentiment classification.
- **Data Augmentation:** Expanding training data to improve model generalization.
- **PEFT:** Exploring parameter-efficient fine-tuning techniques.
- **Explainable AI:** Using LIME to identify influential words behind model predictions.
- **Model Evaluation:** Comparing model performance using accuracy, F1-score and explainability metrics, including fidelity and stability.

### Dataset

The primary dataset used is **Sentiment140**, containing 1.6 million tweets labelled for sentiment classification.

Dataset link: https://www.kaggle.com/datasets/kazanova/sentiment140

The project also includes experiments using the TweetEval sentiment dataset.

### Technologies Used
Python, PyTorch, Hugging Face Transformers, FLAN-T5, RoBERTa, DistilBERT, PEFT, LIME, Scikit-learn, Pandas and NLP libraries.

**Objective:** To investigate how fine-tuning, prompting strategies and explainability techniques can improve the performance, efficiency and interpretability of open-source language models for text classification.
