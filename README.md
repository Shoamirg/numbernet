# NumberNet 🧠🔢

**Train your own AI to read handwritten digits — live, in your web browser.**

NumberNet builds a small neural network, trains it from scratch on the famous **MNIST** dataset (handwritten digits 0–9), and lets you watch the training happen: the accuracy climbs and the loss drops, epoch by epoch, on a live graph. When training finishes, you draw a digit and the network *you just trained* predicts it.

This is a **Computer Vision** project built for an AI/ML course.

**Done by Shoamir Shorustamov for the AI/ML project.**

---

## 🎯 The 10-second pitch

> Most "AI demos" just load a model someone else trained. NumberNet actually **trains the model in front of you** — you pick the number of epochs, watch it learn on a live chart, then test it by drawing a digit.

No sign-up, no server, no cost. It's a single web page.

---

## 🧠 How it works (what you explain to the class)

The app has **three steps**, shown right on the page:

1. **Load the data.** We download a subset of **MNIST** — thousands of 28×28 greyscale images of handwritten digits, each already labelled 0–9.
2. **Train the network.** We build a small **Convolutional Neural Network (CNN)** and train it for the number of **epochs** you choose (default **300**). Each epoch is one full pass over the training images. After every epoch we measure:
   - **Training accuracy** – how well it does on images it's learning from.
   - **Validation accuracy** – how well it does on images it has *never seen*. This is the honest score.
   - **Loss** – a number that measures error; training tries to push it down.
   A live graph plots both accuracy curves so you can watch the model learn.
3. **Test it.** Draw a digit in the box. The app shrinks your drawing to 28×28, feeds it to your trained network, and shows the predicted digit with a probability for all ten digits.

Everything runs on your own device using **TensorFlow.js** — your drawings and the training never leave your computer.

### The network (the CNN)
```
Input 28×28×1
  → Conv2D (8 filters, 3×3, ReLU)  → MaxPool 2×2
  → Conv2D (16 filters, 3×3, ReLU) → MaxPool 2×2
  → Flatten
  → Dense (10 units, Softmax)      → probabilities for digits 0–9
Optimizer: Adam   Loss: categorical cross-entropy
```

### AI/ML concepts this project demonstrates
- **Training a model** (epochs, batches, the optimizer, loss going down)
- **Convolutional Neural Networks (CNNs)** for images
- **Training vs. validation accuracy** — and **overfitting** (train accuracy pulls ahead of validation when you train too long)
- **The MNIST dataset** — the "hello world" of computer vision
- **Softmax probabilities** (the model's confidence per class)

---

## 📊 Typical results

With the defaults, validation accuracy climbs **very fast**: already high within the first ~15–20 epochs, then it flattens out around the **mid-to-high 90s %**. Training much longer (toward 300 epochs) barely improves validation accuracy — a perfect, visible example of **diminishing returns and overfitting** to talk about in your report.

> Tip: you don't have to watch all 300 epochs — hit **Stop early** once the curve flattens.

---

## ▶️ Run it on your own computer

You only need a web browser, but it's best served over a local web server (so it can fetch the dataset cleanly):

```powershell
python -m http.server 8000
```
Then open <http://localhost:8000> in your browser.

(Double-clicking `index.html` also works in most browsers.)

---

## 🚀 Put it online for FREE

**Option A — GitHub Pages (recommended):** push this folder to a GitHub repo, then in the repo go to **Settings → Pages → Build from branch → main → /(root)**. GitHub gives you a public `https://<username>.github.io/<repo>/` link.

**Option B — Netlify:** go to <https://app.netlify.com/drop> and drag this folder onto the page for an instant link.

---

## 📁 Files

| File | What it is |
|------|------------|
| `index.html` | The entire app — HTML, styling, and the JavaScript that loads data, builds the CNN, trains it, and runs predictions. Heavily commented. |
| `README.md` | This file. |

One HTML file is the whole project. Simple on purpose.

---

## 🎤 Tips for the presentation / demo

- **Load the data before you present** (it downloads a few MB once).
- Start training live and **narrate the graph**: "watch validation accuracy shoot up… now it's flattening — more epochs stop helping."
- Point out the **gap** between training and validation accuracy and name it: *overfitting*.
- After training, draw a few digits. Draw them **big and centered** — MNIST digits are centered, so your drawing should be too.
- Try to **fool it** with a messy digit and explain *why* it struggles. Honesty about limitations scores points.

---

## ⚠️ Honest limitations (good for the report)

- It only knows single handwritten digits 0–9 — nothing else.
- Accuracy drops if you draw small, off-center, or very sloppily (MNIST digits are centered and normalized).
- We train on a **subset** of MNIST (for speed in the browser), so results are a touch below a full-dataset run.
- Training happens on your device, so a very old computer will be slower.

---

*Built with [TensorFlow.js](https://www.tensorflow.org/js) and the [MNIST](http://yann.lecun.com/exdb/mnist/) dataset.*

---

**Author:** Shoamir Shorustamov — AI/ML project
