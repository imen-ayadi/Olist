# Olist E-commerce: ETL, BI and Machine Learning

End-to-end academic project on the public Olist Brazilian e-commerce dataset (~99k orders, 2016–2018): a Talend ETL into a star-schema warehouse, a Power BI report on sales and product performance, and a comparison of four classifiers that predict a product's category from its physical and transaction attributes.

Recognised with a Best Project Award in 2023.

## Business questions

- Which product categories, sellers and regions drive revenue?
- How do payment behaviour, freight cost and delivery relate to sales?
- Can a product's category be inferred from its size, weight, price and payment data (useful for catalogue quality checks when listings are mis-categorised)?

## Architecture

```
Olist CSV files ──► Talend ETL ──► Star schema (ODS → dimensions + fact) ──► Power BI report
                                         │
                                         └──► Flat ML extract ──► Python notebooks (KNN, SVM, Decision Tree, XGBoost)
```

### Data model

A fact table of order items linked to date, product, seller, order and location dimensions.

![Star schema (UML)](https://github.com/user-attachments/assets/9e137a25-9f88-42c2-ba6b-831c7fc1807d)

### ETL (Talend)

Jobs load the raw CSVs into an operational data store, clean and conform them, then populate each dimension and the fact table.

![Talend job 1](https://github.com/user-attachments/assets/b9e32403-87d3-4658-ba53-5f3051ea20df)
![Talend job 2](https://github.com/user-attachments/assets/22919bb9-82a8-4824-bad7-a9e58f6d63e0)
![Talend job 3](https://github.com/user-attachments/assets/5a7972f8-7f4f-4eaa-8290-74dfbb9bdd79)
![Talend job 4](https://github.com/user-attachments/assets/b3ee71a0-fe54-494b-b252-89927def58c8)

The Talend project files themselves are not in this repository; the screenshots document the job design.

## Power BI report

The report covers sales performance, products and categories, and geographic distribution. The report file is `BRASIL/projet PI.pbix`.

![Report page 1](https://github.com/user-attachments/assets/4d6f5c3e-a300-4548-b66a-60793dc0c0ab)
![Report page 2](https://github.com/user-attachments/assets/b889673c-d022-4783-9406-4a5b2221e38b)
![Report page 3](https://github.com/user-attachments/assets/57394840-61fe-4522-a8c2-556f425c6f4c)

## Machine learning: product-category classification

**Task.** Multi-class classification of a product into one of six category groups (the most frequent categories were kept and the remainder labelled *Others* and dropped), giving 33,309 rows after cleaning.

**Features.** Product weight and dimensions (length, height, width), price, freight value, payment value and number of payment instalments.

**Method.** 80/20 train–test split; hyperparameters tuned with grid or randomised search; evaluation with accuracy, per-class precision/recall/F1 and confusion matrices.

| Model | Notebook | Test accuracy |
| --- | --- | --- |
| XGBoost (max_depth 7, 1,000 trees, lr 0.1) | `xgboost.ipynb` | **88.4%** |
| Decision tree (default depth) | `decisiontree.ipynb` | 84.8% |
| KNN (tuned with RandomizedSearchCV) | `KNN PI.ipynb` | 77.9% |
| SVM (RBF kernel, C = 100) | `svm.ipynb` | 59.3% |

XGBoost performed best on every class (per-class F1 between 0.82 and 0.93).

![Results 1](https://github.com/user-attachments/assets/9125d619-cb27-4b81-a593-b649139f5720)
![Results 2](https://github.com/user-attachments/assets/6403ff90-d432-4432-a3cb-4e4659494479)
![Results 3](https://github.com/user-attachments/assets/f2202ff9-8746-4272-b16e-536c0241079b)
![Results 4](https://github.com/user-attachments/assets/b8c5769f-e2f8-4228-8479-dce9f280d181)

**Limitations.** Each model uses a different random split, so the figures are comparable only approximately; a shared split or cross-validation would make the comparison stricter.

## Repository structure

```
BRASIL/                     Raw Olist CSVs (zipped), intermediate tables, ML extract, model diagrams, report screenshots
BRASIL/projet PI.pbix       Power BI report
BRASIL/conception_PI.mdj    StarUML data model
xgboost.ipynb               XGBoost model
decisiontree.ipynb          Decision tree model
KNN PI.ipynb                K-nearest neighbours model
svm.ipynb                   Support vector machine model
requirements.txt            Python dependencies for the notebooks
```

## How to run the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

The notebooks read a semicolon-separated file named `ml.csv` from the working directory. `BRASIL/ML1.csv` has the same column layout; copy it to the repository root as `ml.csv` before running.

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), released under CC BY-NC-SA 4.0.

## Tools

Talend Open Studio, StarUML, Power BI, Python (pandas, scikit-learn, XGBoost, seaborn, matplotlib), Jupyter.
