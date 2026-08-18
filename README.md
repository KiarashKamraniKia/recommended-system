# Recommendation System

A recommendation system project based on the **Online Retail** transactional dataset. The project explores product recommendation using two complementary approaches: **Word2Vec-based item similarity** and **LightGCN-based collaborative filtering**.

## 📌 Overview

This project processes real-world retail transaction data and builds recommendation models based on customer–product interactions.

The workflow includes:

* Data exploration and preprocessing
* Handling missing values
* Removing invalid transactions
* Constructing customer–product interactions
* Product representation using **Word2Vec**
* Graph-based recommendation using **LightGCN**
* Model training and evaluation using **RecBole**

## 📊 Dataset

The project uses the **Online Retail** dataset, containing transactional information from a UK-based online retailer.

The original dataset contains:

* **541,909 transactions**
* **8 features**

Main fields include:

| Field         | Description               |
| ------------- | ------------------------- |
| `InvoiceNo`   | Unique transaction number |
| `StockCode`   | Unique product code       |
| `Description` | Product description       |
| `Quantity`    | Quantity purchased        |
| `InvoiceDate` | Transaction date and time |
| `UnitPrice`   | Product unit price        |
| `CustomerID`  | Customer identifier       |
| `Country`     | Customer country          |

The dataset is **not included in this repository**.

The notebook expects the original dataset as:

```text
OnlineRetail.xlsx
```

## 🔄 Data Preprocessing

The preprocessing pipeline includes:

1. Loading the Online Retail dataset
2. Removing missing values
3. Converting `InvoiceNo` and `StockCode` to string
4. Removing transactions with non-positive quantities
5. Removing transactions with non-positive unit prices
6. Removing cancelled invoices
7. Constructing customer–product interaction data

After removing missing values, the dataset contains **406,829 records**.

The final interaction data used for LightGCN contains:

* **4,339 users**
* **3,666 items**
* **397,884 interactions**

## 🧠 Recommendation Approaches

### 1. Word2Vec Product Recommendation

Products purchased within the same transaction are treated similarly to words appearing in the same context.

Transaction baskets are constructed and used to train a **Word2Vec** model.

Configuration includes:

* Window size: `10`
* Skip-gram (`sg=1`)
* Negative sampling: `10`
* Minimum count: `1`
* Epochs: `10`
* Workers: `4`

The model learns product embeddings and retrieves similar products using cosine similarity.

For example, for:

```text
WHITE HANGING HEART T-LIGHT HOLDER
```

the model produces similar products such as:

```text
CANDLEHOLDER PINK HANGING HEART
HEART OF WICKER SMALL
ZINC METAL HEART DECORATION
LARGE WHITE HEART OF WICKER
HEART OF WICKER LARGE
```

The trained Word2Vec model contains a vocabulary of **3,665 products**.

## 🔗 2. LightGCN Recommendation

The second approach models customer–product interactions as a bipartite graph and applies **LightGCN** for collaborative filtering.

The interaction graph is constructed using:

```text
CustomerID → StockCode
```

The resulting interaction data is converted to the format required by **RecBole**.

### LightGCN Configuration

| Parameter                   |           Value |
| --------------------------- | --------------: |
| Embedding size              |              64 |
| Number of layers            |               3 |
| Epochs                      |               1 |
| Batch size                  |            1024 |
| Learning rate               |           0.001 |
| Evaluation Top-K            |              10 |
| Validation metric           |       Recall@10 |
| Train/Validation/Test split | 80% / 10% / 10% |

The experiments were performed using **RecBole 1.2.0**.

## 📈 Results

The LightGCN experiment achieved the following results:

| Metric    | Validation |   Test |
| --------- | ---------: | -----: |
| Recall@10 |     0.0462 | 0.0469 |
| NDCG@10   |     0.0512 | 0.0508 |
| Hit@10    |     0.2300 | 0.2381 |

These results correspond to the configuration and single training epoch reported in the notebook.

## 🛠️ Technologies

* Python
* Pandas
* NumPy
* Gensim
* Word2Vec
* Matplotlib
* Plotly
* RecBole
* LightGCN
* Jupyter Notebook

## 📁 Project Structure

```text
recommended-system/
│
├── Recommender system.ipynb
└── README.md
```

The dataset and generated model/data files are not included in the repository.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/KiarashKamraniKia/recommended-system.git
cd recommended-system
```

### 2. Install the required packages

```bash
pip install pandas numpy gensim matplotlib plotly recbole jupyter
```

### 3. Add the dataset

Place the original dataset in the project directory:

```text
OnlineRetail.xlsx
```

### 4. Open the notebook

```bash
jupyter notebook
```

Then open:

```text
Recommender system.ipynb
```

Run the notebook cells sequentially to reproduce the preprocessing, Word2Vec recommendation, and LightGCN experiments.

## 📚 Project Focus

This project demonstrates the application of:

* **Representation Learning**
* **Item Similarity**
* **Collaborative Filtering**
* **Graph Neural Networks**
* **Graph-based Recommendation**
* **Deep Learning for Recommender Systems**

## 👤 Author

**Kiarash KamraniKia**

Computer Engineering
Artificial Intelligence & Machine Learning
