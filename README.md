# DeliverTime and OrderInsight

Two questions about food delivery: how long will this order take, and what kinds of orders do people make?

![An order, its estimated time and the type of order it looks like](docs/screenshots/estimate.png)

**Made with** Python, pandas, scikit-learn, Matplotlib and Seaborn.

## Try it

Download the repository and open `demo/index.html` in a browser. There is nothing to install. The demo uses a simple sample formula with the same inputs, because the trained model and the dataset are not in this repository.

## What the notebook does

```mermaid
flowchart LR
    A[172,941 orders] --> B[Clean and fill gaps]
    B --> C[Hour, day, order size, weather, traffic]
    C --> D[Delivery time: random forest and linear regression]
    C --> E[Order types: K-Means]
```

- **Delivery time** is predicted from the order, the hour, and how many delivery partners are free. It is measured with MAE, RMSE and R2.
- **Order types** are found with K-Means, for 2 and 4 groups. The groups overlap: the silhouette scores stay between 0.11 and 0.13.

## Run it

Open `Projet_ML_.ipynb` in Google Colab, add `datadelevry.csv` to your Drive and set its path. The libraries are in `requirements.txt`.

## Team

Eya Guirat, Amal El Jazi, Samar Touil and Ines Moalla, at ESPRIT.
