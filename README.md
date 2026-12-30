{
 "metadata": {
  "kernelspec": {
   "language": "python",
   "display_name": "Python 3",
   "name": "python3"
  },
  "language_info": {
   "name": "python",
   "version": "3.13.16",
   "mimetype": "text/x-python",
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "pygments_lexer": "ipython3",
   "nbconvert_exporter": "python",
   "file_extension": ".py"
  },
  "kaggle": {
   "accelerator": "none",
   "dataSources": [],
   "dockerImageVersionId": 28755,
   "isInternetEnabled": false,
   "language": "python",
   "sourceType": "notebook",
   "isGpuEnabled": false
  }
 },
 "nbformat_minor": 4,
 "nbformat": 4,
 "cells": [
  {
   "cell_type": "markdown",
   "source": [
    "## Amaç\n",
    "\n",
    "Bu çalışmanın amacı, `fashion_products.csv` içindeki 1.000 moda ürününün puanlarını ürün adı, kategori ve toplam puan payı bakımından karşılaştırarak öneri sistemi için betimsel bir temel oluşturmaktır. Ürün adı bazında puan toplamı ve ortalaması hesaplanmış, kategori dağılımı incelenmiş ve ürün grupları toplam puan içindeki payına göre sıralanmıştır."
   ],
   "metadata": {}
  },
  {
   "cell_type": "code",
   "source": "import pandas as pd\ndf = pd.read_csv(\"/kaggle/input/datasets/yusufbaranyildiz/bbnkm/fashion_products.csv\")\n",
   "metadata": {
    "_uuid": "8f2839f25d086af736a60e9eeb907d3b93b6e0e5",
    "_cell_guid": "b1076dfc-b9ad-4769-8c92-a6c4dae69d19",
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T19:47:28.808552Z",
     "iopub.execute_input": "2026-12-22T19:47:28.809454Z",
     "iopub.status.idle": "2026-12-22T19:47:29.395371Z",
     "shell.execute_reply.started": "2026-12-22T19:47:28.809368Z",
     "shell.execute_reply": "2026-12-22T19:47:29.394250Z"
    }
   },
   "outputs": [],
   "execution_count": 1
  },
  {
   "cell_type": "code",
   "source": "df.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T19:47:29.397286Z",
     "iopub.execute_input": "2026-12-22T19:47:29.397711Z",
     "iopub.status.idle": "2026-12-22T19:47:29.439454Z",
     "shell.execute_reply.started": "2026-12-22T19:47:29.397683Z",
     "shell.execute_reply": "2026-12-22T19:47:29.438477Z"
    }
   },
   "outputs": [
    {
     "execution_count": 2,
     "output_type": "execute_result",
     "data": {
      "text/plain": "   User ID  Product ID Product Name   Brand         Category  Price    Rating  \\\n0       19           1        Dress  Adidas    Men's Fashion     40  1.043159   \n1       97           2        Shoes     H&M  Women's Fashion     82  4.026416   \n2       25           3        Dress  Adidas  Women's Fashion     44  3.337938   \n3       57           4        Shoes    Zara    Men's Fashion     23  1.049523   \n4       79           5      T-shirt  Adidas    Men's Fashion     79  4.302773   \n\n    Color Size  \n0   Black   XL  \n1   Black    L  \n2  Yellow   XL  \n3   White    S  \n4   Black    M  ",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>User ID</th>\n      <th>Product ID</th>\n      <th>Product Name</th>\n      <th>Brand</th>\n      <th>Category</th>\n      <th>Price</th>\n      <th>Rating</th>\n      <th>Color</th>\n      <th>Size</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>19</td>\n      <td>1</td>\n      <td>Dress</td>\n      <td>Adidas</td>\n      <td>Men's Fashion</td>\n      <td>40</td>\n      <td>1.043159</td>\n      <td>Black</td>\n      <td>XL</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>97</td>\n      <td>2</td>\n      <td>Shoes</td>\n      <td>H&amp;M</td>\n      <td>Women's Fashion</td>\n      <td>82</td>\n      <td>4.026416</td>\n      <td>Black</td>\n      <td>L</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>25</td>\n      <td>3</td>\n      <td>Dress</td>\n      <td>Adidas</td>\n      <td>Women's Fashion</td>\n      <td>44</td>\n      <td>3.337938</td>\n      <td>Yellow</td>\n      <td>XL</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>57</td>\n      <td>4</td>\n      <td>Shoes</td>\n      <td>Zara</td>\n      <td>Men's Fashion</td>\n      <td>23</td>\n      <td>1.049523</td>\n      <td>White</td>\n      <td>S</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>79</td>\n      <td>5</td>\n      <td>T-shirt</td>\n      <td>Adidas</td>\n      <td>Men's Fashion</td>\n      <td>79</td>\n      <td>4.302773</td>\n      <td>Black</td>\n      <td>M</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 2
  },
  {
   "cell_type": "code",
   "source": "ratings = df[[\"User ID\", \"Product ID\", \"Rating\",\"Product Name\"]]\nitems = df[[\"Product ID\", \"Product Name\", \"Brand\", \"Category\", \"Color\", \"Size\"]]",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:16:24.279568Z",
     "iopub.execute_input": "2026-12-22T20:16:24.279834Z",
     "iopub.status.idle": "2026-12-22T20:16:24.285869Z",
     "shell.execute_reply.started": "2026-12-22T20:16:24.279814Z",
     "shell.execute_reply": "2026-12-22T20:16:24.285033Z"
    }
   },
   "outputs": [],
   "execution_count": 21
  },
  {
   "cell_type": "code",
   "source": "df.isnull().sum()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T19:47:29.456049Z",
     "iopub.execute_input": "2026-12-22T19:47:29.456345Z",
     "iopub.status.idle": "2026-12-22T19:47:29.474740Z",
     "shell.execute_reply.started": "2026-12-22T19:47:29.456326Z",
     "shell.execute_reply": "2026-12-22T19:47:29.473842Z"
    }
   },
   "outputs": [
    {
     "execution_count": 4,
     "output_type": "execute_result",
     "data": {
      "text/plain": "User ID         0\nProduct ID      0\nProduct Name    0\nBrand           0\nCategory        0\nPrice           0\nRating          0\nColor           0\nSize            0\ndtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 4
  },
  {
   "cell_type": "code",
   "source": "df.shape",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T19:47:29.475914Z",
     "iopub.execute_input": "2026-12-22T19:47:29.476579Z",
     "iopub.status.idle": "2026-12-22T19:47:29.488112Z",
     "shell.execute_reply.started": "2026-12-22T19:47:29.476541Z",
     "shell.execute_reply": "2026-12-22T19:47:29.487332Z"
    }
   },
   "outputs": [
    {
     "execution_count": 5,
     "output_type": "execute_result",
     "data": {
      "text/plain": "(1000, 9)"
     },
     "metadata": {}
    }
   ],
   "execution_count": 5
  },
  {
   "cell_type": "code",
   "source": "items.Category.value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T19:47:29.489117Z",
     "iopub.execute_input": "2026-12-22T19:47:29.489684Z",
     "iopub.status.idle": "2026-12-22T19:47:29.509435Z",
     "shell.execute_reply.started": "2026-12-22T19:47:29.489651Z",
     "shell.execute_reply": "2026-12-22T19:47:29.508608Z"
    }
   },
   "outputs": [
    {
     "execution_count": 6,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Category\nKids' Fashion      351\nWomen's Fashion    327\nMen's Fashion      322\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 6
  },
  {
   "cell_type": "code",
   "source": "ratings.Rating.value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T19:47:29.510521Z",
     "iopub.execute_input": "2026-12-22T19:47:29.510825Z",
     "iopub.status.idle": "2026-12-22T19:47:29.533090Z",
     "shell.execute_reply.started": "2026-12-22T19:47:29.510788Z",
     "shell.execute_reply": "2026-12-22T19:47:29.532301Z"
    }
   },
   "outputs": [
    {
     "execution_count": 7,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Rating\n3.093553    1\n1.043159    1\n4.026416    1\n3.337938    1\n1.049523    1\n           ..\n2.699736    1\n1.601194    1\n2.921004    1\n3.670412    1\n1.422716    1\nName: count, Length: 1000, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 7
  },
  {
   "cell_type": "code",
   "source": "df.describe()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:07:49.929571Z",
     "iopub.execute_input": "2026-12-22T20:07:49.930383Z",
     "iopub.status.idle": "2026-12-22T20:07:49.955068Z",
     "shell.execute_reply.started": "2026-12-22T20:07:49.930344Z",
     "shell.execute_reply": "2026-12-22T20:07:49.954473Z"
    }
   },
   "outputs": [
    {
     "execution_count": 10,
     "output_type": "execute_result",
     "data": {
      "text/plain": "          User ID   Product ID        Price       Rating\ncount  1000.00000  1000.000000  1000.000000  1000.000000\nmean     50.41900   500.500000    55.785000     2.993135\nstd      28.78131   288.819436    26.291748     1.153185\nmin       1.00000     1.000000    10.000000     1.000967\n25%      26.00000   250.750000    33.000000     1.992786\n50%      50.00000   500.500000    57.000000     2.984003\n75%      75.00000   750.250000    78.250000     3.985084\nmax     100.00000  1000.000000   100.000000     4.987964",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>User ID</th>\n      <th>Product ID</th>\n      <th>Price</th>\n      <th>Rating</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>count</th>\n      <td>1000.00000</td>\n      <td>1000.000000</td>\n      <td>1000.000000</td>\n      <td>1000.000000</td>\n    </tr>\n    <tr>\n      <th>mean</th>\n      <td>50.41900</td>\n      <td>500.500000</td>\n      <td>55.785000</td>\n      <td>2.993135</td>\n    </tr>\n    <tr>\n      <th>std</th>\n      <td>28.78131</td>\n      <td>288.819436</td>\n      <td>26.291748</td>\n      <td>1.153185</td>\n    </tr>\n    <tr>\n      <th>min</th>\n      <td>1.00000</td>\n      <td>1.000000</td>\n      <td>10.000000</td>\n      <td>1.000967</td>\n    </tr>\n    <tr>\n      <th>25%</th>\n      <td>26.00000</td>\n      <td>250.750000</td>\n      <td>33.000000</td>\n      <td>1.992786</td>\n    </tr>\n    <tr>\n      <th>50%</th>\n      <td>50.00000</td>\n      <td>500.500000</td>\n      <td>57.000000</td>\n      <td>2.984003</td>\n    </tr>\n    <tr>\n      <th>75%</th>\n      <td>75.00000</td>\n      <td>750.250000</td>\n      <td>78.250000</td>\n      <td>3.985084</td>\n    </tr>\n    <tr>\n      <th>max</th>\n      <td>100.00000</td>\n      <td>1000.000000</td>\n      <td>100.000000</td>\n      <td>4.987964</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 10
  },
  {
   "cell_type": "code",
   "source": "import numpy as np",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:11:00.285290Z",
     "iopub.execute_input": "2026-12-22T20:11:00.285993Z",
     "iopub.status.idle": "2026-12-22T20:11:00.290360Z",
     "shell.execute_reply.started": "2026-12-22T20:11:00.285965Z",
     "shell.execute_reply": "2026-12-22T20:11:00.289838Z"
    }
   },
   "outputs": [],
   "execution_count": 13
  },
  {
   "cell_type": "code",
   "source": "pm=ratings.groupby('Product Name').agg({'Rating':[np.size,np.sum,np.mean]})\npm",
   "metadata": {
    "execution": {
     "iopub.status.busy": "2026-12-22T20:16:44.969381Z",
     "iopub.execute_input": "2026-12-22T20:16:44.969670Z",
     "iopub.status.idle": "2026-12-22T20:16:44.984827Z",
     "shell.execute_reply.started": "2026-12-22T20:16:44.969647Z",
     "shell.execute_reply": "2026-12-22T20:16:44.984166Z"
    },
    "trusted": true
   },
   "outputs": [
    {
     "name": "stderr",
     "text": "/tmp/ipykernel_50/1754846837.py:1: FutureWarning: The provided callable <function sum at 0x7dcacc0268e0> is currently using SeriesGroupBy.sum. In a future version of pandas, the provided callable will be used directly. To keep current behavior pass the string \"sum\" instead.\n  pm=ratings.groupby('Product Name').agg({'Rating':[np.size,np.sum,np.mean]})\n/tmp/ipykernel_50/1754846837.py:1: FutureWarning: The provided callable <function mean at 0x7dcacc027ce0> is currently using SeriesGroupBy.mean. In a future version of pandas, the provided callable will be used directly. To keep current behavior pass the string \"mean\" instead.\n  pm=ratings.groupby('Product Name').agg({'Rating':[np.size,np.sum,np.mean]})\n",
     "output_type": "stream"
    },
    {
     "execution_count": 22,
     "output_type": "execute_result",
     "data": {
      "text/plain": "             Rating                      \n               size         sum      mean\nProduct Name                             \nDress           176  530.745724  3.015601\nJeans           231  687.030758  2.974159\nShoes           222  644.577195  2.903501\nSweater         170  536.864749  3.158028\nT-shirt         201  593.916679  2.954809",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead tr th {\n        text-align: left;\n    }\n\n    .dataframe thead tr:last-of-type th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr>\n      <th></th>\n      <th colspan=\"3\" halign=\"left\">Rating</th>\n    </tr>\n    <tr>\n      <th></th>\n      <th>size</th>\n      <th>sum</th>\n      <th>mean</th>\n    </tr>\n    <tr>\n      <th>Product Name</th>\n      <th></th>\n      <th></th>\n      <th></th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>Dress</th>\n      <td>176</td>\n      <td>530.745724</td>\n      <td>3.015601</td>\n    </tr>\n    <tr>\n      <th>Jeans</th>\n      <td>231</td>\n      <td>687.030758</td>\n      <td>2.974159</td>\n    </tr>\n    <tr>\n      <th>Shoes</th>\n      <td>222</td>\n      <td>644.577195</td>\n      <td>2.903501</td>\n    </tr>\n    <tr>\n      <th>Sweater</th>\n      <td>170</td>\n      <td>536.864749</td>\n      <td>3.158028</td>\n    </tr>\n    <tr>\n      <th>T-shirt</th>\n      <td>201</td>\n      <td>593.916679</td>\n      <td>2.954809</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 22
  },
  {
   "cell_type": "code",
   "source": "pm=pm.sort_values(('Rating','mean'),ascending=False)\npm",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:17:24.060197Z",
     "iopub.execute_input": "2026-12-22T20:17:24.060535Z",
     "iopub.status.idle": "2026-12-22T20:17:24.072055Z",
     "shell.execute_reply.started": "2026-12-22T20:17:24.060509Z",
     "shell.execute_reply": "2026-12-22T20:17:24.071477Z"
    }
   },
   "outputs": [
    {
     "execution_count": 24,
     "output_type": "execute_result",
     "data": {
      "text/plain": "             Rating                      \n               size         sum      mean\nProduct Name                             \nSweater         170  536.864749  3.158028\nDress           176  530.745724  3.015601\nJeans           231  687.030758  2.974159\nT-shirt         201  593.916679  2.954809\nShoes           222  644.577195  2.903501",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead tr th {\n        text-align: left;\n    }\n\n    .dataframe thead tr:last-of-type th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr>\n      <th></th>\n      <th colspan=\"3\" halign=\"left\">Rating</th>\n    </tr>\n    <tr>\n      <th></th>\n      <th>size</th>\n      <th>sum</th>\n      <th>mean</th>\n    </tr>\n    <tr>\n      <th>Product Name</th>\n      <th></th>\n      <th></th>\n      <th></th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>Sweater</th>\n      <td>170</td>\n      <td>536.864749</td>\n      <td>3.158028</td>\n    </tr>\n    <tr>\n      <th>Dress</th>\n      <td>176</td>\n      <td>530.745724</td>\n      <td>3.015601</td>\n    </tr>\n    <tr>\n      <th>Jeans</th>\n      <td>231</td>\n      <td>687.030758</td>\n      <td>2.974159</td>\n    </tr>\n    <tr>\n      <th>T-shirt</th>\n      <td>201</td>\n      <td>593.916679</td>\n      <td>2.954809</td>\n    </tr>\n    <tr>\n      <th>Shoes</th>\n      <td>222</td>\n      <td>644.577195</td>\n      <td>2.903501</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 24
  },
  {
   "cell_type": "code",
   "source": "gs=pm['Rating']['sum'].sum()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:17:57.818718Z",
     "iopub.execute_input": "2026-12-22T20:17:57.819229Z",
     "iopub.status.idle": "2026-12-22T20:17:57.826602Z",
     "shell.execute_reply.started": "2026-12-22T20:17:57.819203Z",
     "shell.execute_reply": "2026-12-22T20:17:57.825872Z"
    }
   },
   "outputs": [],
   "execution_count": 25
  },
  {
   "cell_type": "code",
   "source": "pm['Percentage']=pm['Rating']['sum'].div(gs)*100",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:18:38.730300Z",
     "iopub.execute_input": "2026-12-22T20:18:38.730975Z",
     "iopub.status.idle": "2026-12-22T20:18:38.736329Z",
     "shell.execute_reply.started": "2026-12-22T20:18:38.730946Z",
     "shell.execute_reply": "2026-12-22T20:18:38.735573Z"
    }
   },
   "outputs": [],
   "execution_count": 26
  },
  {
   "cell_type": "code",
   "source": "pm.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:18:53.823332Z",
     "iopub.execute_input": "2026-12-22T20:18:53.824131Z",
     "iopub.status.idle": "2026-12-22T20:18:53.833503Z",
     "shell.execute_reply.started": "2026-12-22T20:18:53.824105Z",
     "shell.execute_reply": "2026-12-22T20:18:53.832908Z"
    }
   },
   "outputs": [
    {
     "execution_count": 27,
     "output_type": "execute_result",
     "data": {
      "text/plain": "             Rating                       Percentage\n               size         sum      mean           \nProduct Name                                        \nSweater         170  536.864749  3.158028  17.936536\nDress           176  530.745724  3.015601  17.732100\nJeans           231  687.030758  2.974159  22.953550\nT-shirt         201  593.916679  2.954809  19.842628\nShoes           222  644.577195  2.903501  21.535185",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead tr th {\n        text-align: left;\n    }\n\n    .dataframe thead tr:last-of-type th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr>\n      <th></th>\n      <th colspan=\"3\" halign=\"left\">Rating</th>\n      <th>Percentage</th>\n    </tr>\n    <tr>\n      <th></th>\n      <th>size</th>\n      <th>sum</th>\n      <th>mean</th>\n      <th></th>\n    </tr>\n    <tr>\n      <th>Product Name</th>\n      <th></th>\n      <th></th>\n      <th></th>\n      <th></th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>Sweater</th>\n      <td>170</td>\n      <td>536.864749</td>\n      <td>3.158028</td>\n      <td>17.936536</td>\n    </tr>\n    <tr>\n      <th>Dress</th>\n      <td>176</td>\n      <td>530.745724</td>\n      <td>3.015601</td>\n      <td>17.732100</td>\n    </tr>\n    <tr>\n      <th>Jeans</th>\n      <td>231</td>\n      <td>687.030758</td>\n      <td>2.974159</td>\n      <td>22.953550</td>\n    </tr>\n    <tr>\n      <th>T-shirt</th>\n      <td>201</td>\n      <td>593.916679</td>\n      <td>2.954809</td>\n      <td>19.842628</td>\n    </tr>\n    <tr>\n      <th>Shoes</th>\n      <td>222</td>\n      <td>644.577195</td>\n      <td>2.903501</td>\n      <td>21.535185</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 27
  },
  {
   "cell_type": "code",
   "source": "pm['rank']=pm['Percentage'].rank(ascending=False)",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:19:09.437386Z",
     "iopub.execute_input": "2026-12-22T20:19:09.437856Z",
     "iopub.status.idle": "2026-12-22T20:19:09.445925Z",
     "shell.execute_reply.started": "2026-12-22T20:19:09.437831Z",
     "shell.execute_reply": "2026-12-22T20:19:09.445161Z"
    }
   },
   "outputs": [],
   "execution_count": 28
  },
  {
   "cell_type": "code",
   "source": "pm.sort_values(by='rank',ascending=True)",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-22T20:19:26.559642Z",
     "iopub.execute_input": "2026-12-22T20:19:26.560221Z",
     "iopub.status.idle": "2026-12-22T20:19:26.571553Z",
     "shell.execute_reply.started": "2026-12-22T20:19:26.560193Z",
     "shell.execute_reply": "2026-12-22T20:19:26.570932Z"
    }
   },
   "outputs": [
    {
     "execution_count": 29,
     "output_type": "execute_result",
     "data": {
      "text/plain": "             Rating                       Percentage rank\n               size         sum      mean                \nProduct Name                                             \nJeans           231  687.030758  2.974159  22.953550  1.0\nShoes           222  644.577195  2.903501  21.535185  2.0\nT-shirt         201  593.916679  2.954809  19.842628  3.0\nSweater         170  536.864749  3.158028  17.936536  4.0\nDress           176  530.745724  3.015601  17.732100  5.0",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead tr th {\n        text-align: left;\n    }\n\n    .dataframe thead tr:last-of-type th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr>\n      <th></th>\n      <th colspan=\"3\" halign=\"left\">Rating</th>\n      <th>Percentage</th>\n      <th>rank</th>\n    </tr>\n    <tr>\n      <th></th>\n      <th>size</th>\n      <th>sum</th>\n      <th>mean</th>\n      <th></th>\n      <th></th>\n    </tr>\n    <tr>\n      <th>Product Name</th>\n      <th></th>\n      <th></th>\n      <th></th>\n      <th></th>\n      <th></th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>Jeans</th>\n      <td>231</td>\n      <td>687.030758</td>\n      <td>2.974159</td>\n      <td>22.953550</td>\n      <td>1.0</td>\n    </tr>\n    <tr>\n      <th>Shoes</th>\n      <td>222</td>\n      <td>644.577195</td>\n      <td>2.903501</td>\n      <td>21.535185</td>\n      <td>2.0</td>\n    </tr>\n    <tr>\n      <th>T-shirt</th>\n      <td>201</td>\n      <td>593.916679</td>\n      <td>2.954809</td>\n      <td>19.842628</td>\n      <td>3.0</td>\n    </tr>\n    <tr>\n      <th>Sweater</th>\n      <td>170</td>\n      <td>536.864749</td>\n      <td>3.158028</td>\n      <td>17.936536</td>\n      <td>4.0</td>\n    </tr>\n    <tr>\n      <th>Dress</th>\n      <td>176</td>\n      <td>530.745724</td>\n      <td>3.015601</td>\n      <td>17.732100</td>\n      <td>5.0</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 29
  },
  {
   "cell_type": "code",
   "source": "",
   "metadata": {
    "trusted": true
   },
   "outputs": [],
   "execution_count": null
  },
  {
   "cell_type": "markdown",
   "source": [
    "## Sonuç\n",
    "\n",
    "Kategori dağılımı Kids (351), Women's (327) ve Men's (322) ürünlerden oluşuyor. Ortalama puanı en yüksek ürün grubu 3,158 ile Sweater olurken Dress 3,016, Jeans 2,974, T-shirt 2,955 ve Shoes 2,904 değerlerine sahip. Toplam puan payında ise Jeans %22,95 ile ilk sırada, Shoes %21,54 ve T-shirt %19,84 ile onu izliyor. Sweater %17,94 ve Dress %17,73 ile sonlarda yer alıyor. Böylece ortalama puan sıralaması ile toplam puan katkısı sıralaması farklılaşıyor ve ürün adedi toplam payı etkiliyor. Defterde kullanıcı-ürün benzerliği, işbirlikçi filtreleme veya kişiselleştirilmiş öneri modeli bulunmuyor. Çalışma betimsel bir puan analiziyle sınırlıdır."
   ],
   "metadata": {}
  }
 ]
}
