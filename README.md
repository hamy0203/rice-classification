# Rice Variety Classification (Cammeo vs. Osmancik)\
My very first machine learning project on GitHub.\
**Goal:** Predict the rice variety from 7 measurements taken from images.\
**Method:** Data split: 80% train vs. 20% test. LogisticRegression (LG) and RandomForestClassifier (RF) using 5-fold cross-validation.\
**Results:** Average training scores were close: 0.932 (LR) vs. 0.925 (RF). LR was chosen because it is simpler (Occam's Razor philosophy).\
Final test accuracy: 0.916\
**Limits:** About 12% of Cammeo grains were misclassified, compared with 6% of Osmancik - I have not tested why. Cammeo even has fewer samples.\
The model cannot read photos directly, and it only knows two varieties, so I cannot use it on the rice in my kitchen (possibly Vietnamese ST25 variety, hehe).\
**How to run:** `pip install -r requirements.txt` > open `rice.ipynb`\
**Data source:** Rice (Cammeo and Osmansik), UCI Machine Learning Repository, http://doi.org/10.24432/C5MW4Z, CC by 4.0.\
