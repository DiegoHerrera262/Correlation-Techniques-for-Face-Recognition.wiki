For the project, 4 datasets corresponding to different subjects were acquired using conventional webcams with a resolution of 1280x720, and an interface was developed to ease snapshot alignment. Additionally, illumination conditions were controlled by the use of common lamps, set up to achieve uniform illumination as closely as possible. A preprocessing protocol was established to reduce the noise in captured snapshots. Both data acquisition and preprocessing protocols proved quite important for obtaining high discrimination rates.

## Data acquisition

The application is concerned with variations of facial expression when the face plane is fixed and parallel to the camera. Furthermore, a special target was used to center the images in the datasets right from acquisition stage. This highly improves the performance of the recognition filters. The set up for data acquisition included 4 light sources with proper screening (i.e. a white paper sheet) coming from opposite directions, two lateral, one above and one bellow the face of the subject. This last light source improved significantly the quality of the acquired databases. For the project, 199 snapshots were captured per subject, and stored in PNG format.

Once the illumination setup is achieved, the next step consists in take snapshots of the subject with a good format (PNG format is used in order to avoid several information losses) and store them in a suitable database. For this purpose, it is necessary to establish a stable connection to a built-in webcam or, if not possible, to a external one like those included in smartphones, through  apps like **EpocCam** or **DroidCam**, and to set up a proper resolution (in this case, for internal consistency, a 1280x720 resolution is recommended).

The snapshots are taken through a program which displays a preview image of the webcam on which a rectangle, with suitable previously fixed parameters, and a target within it, is placed. A demo of this preview is shown below.

<p align="center">
  <img width="460" height="300" src="https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/README/demoInter.png">
</p>

The target is included for positioning reasons. The data adquisition protocol demands to center properly the images by locating the nose on the center of the target. Also, to esure that the eyebrows and upper part of the chin are located at the upper limits of the box. Additionally, to locate the lateral borders of the face in the corresponding sides of the box. Then, through some arguments and user commands, the program takes care of taking the sanpshots and save them into a properly designated database. It must be highlighted that the users should vary their gestures in the snapshots in order to ensure a diverse and more complete database.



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