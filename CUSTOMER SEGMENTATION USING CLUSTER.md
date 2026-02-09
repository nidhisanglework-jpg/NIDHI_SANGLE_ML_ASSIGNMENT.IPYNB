# CUSTOMER SEGMENTATION USING CLUSTERING

#### 

#### 2.1 Prepare Data for Clustering



import pandas as pd

from sklearn.preprocessing import StandardScaler



\# Load dataset

df = pd.read\_csv("customer\_data.csv")



\# Fill missing numerical values with median

num\_cols = df.select\_dtypes(include=\["int64", "float64"]).columns

df\[num\_cols] = df\[num\_cols].fillna(df\[num\_cols].median())



\# Select numerical features

features = \[

&nbsp;   "age",

&nbsp;   "total\_spend",

&nbsp;   "num\_transactions",

&nbsp;   "avg\_transaction\_value",

&nbsp;   "days\_since\_last\_purchase",

&nbsp;   "num\_visits"

]



X = df\[features]



\# Apply Standard Scaling

scaler = StandardScaler()

X\_scaled = scaler.fit\_transform(X)





\[Scaling is required because K-means clustering is distance-based, and features with larger numerical ranges can dominate the distance calculation. Standardization ensures all features contribute equally to cluster formation.]



#### 2.2 Determine Optimal Number of Clusters



from sklearn.cluster import KMeans

import matplotlib.pyplot as plt



wcss = \[]



for k in range(2, 9):

&nbsp;   kmeans = KMeans(n\_clusters=k, random\_state=42)

&nbsp;   kmeans.fit(X\_scaled)

&nbsp;   wcss.append(kmeans.inertia\_)



\# Elbow curve

plt.figure()

plt.plot(range(2, 9), wcss, marker='o')

plt.xlabel("Number of Clusters (K)")

plt.ylabel("WCSS")

plt.title("Elbow Method for Optimal K")

plt.show()



\[The elbow point appears at K = 4, where the reduction in WCSS starts to slow down significantly. This indicates that increasing clusters beyond 4 provides diminishing returns in reducing within-cluster variance. Hence, K = 4 is chosen as the optimal number of clusters.]





#### 2.3 Apply K-means Clustering



\# Apply KMeans with K = 4

kmeans = KMeans(n\_clusters=4, random\_state=42)

df\["customer\_segment"] = kmeans.fit\_predict(X\_scaled)



\# Count of customers in each cluster

df\["customer\_segment"].value\_counts()



\# Mean values of features for each cluster

df.groupby("customer\_segment")\[features].mean()





### **Customer Segment Profiles** 



Cluster 0



Customers in this segment show moderate spending and transaction frequency with average visit counts. They represent regular customers who engage consistently but are not heavy spenders.



Cluster 1



This segment consists of high-spending customers with frequent transactions and higher average transaction values. These customers are likely premium or loyal customers and contribute significantly to total revenue.



Cluster 2



Customers in this group have lower spending, fewer transactions, and longer gaps since last purchase. They may be infrequent or at-risk customers who need re-engagement strategies.



Cluster 3



This cluster includes customers with moderate to high visits but controlled spending behavior. They are active users who may respond well to targeted offers and upselling strategies.

















































