# AI Practicals

## Index

| Practical | Topic |
| --- | --- |
| 1A | [CNN image classification](#1a-cnn-image-classification) |
| 1B | [RNN image classification](#1b-rnn-image-classification) |
| 2A | [Sentiment analysis](#2a-sentiment-analysis) |
| 2B | [Text classification](#2b-text-classification) |
| 3 | [Transformer chatbot](#3-transformer-chatbot) |
| 4 | [FLAN-T5 question answering](#4-flan-t5-question-answering) |
| 5 | [Image segmentation](#5-image-segmentation) |
| 6 | [GAN image generation](#6-gan-image-generation) |
| 7 | [Q-learning](#7-q-learning) |
| 8 | [Transfer learning](#8-transfer-learning) |
| 9 | [Time-series forecasting](#9-time-series-forecasting) |
| 10 | [Machine learning pipeline](#10-machine-learning-pipeline) |
| 11 | [Evolutionary optimization](#11-evolutionary-optimization) |
| 13 | [Pretrained text generation](#13-pretrained-text-generation) |
| 14 | [GAN training comparison](#14-gan-training-comparison) |

The source skips Practical 12. Each practical lists its inputs and dependencies. In GitHub’s rendered view, use the copy icon at the top right of a code block.

## 1A. CNN image classification

Train a convolutional model on Fashion-MNIST and compare its training and validation accuracy. Requires TensorFlow, NumPy and Matplotlib. Keras downloads the dataset on first use.

```python
import matplotlib.pyplot as plt
import numpy as np
from tensorflow import keras
from tensorflow.keras import layers

(x_train, y_train), (x_test, y_test) = keras.datasets.fashion_mnist.load_data()
x_train = x_train[..., None].astype("float32") / 255
x_test = x_test[..., None].astype("float32") / 255

model = keras.Sequential([
    layers.Input((28, 28, 1)),
    layers.Conv2D(32, 3, activation="relu"), layers.MaxPooling2D(),
    layers.Conv2D(64, 3, activation="relu"), layers.MaxPooling2D(),
    layers.Flatten(), layers.Dense(64, activation="relu"),
    layers.Dropout(0.3), layers.Dense(10, activation="softmax"),
])
model.compile("adam", "sparse_categorical_crossentropy", metrics=["accuracy"])
history = model.fit(x_train, y_train, epochs=2, batch_size=60, validation_split=0.1)
_, accuracy = model.evaluate(x_test, y_test, verbose=0)
print(f"Test accuracy: {accuracy:.1%}")

names = ["T-shirt/top", "Trouser", "Pullover", "Dress", "Coat",
         "Sandal", "Shirt", "Sneaker", "Bag", "Ankle boot"]
probabilities = model.predict(x_test[:1], verbose=0)[0]
print("Actual:", names[y_test[0]], "| Predicted:", names[np.argmax(probabilities)])

fig, axes = plt.subplots(1, 3, figsize=(13, 4))
for axis, metric in zip(axes, ("accuracy", "loss")):
    axis.plot(history.history[metric], label="Train")
    axis.plot(history.history[f"val_{metric}"], label="Validation")
    axis.set(title=metric.capitalize(), xlabel="Epoch")
    axis.legend()
axes[2].barh(names, probabilities)
axes[2].set_title("Prediction probabilities")
fig.tight_layout()
plt.show()
```

**Expected result.** Test accuracy, a predicted class, training curves and a probability chart.

<details>
<summary>Original journal output</summary>

![Screenshot from PDF page 6](assets/ai/page-06-01.png)

![Screenshot from PDF page 6](assets/ai/page-06-02.png)

![Screenshot from PDF page 7](assets/ai/page-07-01.png)

![Screenshot from PDF page 7](assets/ai/page-07-02.png)

![Screenshot from PDF page 7](assets/ai/page-07-03.png)

![Screenshot from PDF page 8](assets/ai/page-08-01.png)

</details>

## 1B. RNN image classification

Treat each Fashion-MNIST image as a sequence of 28 rows. Requires TensorFlow.

```python
from tensorflow import keras
from tensorflow.keras import layers

(x_train, y_train), (x_test, y_test) = keras.datasets.fashion_mnist.load_data()
model = keras.Sequential([
    layers.Input((28, 28)),
    layers.SimpleRNN(128),
    layers.Dense(64, activation="relu"),
    layers.Dense(10, activation="softmax"),
])
model.compile("adam", "sparse_categorical_crossentropy", metrics=["accuracy"])
model.fit(x_train / 255.0, y_train, epochs=5, batch_size=64, validation_split=0.1)
_, accuracy = model.evaluate(x_test / 255.0, y_test, verbose=0)
print(f"Test accuracy: {accuracy:.1%}")
```

## 2A. Sentiment analysis

Use TextBlob polarity to label positive, neutral and negative reviews. Requires TextBlob and Matplotlib.

```python
from collections import Counter

import matplotlib.pyplot as plt
from textblob import TextBlob

reviews = ["I love this product", "The service is very bad", "The package arrived today."]
counts = Counter()
for review in reviews:
    polarity = TextBlob(review).sentiment.polarity
    label = "Positive" if polarity > 0 else "Negative" if polarity < 0 else "Neutral"
    counts[label] += 1
    print(f"{polarity:+.2f}  {label:8}  {review}")

labels = ["Positive", "Neutral", "Negative"]
fig, (bar, pie) = plt.subplots(1, 2)
bar.bar(labels, [counts[label] for label in labels])
pie.pie([counts[label] for label in labels], labels=labels, autopct="%1.0f%%")
fig.tight_layout()
plt.show()
```

<details>
<summary>Original journal output</summary>

![Screenshot from PDF page 11](assets/ai/page-11-01.png)

</details>

## 2B. Text classification

Train a TF-IDF and Naive Bayes pipeline on three topic categories. Requires scikit-learn.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.pipeline import make_pipeline

training = {
    "Sports": ["India won the cricket match", "The player scored a goal",
               "The team won the football tournament"],
    "Technology": ["Artificial intelligence is growing", "Python is a programming language",
                   "New technology improves computers"],
    "Politics": ["The government passed a new law", "The election campaign has started",
                 "The minister addressed the parliament"],
}
texts, labels = zip(*[(text, label) for label, samples in training.items() for text in samples])
model = make_pipeline(TfidfVectorizer(), MultinomialNB()).fit(texts, labels)

tests = ["India won the football match", "Python is used for artificial intelligence",
         "The government announced a new law"]
for text, label in zip(tests, model.predict(tests)):
    print(f"{label}: {text}")
```

## 3. Transformer chatbot

Run a pretrained DialoGPT model and carry recent dialogue between turns. Requires Transformers and PyTorch. The model and tokenizer download on first use.

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

name = "microsoft/DialoGPT-medium"
tokenizer = AutoTokenizer.from_pretrained(name)
model = AutoModelForCausalLM.from_pretrained(name)
eos = tokenizer.eos_token_id
history = None

while (message := input("You: ").strip()).lower() != "quit":
    if not message:
        continue
    new_tokens = tokenizer.encode(message + tokenizer.eos_token, return_tensors="pt")
    prompt = new_tokens if history is None else torch.cat((history, new_tokens), dim=1)
    prompt = prompt[:, -768:]
    history = model.generate(
        prompt, attention_mask=torch.ones_like(prompt), pad_token_id=eos,
        max_new_tokens=60, do_sample=True, temperature=0.7,
    )
    reply = history[0, prompt.shape[1]:]
    print("Bot:", tokenizer.decode(reply, skip_special_tokens=True))
```

## 4. FLAN-T5 question answering

The original aim names a recommendation system. The supplied program demonstrates question answering with a pretrained FLAN-T5 checkpoint. Requires Transformers, PyTorch and SentencePiece.

```python
from transformers import AutoModelForSeq2SeqLM, AutoTokenizer

name = "google/flan-t5-base"
tokenizer = AutoTokenizer.from_pretrained(name)
model = AutoModelForSeq2SeqLM.from_pretrained(name)

while (question := input("Question: ").strip()).lower() != "quit":
    if not question:
        continue
    inputs = tokenizer(f"Answer this question clearly: {question}", return_tensors="pt",
                       truncation=True, max_length=512)
    answer = model.generate(**inputs, max_new_tokens=100)
    print(tokenizer.decode(answer[0], skip_special_tokens=True))
```

## 5. Image segmentation

Segment green regions using HSV thresholds. Requires OpenCV and Matplotlib.

Install the image dependencies.

```bash
python -m pip install opencv-python matplotlib
```

Put an image named img-example.jpg beside the script or update the filename.

```python
import cv2
import matplotlib.pyplot as plt

image = cv2.imread("img-example.jpg")
if image is None:
    raise FileNotFoundError("Could not read img-example.jpg")

mask = cv2.inRange(cv2.cvtColor(image, cv2.COLOR_BGR2HSV), (35, 40, 40), (85, 255, 255))
segmented = cv2.bitwise_and(image, image, mask=mask)
fig, axes = plt.subplots(1, 3, figsize=(10, 4))
for axis, title, view in zip(axes, ("Original", "Mask", "Segmented"), (image, mask, segmented)):
    axis.imshow(cv2.cvtColor(view, cv2.COLOR_BGR2RGB) if view.ndim == 3 else view, cmap="gray")
    axis.set_title(title)
    axis.axis("off")
plt.show()
```

<details>
<summary>Original journal output</summary>

![Screenshot from PDF page 16](assets/ai/page-16-01.png)

</details>

## 6. GAN image generation

Train a generator and a discriminator on MNIST. Requires TensorFlow and Matplotlib. The two models use separate optimizers.

```python
import matplotlib.pyplot as plt
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers

keras.utils.set_random_seed(42)
(training, _), _ = keras.datasets.mnist.load_data()
training = training.astype("float32") / 127.5 - 1
generator = keras.Sequential([
    layers.Input((100,)), layers.Dense(256, activation="relu"),
    layers.Dense(512, activation="relu"), layers.Dense(784, activation="tanh"),
    layers.Reshape((28, 28)),
])
discriminator = keras.Sequential([
    layers.Input((28, 28)), layers.Flatten(), layers.Dense(512, activation="relu"),
    layers.Dense(1),
])
loss = keras.losses.BinaryCrossentropy(from_logits=True)
g_optimizer, d_optimizer = keras.optimizers.Adam(), keras.optimizers.Adam()
samples = tf.random.stateless_normal((10, 100), seed=(17, 42))
steps = 1000

for _ in range(steps):
    real = training[tf.random.uniform((64,), maxval=len(training), dtype=tf.int32).numpy()]
    noise = tf.random.normal((64, 100))
    with tf.GradientTape() as g_tape, tf.GradientTape() as d_tape:
        fake_logits = discriminator(generator(noise))
        real_logits = discriminator(real)
        g_loss = loss(tf.ones_like(fake_logits), fake_logits)
        d_loss = (loss(tf.ones_like(real_logits), real_logits)
                  + loss(tf.zeros_like(fake_logits), fake_logits)) / 2
    g_weights = generator.trainable_weights
    d_weights = discriminator.trainable_weights
    g_optimizer.apply_gradients(zip(g_tape.gradient(g_loss, g_weights), g_weights))
    d_optimizer.apply_gradients(zip(d_tape.gradient(d_loss, d_weights), d_weights))

print(f"Generator loss: {g_loss:.3f} | Discriminator loss: {d_loss:.3f}")
fig, axes = plt.subplots(2, 5, figsize=(9, 4))
for axis, image in zip(axes.flat, generator(samples)):
    axis.imshow(image, cmap="gray", vmin=-1, vmax=1)
    axis.axis("off")
plt.show()
```

<details>
<summary>Original journal output</summary>

![Screenshot from PDF page 18](assets/ai/page-18-01.png)

</details>

## 7. Q-learning

Use a Q-table to learn a route across a 4×4 grid. Requires NumPy.

```python
import numpy as np

rng = np.random.default_rng(42)
q = np.zeros((16, 4))
goal = 15

def move(state, action):
    row, column = divmod(state, 4)
    dr, dc = [(-1, 0), (1, 0), (0, -1), (0, 1)][action]
    return 4 * min(3, max(0, row + dr)) + min(3, max(0, column + dc))

for _ in range(5000):
    state = 0
    for _ in range(50):
        action = rng.integers(4) if rng.random() < 0.1 else q[state].argmax()
        next_state = move(state, action)
        finished = next_state == goal
        target = 10 if finished else -1 + 0.9 * q[next_state].max()
        q[state, action] += 0.1 * (target - q[state, action])
        state = next_state
        if finished:
            break

path = [0]
while path[-1] != goal and len(path) <= 20:
    state = path[-1]
    path.append(move(state, q[state].argmax()))
print("Path:", path, "| Goal reached:", path[-1] == goal)
```

## 8. Transfer learning

Freeze the ImageNet MobileNetV2 base and train a small head to classify CIFAR-10 cats and dogs. Requires TensorFlow.

```python
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras.applications.mobilenet_v2 import MobileNetV2, preprocess_input

def cats_and_dogs(images, labels, limit):
    labels = labels.ravel()
    keep = (labels == 3) | (labels == 5)
    images = tf.image.resize(images[keep][:limit], (96, 96))
    return preprocess_input(images), (labels[keep][:limit] == 5).astype("float32")

(train_x, train_y), (test_x, test_y) = keras.datasets.cifar10.load_data()
train_x, train_y = cats_and_dogs(train_x, train_y, 1000)
test_x, test_y = cats_and_dogs(test_x, test_y, 200)

base = MobileNetV2(weights="imagenet", include_top=False, input_shape=(96, 96, 3))
base.trainable = False
model = keras.Sequential([
    base, keras.layers.GlobalAveragePooling2D(), keras.layers.Dense(1, activation="sigmoid"),
])
model.compile("adam", "binary_crossentropy", metrics=["accuracy"])
model.fit(train_x, train_y, epochs=3, batch_size=32)
_, accuracy = model.evaluate(test_x, test_y, verbose=0)
print(f"Test accuracy: {accuracy:.1%}")
```

## 9. Time-series forecasting

Train an LSTM to predict the next value from a 20-point window. Evaluate on the last 20% of the generated series in chronological order. Requires TensorFlow, NumPy and Matplotlib.

```python
import matplotlib.pyplot as plt
import numpy as np
from tensorflow import keras

data = np.sin(np.arange(1000) * 0.05)
windows = np.lib.stride_tricks.sliding_window_view(data, 21)
x, y = windows[:, :20, None], windows[:, 20]
split = int(0.8 * len(x))

model = keras.Sequential([keras.layers.Input((20, 1)), keras.layers.LSTM(50), keras.layers.Dense(1)])
model.compile("adam", "mse")
model.fit(x[:split], y[:split], epochs=5, batch_size=32, shuffle=False)
prediction = model.predict(x[split:], verbose=0).ravel()
print(f"Holdout MSE: {np.mean((y[split:] - prediction) ** 2):.4f}")
plt.plot(y[split:], label="Actual")
plt.plot(prediction, label="Predicted")
plt.legend()
plt.show()
```

<details>
<summary>Original journal output</summary>

![Screenshot from PDF page 23](assets/ai/page-23-01.png)

</details>

## 10. Machine learning pipeline

Fit imputation, scaling and classification in one pipeline using Iris. Requires scikit-learn.

```python
from sklearn.datasets import load_iris
from sklearn.ensemble import RandomForestClassifier
from sklearn.impute import SimpleImputer
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

x, y = load_iris(return_X_y=True)
x_train, x_test, y_train, y_test = train_test_split(
    x, y, test_size=0.2, random_state=42, stratify=y,
)
model = make_pipeline(SimpleImputer(), StandardScaler(), RandomForestClassifier(random_state=42))
model.fit(x_train, y_train)
print(f"Test accuracy: {model.score(x_test, y_test):.1%}")
```

## 11. Evolutionary optimization

Search for an integer between 0 and 31 that maximizes x². Uses the Python standard library. Compare the best value found with the known optimum of 31. A short run can stop below that optimum.

```python
from random import Random

rng = Random(42)
population = [rng.randrange(32) for _ in range(6)]

def fitness(value):
    return value ** 2

for generation in range(1, 11):
    parents = sorted(population, key=fitness, reverse=True)[:3]
    children = []
    for _ in range(3):
        child = (rng.choice(parents) + rng.choice(parents)) // 2
        children.append(rng.randrange(32) if rng.random() < 0.2 else child)
    population = parents + children
    print(f"Generation {generation}: best = {max(population, key=fitness)}")

best = max(population, key=fitness)
print(f"Best solution: {best} | Fitness: {fitness(best)}")
```

## 13. Pretrained text generation

The original aim mentions training on a corpus. Its code uses pretrained DialoGPT for inference. Run the example in [Practical 3](#3-transformer-chatbot), then compare replies to a follow-up question with and without conversation history. To reset history, type quit and restart the example.

## 14. GAN training comparison

The journal repeats the MNIST GAN with a longer run. Copy the code in [Practical 6](#6-gan-image-generation), change steps from 1000 to 2000, and compare the ten generated samples. The plotting code uses the same latent inputs for both runs.

<details>
<summary>Original journal output</summary>

![Screenshot from PDF page 28](assets/ai/page-28-01.png)

</details>
