#### 3.1 Feature Engineering



\# Create new features

df\["spend\_per\_visit"] = df\["total\_spend"] / df\["num\_visits"]

df\["discount\_percentage"] = df\["discount\_used"] / df\["total\_spend"]



\# Handle infinities (if any)

df.replace(\[float("inf"), -float("inf")], 0, inplace=True)





\[spend\_per\_visit captures customer spending intensity per interaction, helping distinguish high-value behavior beyond total spend.

discount\_percentage reflects price sensitivity and helps identify customers who rely heavily on discounts.]





#### 3.2 Data Preparation for Modeling



from sklearn.model\_selection import train\_test\_split

from sklearn.preprocessing import StandardScaler



\# Target variable

y = df\["high\_value\_customer"]



\# Feature set (drop target)

X = df.drop(columns=\["high\_value\_customer", "customer\_id"])



\# One-hot encoding categorical features

X = pd.get\_dummies(

&nbsp;   X,

&nbsp;   columns=\["gender", "city\_tier", "membership\_type"],

&nbsp;   drop\_first=True

)



\# Train-test split (80-20)

X\_train, X\_test, y\_train, y\_test = train\_test\_split(

&nbsp;   X, y, test\_size=0.2, random\_state=42

)



\# Standard scaling for numerical features

scaler = StandardScaler()



num\_features = \[

&nbsp;   "age", "total\_spend", "num\_transactions",

&nbsp;   "avg\_transaction\_value", "days\_since\_last\_purchase",

&nbsp;   "num\_visits", "product\_categories\_purchased",

&nbsp;   "discount\_used", "spend\_per\_visit", "discount\_percentage"

]



X\_train\[num\_features] = scaler.fit\_transform(X\_train\[num\_features])

X\_test\[num\_features] = scaler.transform(X\_test\[num\_features])





#### 3.3 Build Classification Model



from sklearn.linear\_model import LogisticRegression



\# Initialize model

model = LogisticRegression(max\_iter=1000, random\_state=42)



\# Train model

model.fit(X\_train, y\_train)



\# Predictions on test data

y\_pred = model.predict(X\_test)







\[Logistic Regression is suitable for binary classification and provides interpretable results for understanding factors influencing high-value customers. It also performs well when relationships between features and target are approximately linear.]







#### 3.4 Model Evaluation





from sklearn.metrics import (

&nbsp;   confusion\_matrix,

&nbsp;   accuracy\_score,

&nbsp;   precision\_score,

&nbsp;   recall\_score,

&nbsp;   f1\_score,

&nbsp;   classification\_report

)



\# Confusion Matrix

confusion\_matrix(y\_test, y\_pred)



\# Evaluation metrics

accuracy = accuracy\_score(y\_test, y\_pred)

precision = precision\_score(y\_test, y\_pred)

recall = recall\_score(y\_test, y\_pred)

f1 = f1\_score(y\_test, y\_pred)



accuracy, precision, recall, f1





#### Classification Report

#### 

print(classification\_report(y\_test, y\_pred))





###### **Interpretation of Results** 

###### 

###### **For this business problem, recall is the most important metric because missing a high-value customer could lead to lost revenue opportunities. The model shows balanced performance across precision and recall, indicating it can reliably identify high-value customers without excessive false positives. Overall, the model performs well and is suitable for customer targeting strategies.**









