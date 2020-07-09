For the project, 4 datasets corresponding to different subjects were acquired using conventional webcams with a resolution of 1280x720, and an interface was developed to ease snapshot alignment. Additionally, illumination conditions were controlled by the use of common lamps, set up to achieve uniform illumination as closely as possible. A preprocessing protocol was established to reduce the noise in captured snapshots. Both data acquisition and preprocessing protocols proved quite important for obtaining high discrimination rates.

## Data acquisition

The application is concerned with variations of facial expression when the face plane is fixed and parallel to the camera. Furthermore, a special target was used to center the images in the datasets right from acquisition stage and facilitate separation of the actual region of interest (i.e. the face of the subject) from the background. This highly improves the performance of the recognition filters. The set up for data acquisition included 4 light sources with proper screening (i.e. a white paper sheet) coming from opposite directions: two lateral, one above and one bellow the face of the subject. The former light source improved significantly the quality of the acquired databases. For the project, 199 snapshots were captured per subject, and stored in PNG format. For more details see on the data acquisition protocol see the [webpage of the repo](https://diegoherrera262.github.io/Correlation-Techniques-for-Face-Recognition/). A sample demo of the set up is included for illustrating the protocol.

<p align="center">
  <img width="460" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/README/demoInter.png">
</p>

## Preprocessing Protocol

Now that the data acquisition is automated and optimized, one shall continue to attempt to reduce noise and standardize intensity and contrast conditions that remain even after the improvements and recommendations for images collection. The *Image Processing Toolbox* provided by Matlab is convenient for treating this sort of problems.

### Image Preprocessing Toolbox

  * rgb2gray(): <br>
    As is already known, colored images are stored as a **M \times N \times 3** matrix, it is more favorable to build an algorithm in for a two dimensional problem. This function converts and image from RBG to a grayscale by applying a weighted average over all red, green and blue components, reducing the image to a `M x N x 1` matrix. Here below one can find an equivalent representation for rob to grayscale conversion for a single pixel.<br>

``` 
GS = 0.2989 * R + 0.5870 * G + 0.1140 * B;

```

    where `GS` stands for grayscale , `R` for red, `G` for green and `B` for blue values. 

  * imadjust(): <br>
    
  * adapthisteq()
  * im2bw()
  * bwlabel()


### Wiener Filter