# CS5760: Natural Language Processing - Homework 4

**Student Name:** Katta Siva Teja  
**Student ID:** 700774274  
**University:** University of Central Missouri  

---

## 📝 Homework Overview
This repository contains the solutions for Homework 4, focusing on the implementation and theoretical understanding of Recurrent Neural Networks (RNNs) and Transformers using PyTorch.


## 💻 Part II: Programming Tasks

### 1. Character-Level RNN (Language Model)
A character-level LSTM model trained to predict the next character in a sequence.
* **Key Features:** Implementation of Teacher Forcing and Temperature-based sampling.
* **Reflection:** * **Sequence Length:** Longer sequences help the model learn longer words but increase training time.
    * **Hidden Size:** Increasing hidden units allows the model to learn more complex patterns.
    * **Temperature:** Lowering temperature (e.g., 0.7) makes the text more structured; raising it (e.g., 1.2) increases randomness/gibberish.

### 2. Mini Transformer Encoder
A custom implementation of a Transformer Encoder block for sentence processing.
* **Components:** Sinusoidal Positional Encoding, Multi-head Attention (4 heads), and Add & Norm residual layers.
* **Output:** Generates contextual embeddings and an attention heatmap visualization.

### 3. Scaled Dot-Product Attention
A functional implementation of the Scaled Dot-Product Attention mechanism.
* Verified the importance of the scaling factor $\sqrt{d_k}$ to maintain numerical stability during the softmax operation.

---

## 🚀 How to Run
1. **Install Dependencies:**
   ```bash
   pip install torch matplotlib numpy
