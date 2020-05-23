## F1-Score
* measure of a test's accuracy
* considers both the **Precision** and the **Recall** to compute the score

![precision]

![recall]

![f1]

## Geometric Mean (G-Mean)
* defined as the n-th root of the product of n numbers

## Geometric Mean Error

![gmean]

* True Positive Rate (TPR) is a synonym for **Recall** and **Sensitivity** and is defined as follows:

![tpr]

* True Negative Rate (TNR) is a synonym for **Specificity** and is defined as follows:

![tnr]

* False Positive Rate (FPR) is defined as follows:

![fpr]

## [Area Under Curve (AUC)](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc)

* an ROC curve is a graph showing the performance of a classification model by plotting **TPR** and **FPR**
* AUC stands for "Area under the ROC Curve" and measures the two-dimensional area underneath the ROC curve from (0,0) to (1,1)

[precision]: https://chart.apis.google.com/chart?cht=tx&chl=Precision=\frac{TP}{TP%2BFP}
[recall]: https://chart.apis.google.com/chart?cht=tx&chl=Recall=\frac{TP}{TP%2BFN}
[f1]: https://chart.apis.google.com/chart?cht=tx&chl=F_1=2\cdot{}\frac{Precision\cdot{}Recall}{Precision%2BRecall}=2\cdot\frac{2\cdot{}TP}{2\cdot{}TP%2BFP%2BFN}

[gmean]: https://chart.apis.google.com/chart?cht=tx&chl=\epsilon_{gm}=1-\sqrt{TPR\cdot{}TNR}

[tpr]: https://chart.apis.google.com/chart?cht=tx&chl=TPR=\frac{TP}{TP%2BFN}
[tnr]: https://chart.apis.google.com/chart?cht=tx&chl=TNR=\frac{TN}{TN%2BFP}
[fpr]: https://chart.apis.google.com/chart?cht=tx&chl=FPR=\frac{FP}{FP%2BTN}