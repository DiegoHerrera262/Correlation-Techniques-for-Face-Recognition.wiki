In order to illustrate the capabilities of linear correlation filters for facial recognition, the captured datasets where used to develop a classifier based on facial features using MACE and HBCOM filters. By ROC analysis, the optimal threshold values for the classifiers where computed and the corresponding performance indicators where calculated. The results are presented bellow.

## MACE

The simulations for this filter were carried out using the corresponding protocol described in the Readme. The following parameters were used when building the filters:

|Subject|Ref. Imag.|Num. Images|
|:-----:|:-------:|:----------:|
|A|2|2|
|D|12|2|
|G|102|2|
|N|39|2|

The following ROC curves were obtained carrying out the process described in the methodology. The figures correspond to A (upper left), D (upper right), N (bottom left) and G (bottom right).

<p align="center">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ideal_MACE_ROC_Andres.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ideal_MACE_ROC_Diego.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ideal_MACE_ROC_German.png">
<img width="400" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/ideal_MACE_ROC_Nicolas.png">
</p>

From the plots above, the optimal threshold metric was computed, and also the performance indicators associated to the classifier algorithm.

|Subject|Threshold|TPR|FPR|FNR|TPR|
|:-----:|:-------:|:-:|:-:|:-:|:-:|
|A|20.2|0.9849|0.0101|0.0151|0.9899|
|D|21.7|0.9950|0.0017|0.0050|0.9983|
|N|10.8|0.8442|0.1608|0.1558|0.8392|
|G|23.4|0.9598|0.0469|0.0402|0.9531|

## HBCOM

The simulations for this filter were carried out using the corresponding protocol described in the Readme. The following parameters were used when building the filters:

|Subject|Ref. Imag.|Num. Images|
|:-----:|:-------:|:----------:|
|A|46|4|
|D|1|4|
|N|165|4|
|G|40|4|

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
|A|7.13|1.000|0.000|0.000|1.000|
|D|7.75|1.000|0.000|0.000|1.000|
|N|5.66|0.8241|0.2211|0.1759|0.7789|
|G|6.27|1.000|0.000|0.000|1.000|

Now, based on these results, is clear that both filters show an acceptable discrimination since the false positive rate is significantly small in most cases and correspondingly, true positive rate values are all above 80%, which is the ideal range of accuracy set out as the ultimate goal. Furthermore, the HBCOM filter designed for this work exhibits a remarkable behaviour on account of the fact that its results are largely ideal as it is portraied  on the indicators. Consequently, the HBCOM filter is presented as the utmost result of the project in terms of reliability and efficiency. 