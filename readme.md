# Recurrent Neural Network (RNN)

This repository contains theoretical concepts and implementation details of **Recurrent Neural Networks (RNNs)** used in Deep Learning for handling sequential and time-dependent data.

---

#  Introduction : 

Recurrent Neural Networks (RNNs) are neural networks designed for sequential data where previous outputs influence future predictions.

Unlike traditional neural networks, RNNs contain loops that allow information to persist across time steps.

RNNs are widely used in:

- Natural Language Processing (NLP)
- Speech Recognition
- Chatbots
- Machine Translation
- Time Series Forecasting
- Sentiment Analysis

---

#  Types of RNN

## 1. Simple RNN

A basic recurrent neural network where output from the previous step is fed into the current step.

###  Advantages

- Easy to understand and implement
- Suitable for small sequential tasks
- Requires fewer computational resources

###  Applications

- Basic text classification
- Language modeling
- Small time-series prediction

###  Limitations

- Suffers from vanishing gradient problem
- Cannot remember long-term dependencies

---

## 2. Long Short-Term Memory (LSTM)

LSTM is an advanced type of RNN designed to solve the vanishing gradient problem.

It uses:

- Forget Gate
- Input Gate
- Output Gate

to retain important information for longer durations.

###  Advantages

- Handles long-term dependencies
- Better memory retention
- High accuracy for sequential tasks

###  Applications

- Machine Translation
- Speech Recognition
- Text Generation
- Stock Price Prediction
- Chatbots

###  Limitations

- Computationally expensive
- Training takes more time

---

## 3. Gated Recurrent Unit (GRU)

GRU is a simplified version of LSTM with fewer gates.

It combines:

- Forget Gate
- Input Gate

into a single update gate.

###  Advantages

- Faster training than LSTM
- Less complex architecture
- Good performance on smaller datasets

###  Applications

- Sentiment Analysis
- Recommendation Systems
- Speech Processing
- Sequence Prediction

###  Limitations

- Slightly less powerful than LSTM for very complex tasks

---

## 4. Bidirectional RNN (BRNN)

Bidirectional RNN processes data in both forward and backward directions.

###  Advantages

- Captures past and future context
- Improves sequence understanding

###  Applications

- Named Entity Recognition (NER)
- Speech Recognition
- NLP Tasks
- Text Summarization

###  Limitations

- Higher computational cost
- Requires complete sequence beforehand

---

## 5. Bidirectional LSTM (BiLSTM)

Combination of Bidirectional RNN and LSTM.

###  Advantages

- Excellent context understanding
- Better performance in NLP tasks

###  Applications

- Question Answering Systems
- Language Translation
- Medical Text Analysis
- Sentiment Analysis

###  Limitations

- Requires more memory
- Slower training process

---

#  RNN Architecture

Basic flow of an RNN:

```text
Input → Hidden State → Output
         ↑
    Previous State
```

The hidden state stores previous information and passes it to the next step.

---





Developed by **Your Name**

GitHub: https://github.com/your-username
