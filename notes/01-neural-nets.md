# 01: Neural networks and gradient descent

Source: 3Blue1Brown, Neural Networks [Ch.1](https://www.youtube.com/watch?v=aircAruvnKk) and [Ch.2](https://www.youtube.com/watch?v=IHZwWFHWa-w). The example is a network that recognizes handwritten digits (28×28 pixel images, 784 inputs → 2 hidden layers of 16 → 10 outputs).

## Ch.1: What a neural network is

- **Neuron:** holds one number between 0 and 1, its **activation**: how strongly it fires for the current input.
  - Input layer: activation = the brightness of one pixel.
  - Output layer: activation = how confident the network is that the image is that digit.
- **Weights** live on the connections *between* neurons. They decide which inputs from the previous layer a neuron cares about, and how much.
- **Bias** is a threshold: how high the weighted sum must be before the neuron activates.
- Each neuron computes:

  ```
  activation = σ(w₁a₁ + w₂a₂ + … + wₙaₙ + b)
  ```

  where σ (sigmoid) squashes any number into 0–1. Modern networks mostly use **ReLU**, `max(0, x)`, instead.
- The whole network is just one big function with about 13,000 parameters (weights + biases). "Learning" means finding good values for them.
- The *hope* is that the layers learn edges, then strokes and loops, then digits. That's not guaranteed (see below).

## Ch.2: How it learns (gradient descent)

- **Cost function:** one number that says how wrong the network is. For each training image, compare the 10 outputs with the correct answer (1 for the right digit, 0 for the others), square the differences and add them up. Then average over all training images.
  - High cost = bad predictions. Low cost = good predictions.
  - The cost is a function **of the weights and biases**. Training = find weights that make it small.
- **Gradient:** a vector of slopes, one per parameter (~13,000). It points in the direction that *increases* the cost fastest.
- **Gradient descent:** repeatedly step in the **negative gradient** direction, nudging every weight a little to lower the cost.
  - Each gradient component says which way to nudge that weight, and how much it matters.
  - The **learning rate** sets the size of each step.
  - It finds a *local* minimum, not necessarily the best possible one.
- Backpropagation (Ch.3) is the algorithm that computes the gradient efficiently.

## Surprise: what the hidden layers actually learn

- If you draw a second-layer neuron's 784 incoming weights as a 28×28 image, you'd hope to see an edge or stroke. You actually see **near-random noise**.
- The network still gets ~96% accuracy, but it also confidently labels **pure random noise** as some digit.
- Lesson: a network can work well without learning what we hoped it would, and we don't fully know what it learned internally. That question is the field of **interpretability**.

## Interview one-liners

- **What is a weight?** How much one neuron's output influences the next neuron.
- **What does training do?** It minimizes a cost function over the training data by adjusting the weights and biases with gradient descent.
- **Why the negative gradient?** The gradient points uphill (cost increases fastest), so we step the opposite way.
