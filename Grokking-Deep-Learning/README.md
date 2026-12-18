# Grokking Deep Learning

**Code Reproduction and Theoretical Deep-Dive**  
Based on *Grokking Deep Learning* by Andrew W. Trask (Manning Publications, 2019).

## 1. About This Repository

This repository is an individual learning project for the **Enrichment for Deep Learning Classes** assignment. It documents the study of *Grokking Deep Learning* through chapter-by-chapter Jupyter notebooks.

Each notebook is designed to:
- summarize the main ideas of the chapter;
- explain the relevant theoretical concepts in clear language;
- demonstrate important calculations or implementations with Python where appropriate;
- explain code sections and interpret their outputs;
- provide reflection questions and references.

Some chapters are primarily conceptual. For those chapters, the notebook focuses on a structured theoretical explanation rather than adding unrelated code examples.

> **Reproduction note:** The notebooks are educational reproductions and explanations based on the book's topics and the author's publicly available materials. Not every code cell is a verbatim reproduction of the original book code. Where examples have been adapted, simplified, or independently implemented, the notebook identifies them as demonstrations or adaptations. The original book and author's repository remain the primary references.

## 2. Book Information

- **Title:** *Grokking Deep Learning*
- **Author:** Andrew W. Trask
- **Publisher:** Manning Publications
- **Publication year:** 2019
- **Primary reference:** https://www.manning.com/books/grokking-deep-learning
- **Author's code repository:** https://github.com/iamtrask/Grokking-Deep-Learning

## 3. Repository Contents

The repository contains one Jupyter Notebook for each chapter.

| Chapter | Topic | Main contents |
|---|---|---|
| 01 | Introducing Deep Learning: Why You Should Learn It | Motivation, applications, learning approach, and preparation for studying deep learning. |
| 02 | (Use the exact chapter title from the book) | Introductory concepts and foundations covered in Chapter 2. |
| 03 | (Use the exact chapter title from the book) | Foundational neural-network concepts and the chapter's learning examples. |
| 04 | (Use the exact chapter title from the book) | Learning through prediction error, derivatives, and weight updates. |
| 05 | (Use the exact chapter title from the book) | Multiple weights and the development of neural-network learning. |
| 06 | Building Your First Deep Neural Network: Introduction to Backpropagation | The streetlight problem, hidden layers, ReLU, forward propagation, and backpropagation. |
| 07 | How to Picture Neural Networks: In Your Head and on Paper | Network diagrams, weight matrices, and visual interpretation of connections. |
| 08 | Learning Signal and Ignoring Noise: Introduction to Regularization and Batching | Generalization, overfitting, early stopping, dropout, and batch training. |
| 09 | Modeling Probabilities and Nonlinearities: Activation Functions | ReLU, sigmoid, tanh, softmax, activation derivatives, and output functions. |
| 10 | Neural Learning about Edges and Corners: Introduction to Convolutional Neural Networks | Convolution, filters, feature maps, and weight sharing. |
| 11 | Neural Networks that Understand Language: King - Man + Woman == ? | Text representation, supervised NLP, word embeddings, and vector relationships. |
| 12 | Neural Networks that Write Like Shakespeare: Recurrent Layers for Variable-Length Data | Sequence modeling, recurrent states, and backpropagation through time. |
| 13 | Introducing Automatic Optimization: Let's Build a Deep Learning Framework | Tensors, computational graphs, automatic differentiation, and gradient-based optimization. |
| 14 | Learning to Write Like Shakespeare: Long Short-Term Memory | Character-level language modeling, gradient challenges, and LSTM gates. |
| 15 | Deep Learning on Unseen Data: Introducing Federated Learning | Federated training, local updates, aggregation, and privacy considerations. |
| 16 | Where to Go from Here: A Brief Guide | Review of the book's foundations and directions for further study. |

**Important:** Before submission, verify the Chapter 2–5 titles and descriptions against the book's table of contents and the corresponding notebooks. Replace any placeholder text above with the exact chapter titles.

## 4. Notebook Structure

The notebooks generally use the following structure, adjusted according to the nature of each chapter:

1. Chapter overview and learning objectives.
2. Theoretical explanation of the main concepts.
3. Python implementation or numerical demonstration, where appropriate.
4. Explanation of the code and important variables.
5. Output and interpretation.
6. Chapter summary and conclusion.
7. Reflection questions.
8. References and academic-integrity notes.

## 5. Tools and Requirements

The notebooks use Python and common scientific-computing libraries. Depending on the chapter, the following packages may be required:

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib
- scikit-learn

Install the commonly used packages with:

```bash
pip install numpy matplotlib scikit-learn jupyter
```

Some notebooks may use only a subset of these packages. Run each notebook from top to bottom in order. If a notebook reports a missing package, install that package in the active Python environment and restart the kernel.

## 6. How to Run the Notebooks

1. Clone or download this repository.
2. Open a terminal in the repository directory.
3. Install the required packages.
4. Start Jupyter Notebook or JupyterLab.
5. Open the notebook for the chapter you want to study.
6. Run the cells from top to bottom and read the explanations alongside the outputs.

Example:

```bash
git clone https://github.com/ezradaiva/Grokking-Deep-Learning.git
cd Grokking-Deep-Learning
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook
```

## 7. Learning Outcomes

Through this project, the expected learning outcomes are:

- Understand the basic principles of neural networks and deep learning.
- Explain how predictions and weight updates work.
- Understand forward propagation, gradient descent, and backpropagation.
- Recognize the role of activation functions and regularization.
- Understand the foundations of CNNs, NLP, RNNs, and LSTMs.
- Explain automatic differentiation and the basic components of a deep-learning framework.
- Recognize privacy considerations in federated learning.
- Practice implementing, inspecting, and explaining machine-learning code.

## 8. Academic Integrity

This repository is prepared for educational purposes. Explanations are written in the student's own words, and external materials are acknowledged in the relevant notebooks.

Code adapted from examples or public repositories should retain attribution to the original author. Adaptations, simplified demonstrations, and independently written examples should not be described as exact reproductions of the original source.

The notebooks should be reviewed, understood, and tested by the student before submission.

## 9. References

Trask, A. W. (2019). *Grokking Deep Learning*. Manning Publications. https://www.manning.com/books/grokking-deep-learning

Trask, A. W. (2019). *Grokking Deep Learning: Code Repository*. GitHub. https://github.com/iamtrask/Grokking-Deep-Learning

Manning Publications. *Grokking Deep Learning*. https://www.manning.com/books/grokking-deep-learning

---

**Project:** Enrichment for Deep Learning Classes  
**Type:** Individual Assignment  
**Repository:** `Grokking-Deep-Learning`
