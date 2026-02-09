# **DATA EXPLORATION AND PREPROCESSING**

#### 

#### **1 Load and Inspect the Data**



import pandas as pd

import matplotlib.pyplot as plt

import seaborn as sns



\# Load dataset

df = pd.read\_csv("customer\_data.csv")



\# Display first 10 rows

df.head(10)



\# Shape of dataset

df.shape



\# Data types and null values

df.info()



\# Summary statistics

df.describe(include="all")



#### 2 **Handle Missing Values**



**# Identify missing values**

**df.isnull().sum()**



**# Fill numerical columns with median**

**num\_cols = df.select\_dtypes(include=\["int64", "float64"]).columns**

**df\[num\_cols] = df\[num\_cols].fillna(df\[num\_cols].median())**



**# Fill categorical columns with mode**

**cat\_cols = df.select\_dtypes(include="object").columns**

**for col in cat\_cols:**

    **df\[col] = df\[col].fillna(df\[col].mode()\[0])**



**# Verify missing values are handled**

**df.isnull().sum()**



#### **3 Handle Duplicates**



**# Check duplicate rows based on customer\_id**

**df.duplicated(subset="customer\_id").sum()**



**# Remove duplicates**

**df = df.drop\_duplicates(subset="customer\_id")**



**# Verify duplicates removed**

**df.duplicated(subset="customer\_id").sum()**





#### **4 Basic Exploratory Analysis**



**# Gender distribution**

**df\["gender"].value\_counts()**



**# Membership type distribution**

**df\["membership\_type"].value\_counts()**



**# High value customer distribution**

**df\["high\_value\_customer"].value\_counts()**





#### **5 Visualizations**

#### **1. Histogram of Total Spend**



**plt.figure(figsize=(8,5))**

**sns.histplot(df\["total\_spend"], bins=10)**

**plt.title("Distribution of Total Spend")**

**plt.xlabel("Total Spend")**

**plt.ylabel("Frequency")**

**plt.show()**



#### **2. Box Plot of Total Spend by Membership Type**



**plt.figure(figsize=(8,5))**

**sns.boxplot(x="membership\_type", y="total\_spend", data=df)**

**plt.title("Total Spend by Membership Type")**

**plt.xlabel("Membership Type")**

**plt.ylabel("Total Spend")**

**plt.show()**



#### **6 Observations**



1. **The distribution of total spending is right-skewed, indicating a small number of customers contribute very high spending.**

2. **Platinum members have the highest median and variability in total spending compared to Gold and Silver members.**

3. **The majority of customers are non–high-value customers, though high-value customers still represent a significant segment.**



















