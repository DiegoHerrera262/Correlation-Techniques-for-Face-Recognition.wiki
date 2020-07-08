For demonstrating the capabilities of linear correlation filters for facial recognition, the captured datasets where used to develop a classifier based on facial features using MACE and HBCOM filters. By ROC analysis, the optimal threshold values for the classifiers where computed and the corresponding performance indicators where calculated. The results are presented bellow.

## MACE

The simulations for this filter were carried out using the corresponding protocol described in the Readme. The following parameters were used when building the filters:

|Subject|Ref. Imag.|Num. Images|
|:-----:|:-------:|:----------:|
|A|1|4|
|D|2|4|
|N|3|4|
|G|4|4|

The following ROC curves were obtained carrying out the process described in the methodology. The figures correspond to A (upper left), D (upper right), N (bottom left) and G (bottom right).

<p align="center">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_Andres_HBCOM.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_Diego_HBCOM.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_Nicolas_HBCOM.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_German_HBCOM.png">
</p>

From the plots above, the optimal threshold metric was computed, and also the performance indicators associated to the classifier algorithm.

|Subject|Threshold|TPR|FPR|FNR|TPR|
|:-----:|:-------:|:-:|:-:|:-:|:-:|
|A|9.5899|1|0|0|1|
|D|8.8388|1|0.0034|0|0.9966|
|N|5.9093|0.8995|0.0972|0.1005|0.9028|
|G|7.1801|1|0|0|1|

## HBCOM

The simulations for this filter were carried out using the corresponding protocol described in the Readme. The following parameters were used when building the filters:

|Subject|Ref. Imag.|Num. Images|
|:-----:|:-------:|:----------:|
|A|1|4|
|D|2|4|
|N|3|4|
|G|4|4|

The following ROC curves were obtained carrying out the process described in the methodology. The figures correspond to A (upper left), D (upper right), N (bottom left) and G (bottom right).

<p align="center">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_Andres_HBCOM.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_Diego_HBCOM.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_Nicolas_HBCOM.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ROC_Space_for_German_HBCOM.png">
</p>

From the plots above, the optimal threshold metric was computed, and also the performance indicators associated to the classifier algorithm.

|Subject|Threshold|TPR|FPR|FNR|TPR|
|:-----:|:-------:|:-:|:-:|:-:|:-:|
|A|9.5899|1|0|0|1|
|D|8.8388|1|0.0034|0|0.9966|
|N|5.9093|0.8995|0.0972|0.1005|0.9028|
|G|7.1801|1|0|0|1|