# Customer Segmentation using K-Means Clustering and Principal Component Analysis (PCA)

## Objective

The objective of this project is to segment shopping mall customers into meaningful groups based on their demographic and spending characteristics using K-Means Clustering. Principal Component Analysis (PCA) is applied to reduce the dimensionality of the dataset and visualize the customer segments in two dimensions.

## Dataset

**Mall Customer Segmentation Dataset**

**Kaggle Link:**
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

## Libraries Used

* Pandas
* NumPy
* Matplotlib
* Scikit-learn

## Methodology

1. Loaded the Mall Customer Segmentation dataset using Pandas.
2. Checked for missing values and removed the unnecessary `CustomerID` column.
3. Encoded the categorical feature (`Gender`) using `LabelEncoder`.
4. Standardized the numerical features using `StandardScaler`.
5. Applied the Elbow Method to determine the optimal number of clusters.
6. Trained a K-Means Clustering model using the selected number of clusters.
7. Assigned cluster labels to each customer.
8. Applied Principal Component Analysis (PCA) to reduce the data to two principal components.
9. Visualized the customer segments using scatter plots and PCA.

## Results

The Elbow Method indicated that **5 clusters** provided an appropriate balance between cluster compactness and simplicity. The K-Means algorithm successfully grouped customers with similar spending behaviour and income levels. PCA effectively reduced the dataset to two dimensions, making the clusters easier to visualize and interpret.

## Conclusion

This project demonstrated that K-Means Clustering is an effective technique for customer segmentation and can help businesses identify distinct customer groups for targeted marketing and personalized services. PCA simplified the visualization of high-dimensional customer data while preserving most of the important information. Although K-Means requires the number of clusters to be specified in advance and may be sensitive to initial centroid selection, it remains a simple and efficient clustering algorithm for exploratory data analysis and business decision-making.
