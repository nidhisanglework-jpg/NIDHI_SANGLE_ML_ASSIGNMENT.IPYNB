# Model Optimization and Business Insights



4.1 Hyperparameter Tuning



from sklearn.linear\_model import LogisticRegression

from sklearn.model\_selection import GridSearchCV

from sklearn.metrics import accuracy\_score, f1\_score

import pandas as pd



\# Baseline model

baseline\_model = LogisticRegression(max\_iter=1000, solver='liblinear')

baseline\_model.fit(X\_train, y\_train)



y\_pred\_base = baseline\_model.predict(X\_test)



\# Hyperparameter grid

param\_grid = {

&nbsp;   'C': \[0.01, 0.1, 1, 10],

&nbsp;   'penalty': \['l2']

}



\# GridSearchCV

grid = GridSearchCV(

&nbsp;   estimator=LogisticRegression(max\_iter=1000, solver='liblinear'),

&nbsp;   param\_grid=param\_grid,

&nbsp;   cv=3,

&nbsp;   scoring='f1'

)



grid.fit(X\_train, y\_train)



best\_model = grid.best\_estimator\_

y\_pred\_tuned = best\_model.predict(X\_test)



\# Performance comparison

performance = pd.DataFrame({

&nbsp;   "Model": \["Before Tuning", "After Tuning"],

&nbsp;   "Accuracy": \[

&nbsp;       accuracy\_score(y\_test, y\_pred\_base),

&nbsp;       accuracy\_score(y\_test, y\_pred\_tuned)

&nbsp;   ],

&nbsp;   "F1 Score": \[

&nbsp;       f1\_score(y\_test, y\_pred\_base),

&nbsp;       f1\_score(y\_test, y\_pred\_tuned)

&nbsp;   ]

})



print("Best Parameters:", grid.best\_params\_)

performance







\[Hyperparameter tuning improves model generalization by finding the optimal balance between bias and variance. Using cross-validation ensures the model performs consistently across unseen data rather than overfitting the training set.]





4.2 Feature Importance Analysis



import numpy as np

import matplotlib.pyplot as plt



feature\_importance = pd.DataFrame({

&nbsp;   "Feature": X\_train.columns,

&nbsp;   "Coefficient": best\_model.coef\_\[0]

})



feature\_importance\["Abs\_Coefficient"] = np.abs(feature\_importance\["Coefficient"])

feature\_importance = feature\_importance.sort\_values(

&nbsp;   by="Abs\_Coefficient", ascending=False

).head(8)



plt.figure()

plt.barh(feature\_importance\["Feature"], feature\_importance\["Coefficient"])

plt.xlabel("Coefficient Value")

plt.ylabel("Feature")

plt.title("Top 8 Important Features")

plt.gca().invert\_yaxis()

plt.show()





\[The most influential features strongly affect the probability of customer conversion or churn. Features with higher absolute coefficients indicate key behavioral or spending patterns that drive customer decisions. These insights help prioritize customer engagement strategies.]







#### 4.3 Business Recommendations 



* From Clustering Insights



High-value customers with frequent transactions should be targeted with loyalty rewards and personalized offers to improve retention and lifetime value.



* From Model Predictions



Customers predicted as high risk for churn should receive proactive engagement such as reminders, discounts, or re-activation campaigns to reduce attrition.



* &nbsp;From Feature Importance



Since transaction frequency and total spend are top drivers, marketing campaigns should focus on increasing repeat purchases through subscription plans or bundled offers.

