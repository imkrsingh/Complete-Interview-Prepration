# PP18. PyTorch, TensorFlow and Deep Learning Basics in Python

**Interview Answer (Simple):**
**PyTorch** and **TensorFlow (with Keras)** are the two leading deep learning frameworks in Python. Both operate on **tensors** (GPU-accelerated multi-dimensional arrays) and use **automatic differentiation** (`autograd` / `GradientTape`) to compute gradients and update neural network weights via backpropagation. **PyTorch** uses a Pythonic, dynamic computation graph ("define-by-run"), making it the dominant choice for research, custom architectures, and modern GenAI/LLM ecosystems. **TensorFlow/Keras** offers a high-level `Sequential`/`Functional` API plus static graph compilation (`@tf.function`), making it strong for standardized training and mobile/edge deployment (TFLite).

**Key Points:**
- **PyTorch vs TensorFlow:** PyTorch feels like standard Python (`nn.Module`, explicit training loop, easy `pdb` debugging); TensorFlow/Keras abstracts the training loop with `model.compile()` and `model.fit()` and excels in TFLite/TF Serving.
- **Core Training Loop (5 Steps in PyTorch):**
  1. Forward pass: `preds = model(x)`
  2. Compute loss: `loss = criterion(preds, y)`
  3. Clear old gradients: `optimizer.zero_grad()`
  4. Backpropagation: `loss.backward()`
  5. Update weights: `optimizer.step()`
- **Device & Inference Mode:** Move both model and tensors to the same device (`cuda`, `mps`, or `cpu`). During evaluation/inference, always use `model.eval()` (disables Dropout/BatchNorm updates) and `with torch.no_grad():` (saves memory and speeds up execution).
- **Batching with `Dataset` & `DataLoader`:** Never load huge datasets into memory all at once—use `Dataset` + `DataLoader(batch_size=32, shuffle=True)` for mini-batch gradient descent.

**Example:**
```python
import torch
import torch.nn as nn

# 1. Select device (GPU if available, else CPU)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# 2. Define a simple neural network using nn.Module
class SimpleRegressor(nn.Module):
    def __init__(self, in_features: int):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_features, 16),
            nn.ReLU(),
            nn.Linear(16, 1),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)

model = SimpleRegressor(in_features=2).to(device)
criterion = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)

# Dummy training data: y = 2*x1 + 3*x2
X = torch.randn(100, 2, device=device)
y = (2 * X[:, 0:1]) + (3 * X[:, 1:2])

# 3. Standard PyTorch training loop
model.train()
for epoch in range(200):
    preds = model(X)                  # Forward pass
    loss = criterion(preds, y)        # Compute loss
    optimizer.zero_grad()             # Reset gradients
    loss.backward()                   # Backpropagation
    optimizer.step()                  # Update weights

# 4. Inference mode (no gradient tracking)
model.eval()
with torch.no_grad():
    sample = torch.tensor([[1.0, 2.0]], device=device)
    print(f"Final loss: {loss.item():.4f}")
    print(f"Prediction for [1, 2] (expected ~8.0): {model(sample).item():.2f}")
```

**Hindi Summary:**
**PyTorch** aur **TensorFlow/Keras** dono tensors aur automatic differentiation par kaam karte hain. PyTorch dynamic graph aur Pythonic style ki wajah se research aur AI/LLM engineering mein sabse zyada popular hai, jabki TensorFlow/Keras `model.fit()` aur edge deployment (TFLite) ke liye strong hai. PyTorch training loop ke 5 core steps yaad rakhein: forward pass, loss, `zero_grad()`, `backward()`, aur `optimizer.step()`, aur inference ke time `model.eval()` + `torch.no_grad()` zaroor lagayein.
