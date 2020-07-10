For the project, 6 datasets corresponding to different subjects were acquired using conventional webcams with a resolution of 1280x720, and an interface was developed to ease snapshot alignment. Additionally, illumination conditions were controlled by the use of common lamps, set up to achieve uniform illumination as closely as possible. A preprocessing protocol was established to reduce the noise in captured snapshots. Both data acquisition and preprocessing protocols are quite important for obtaining high discrimination rates. Once the datasets were captured, the filters were trained, using image registration, for each subject considered, and their performance assessed using ROC analysis.

## Data acquisition

The application is concerned with variations of facial expression when the face plane is fixed and parallel to the camera. Furthermore, a special target was used to center the images in the datasets right from acquisition stage and facilitate separation of the actual region of interest (i.e. the face of the subject) from the background. This highly improves the performance of the recognition filters. The set up for data acquisition included 4 light sources with proper screening (i.e. a white paper sheet) coming from opposite directions: two lateral, one above and one bellow the face of the subject. The former light source improved significantly the quality of the acquired databases. For the project, 199 snapshots were captured per subject, and stored in PNG format. For more details on the data acquisition protocol see the [webpage of the repo](https://diegoherrera262.github.io/Correlation-Techniques-for-Face-Recognition/). A sample demo of the set up is included for illustrating the protocol.

<p align="center">
  <img width="460" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/README/demoInter.png">
</p>

## Preprocessing Protocol

The project focuses on performing biometric recognition on grayscale images. This implies using a proper conversion algorithm from RGB to gray. **Image Preprocessing Toolbox** from MATLAB was used in the preprocessing. Specifically, the function ```rgb2gray```. This function converts and image from RBG to a grayscale by applying a weighted average over all red, green and blue components, reducing the image to a 2D matrix. Bellow is presented an equivalent representation of RGB to grayscale conversion for a single pixel:

``` 
GS = 0.2989 * R + 0.5870 * G + 0.1140 * B;
```

### Wiener Filter

By nature, MACE filters tend to *whiten the image spectra* which not only highlights biometric features, but also increases the noise level in the correlation plane. Hence, this type of filters is very sensitive to noise in the captured images. Since the imaging devices used were conventional webcams, the presence of random noise was inevitable. To correct that, a Wiener filter was used in the preprocessing stage. This filter is very effective in noise reduction and does not affect contrast dramatically. The application of de-noising before filter construction is improves noticeably the MACE performance. A sample of the influence of the Wiener filter is presented bellow. The correlation plane is less noisy and the peak has a smaller dispersion.

<p align="center">
  <img width="480" height="400" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/Compare_MACE.png">
</p>

For the particular case of HBCOM filter it is observed that *binarization* can reduce the noise in the correlation plane, and increase peak intensity. A sample is shown bellow. However, that preprocessing is not included in the protocol because over the considered datasets it is not clear whether it can improve the discrimination power.

<p align="center">
  <img width="480" height="400" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/Compare_HBCOM.png">
</p>

## Logarithmic Normalization

This preprocessing whitens the image plane and is a standard preprocessing technique used in most non-segmentation applications. Its implementation in MATLAB is straightforward:

```Matlab
I = log(double(I) + 1);
I = mat2num(I);
```

A demonstration of the influence of the preprocessing in the discrimination capabilities of the correlation filters is shown bellow. The images show the comparative PSR distributions over true-class and false-class datasets for a filter devised using 2 samples from a database. In the upper corner left, only RGB conversion. In the upper right corner, RGB conversion and Log filter. In the bottom left corner, only RGB conversion and Wiener filter. In the bottom right, the three techniques. A comparison of the mean PSR metrics of the sets shows that the three procedures combined produce the highest discrimination.

<p align="center">
  <img width="360" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/RGB2GRAY_AlejoVsLeo.png">
<img width="360" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/Log_AlejoVsLeo.png">
<img width="360" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/Wien_AlejoVsLeo.png">
<img width="360" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/WienPlusLog_AlejoVsLeo.png">
</p>

## Filter Construction and Training

Image registration was automated inside the routines used. However, the discrimination capabilities of the filter depend on the set of training images used, their number and the template image used to base the filter construction process. This is illustrated in the figure bellow. Therefore, several training sets of different sizes were used to build filters and only those that produce filters with the highest discrimination between true class and false class were assessed in ROC space. The quantitative criterion was the difference between the mean PSR value of the correlation plane over true class sets and false class sets.

<p align="center">
  <img width="360" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/DemoTrainingBad.png">
<img width="360" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/Images_for_wiki/DemoTrainingGood.png">
</p>

For the above mentioned filters, a classifier algorithm was associated. This algorithm simply thresholds the PSR value of the correlation output of a query image and makes a binary decision. By varying the threshold value, ROC plots were generated for filters associated to all subjects considered. Locating the threshold values that are nearest to the (0,1) corner in ROC space, the ideal parameters of the classifier were established. Furthermore, computation of confusion matrix is used to estimate the performance indicators of the biometric classification algorithms.
