# ml-learning-roadmap

A hands-on implementation of machine learning concepts from scratch — covering classical ML, deep learning, computer vision, NLP, LLMs, and MLOps. Every topic is paired with a definition and a working code example in Jupyter notebooks.

---

## What's covered

| # | Folder | Topics |
| --- | --- | --- |
| 0 | `00_prerequisites/01_matplotlib` | plot(), Markers, Format Strings, Line Styles, Subplots, Scatter, Bar, Pie |
| 0 | `00_prerequisites/02_numpy` | Arrays, Shapes, reshape/ravel, Indexing, Broadcasting, Linear Algebra, Random Numbers |
| 0 | `00_prerequisites/03_pandas` | Series, DataFrame, Filtering, Groupby, Merge, Missing Values, ML Preprocessing |
| 1 | `01_core_concepts` | Model, Algorithm, Loss Function, Cross-Validation, Overfitting, Bias-Variance Tradeoff |
| 2 | `02_data_fundamentals` | EDA, Feature Engineering, Encoding, Outlier Detection, Feature Importance |
| 3 | `03_supervised_learning` | Linear & Logistic Regression from scratch, Gradient Descent, Forward & Backpropagation, Hyperparameter Tuning |
| 4 | `04_neural_networks` | Neurons, Activation Functions, ANN / CNN / RNN in PyTorch, Dropout, Batch Normalisation, Regularisation |
| 5 | `05_computer_vision` | Image Processing, Convolutions from scratch, Transfer Learning, Object Detection, ViT, Diffusion Models |
| 6 | `06_nlp` | Tokenisation, Word Embeddings, LSTM, GRU, Attention, Transformers, BERT, GPT, Text Classification |
| 7 | `07_llm_and_agents` | Embeddings, RAG Pipeline, Vector Search, Tool-calling Agents, Chain-of-Thought, LangChain, Prompt Engineering |
| 8 | `08_mlops` | sklearn Pipelines, Experiment Tracking, Drift Detection, Docker, MLflow, CI/CD, Airflow |

---

## Getting started

### Clone the repo

```bash
git clone https://github.com/your-username/ml-learning-roadmap.git
cd ml-learning-roadmap
```

### Create a virtual environment (recommended)

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### Install dependencies

For notebooks 00–03 (start here):

```bash
pip install -r requirements.txt
```

For notebooks 04–08 (install when you reach Neural Networks):

```bash
pip install -r requirements-deep-learning.txt
```

### Launch Jupyter

```bash
jupyter notebook
```

Open the notebooks in order, starting from `00_prerequisites`. Each notebook is self-contained — run it top to bottom.

---

## Stack

| Category | Libraries |
| --- | --- |
| Data & Math | NumPy, Pandas, SciPy |
| Visualisation | Matplotlib, Seaborn |
| Classical ML | Scikit-learn |
| Deep Learning | PyTorch, TorchVision |
| NLP / LLMs | HuggingFace Transformers |
| MLOps | MLflow, Docker |
| Notebooks | Jupyter |

---

## Structure

Each notebook follows the same pattern:

1. **Definition** — what the concept is and why it matters
2. **Implementation** — working code built from scratch where possible
3. **Visualisation** — plots to make the concept concrete

No external datasets are required — all notebooks generate synthetic data.
