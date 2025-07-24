# 🧠 TorchMind Intent Model

This page explains the core AI model behind **Chat-Claude**: the **TorchMind** intent recognition system built with PyTorch.

---

## What is TorchMind?

TorchMind is a simple feed-forward neural network designed to classify user input into predefined intents. It uses:

- **Bag of Words** representation for input text  
- A neural network with two hidden layers  
- Cross-entropy loss for multi-class classification  

---

## How Does It Work?

1. **Input preprocessing:**  
   User messages are tokenized into words, cleaned and converted into a binary vector indicating presence of each known word (bag of words).

2. **Neural network inference:**  
   The vector is fed through the network which outputs a score for each intent.

3. **Intent prediction:**  
   The intent with the highest score (above a confidence threshold) is selected as the recognized intent.

---

## Training TorchMind

- The model is trained on a dictionary of intents (keys) and example phrases (values).  
- Training happens once on startup.  
- The training optimizes the model to correctly map input sentences to intents.

### To add new intents:

1. Edit the `qa_pairs` dictionary in `Claude.py` (or the intents JSON if externalized).  
2. Add example sentences as keys and responses as values.  
3. Restart the bot to retrain the model with the new data.

---

## Code Snippet

```python
class TorchMind(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(input_size, hidden_size),
            nn.ReLU(),
            nn.Linear(hidden_size, hidden_size),
            nn.ReLU(),
            nn.Linear(hidden_size, output_size)
        )

    def forward(self, x):
        return self.net(x)
```

---

## Tips for Improving

- Expand the `qa_pairs` dictionary with more varied examples for better recognition.  
- Increase training epochs if necessary.  
- Experiment with different network architectures or hyperparameters.

---

## Troubleshooting

- If the bot frequently fails to recognize intents, try lowering the confidence threshold.  
- Make sure the vocabulary covers your users' common phrases.  
- Retrain the model after adding new intents.

---

## Resources

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)  
- [Neural Networks Basics](https://www.deeplearning.ai/ai-notes/neural-networks/)  
- [Bag of Words Explanation](https://machinelearningmastery.com/gentle-introduction-bag-words-model/)

---

> Feel free to contribute improvements to the model or suggest new features!

