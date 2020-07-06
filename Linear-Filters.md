## MACE Filters

Linear filters are computed by forming linear combinations of training images in frequency space. Although this sounds simple, the characteristics of the correlation output can be controlled by choosing the superposition coefficients so that a particular property is optimized. That is the particular case of linear filters like the MACE. The MACE Filter **minimizes the Average Correlation Energy** of the correlation output (hence the name). But also, this particular filter is designed so that the correlation output has a fixed peak size for the training images used. So, the MACE filter is a *constrained linear filter*.

### Mathematical definition

When training images are viewed as column vectors **x<sub>i</sub>**, and the MACE correlation filter, as a column vector **h**, the correlation output of the ith training image is simply **g<sub>i</sub>** = **X<sub>i</sub>** · **h**. Where the dot product is defined in a complex space, and **X<sub>i</sub>** is a diagonal matrix with **x<sub>i</sub>** along its diagonal. The Average Correlation Energy is simply

<p align="center">
N E<sub>ave</sub> = &Sigma;<sub>i</sub> E<sub>i</sub> = &Sigma;<sub>i</sub> <b>g<sub>i</sub></b> · <b>g<sub>i</sub></b> = &Sigma;<sub>i</sub> <b>h</b> · <b>D<sub>i</sub></b> · <b>h</b>
</p>

Where **D<sub>i</sub>** is a diagonal matrix that contains the *power spectrum of the ith image*. If the matrix **D** is defined as one that contains the *average power spectrum of the training set*, then:

<p align="center">
E<sub>ave</sub> = &Sigma;<sub>i</sub> <b>h</b> · <b>D</b> · <b>h</b>
</p>

The MACE filter is chosen to minimize this quantity constrained by the requirement that the peak intensities for the training set, <b>X</b> · <b>h</b> = **u**. Where <b>X</b> is a matrix whose columns are the images inside the training set, and **u** is a predefined vector, usually with all components equal to one. By means of the Lagrange multipliers method it can be shown that the optimization process leads to:

<p align="center">
<b>h</b> = <b>D<sup>-1</sup><\b> · <b>X<\b> · (<b>X<\b> · <b>D<sup>-1</sup><\b> · <b>X<\b>)<sup>-1</sup> <b>u<\b>
</p>

### Computation algorithm

The algorithm for the computation of a MACE filter without registration is very straightforward:

1. Compute the *Average Density Spectrum* and the **X** matrix: This step can be implemented thusly in MATLAB.

```Matlab
%% Generating matrixes for filter computation
for i = 3:numel(images)
    % Read image from directory
    filename = [basedir '/' dirname '/' images(i).name];
    im = fftshift(fft2(rgb2gray(imread(filename)),m,n));
    % Update matrix of images
    X(:,i-2) = im(:);
    % Update Power Spectra Matrix
    P = P + im(:) .* conj(im(:)) * 1.0/(numel(images)-2);
end
```
 
2. Compute the product **D<sup>-1</sup>** · **X**: Since images have resolutions of 1280x720, the average power spectrum matrix is of large size, and can easily cause overflow errors. Hence, in MATLAB, the product can be computed as follows:

```Matlab
%% Computation of filter
dims = size(X);
iP = 1 ./ P;
% Compute DX & iDX matrix
for i = 1:dims(2)
    iDX(:,i) = iP .* X(:,i);
end
```

3. Perform the matrix product computation for the filter: This corresponds to computing the triple matrix product in the mathematical definition of the MACE filter. In MATLAB:

```Matlab
XDX = (conj(X') * iDX);
filter = (iDX / XDX) * u;
filter = reshape(filter,orsize(1),orsize(2));
```

For a more refined construction of the filter some sort of **registration** of the training images is necessary. This is an iterative process in which the images that enter in the filter are chosen with the criteria that a normalization metric of the correlation output, when applied to a candidate training image should be the worst over the training set. In other words, the filter is updated to contain the worst performing image in the training set. Usually, some sort of **alignment** of the output peaks is necessary. The registration process is somewhat lengthy and the reader is referred to the function [MACE_Filter.m](https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/Routines/FilterSynth/MACE_Filter.m) for more details.

### Expected Performance

![](https://github.com/DiegoHerrera262/Correlation-Techniques-for-Face-Recognition/blob/master/ProjLog/Results/README/DemoMACE.png)




## HCOM Filters
The composite filter, represented by H<sub>COM</sub> is also based on a linear combination involving a subset of the reference set of images (known as the *Training set*) since it allows to merge several versions of those type of images and it also can be useful to solve sensitivity issues thanks to rotations or scaling operations [1].
### Mathematical definition
The way this filter can be constructed is by a simple standard linear combination:
<p align="center">
H<sub>COM</sub>= &Sigma;<sub>i</sub> a<sub>i</sub> R<sub>i</sub> 
</p>
Where the weights a<sub>i</sub> are specifically chosen to optimize some cost function which depends on the desire application, whereas the term R<sub>i</sub> represents the Fourier spectrum of the ith training image used to construct the filter [1].

As was mentioned before, the propper election of the linear combination coefficients is a crucial step to enhance the filter behaviour, ensuring its correct performance. Thus, one of these selection criteria is based on the Peak-to-Correlation Energy value or PCE, which is defined as the energy of the peak on the plane, normalized to the total energy on the plane.

Based on the study done by de la Tocnaye, Quémener and Pétillot [2], the process to select the constants is done as follows:
1. Compute all the Fourier transforms of the training set images, that is, calculate  R<sub>i</sub for all values of i and also calculate the spectrum  T for a chosen test image. 
2. Perform the product T*R<sub>i</sub for all values of i and calculate its inverse Fourier transform. This would be defined as a *Partial correlation* or PC, since it represents the correlation between the  tartget and a single reference with  the absence of a filter. Therefore, if there are N samples on the training set, one gets virtually N different *Partial Correlation Planes*.
3. Now, define a total correlation plane as :    
<p align="center">
C= FT<sup>-1</sup>{T*&Sigma;<sub>i</sub> R<sub>i</sub>} 
</p>
4. Now, since each partial correlation gives a different peak, a PCE value for each of them can be defined as:
 
PCE<sub>i</sub>=E<sub>i</sub>/E<sub>C</sub>

Where E<sub>i</sub> represents the energy of the peak on the ith partial correlation and E<sub>C</sub> is the energy of the total correlation plane defined above.

5. Finally the weights are found as a<sub>i</sub>=[PCE<sub>i</sub>]<sup>-\b</sup> . where b is is a constant value between 0.5 and 1.5

## HBCOM filters
A binarized composite filter can also be design and is defined as follows:

H<sub>BCOM</sub>= sgn[Re{&Sigma;<sub>i</sub> a<sub>i</sub> R<sub>i</sub>}]
Where Re{x} represents the real part of x and sgn is the sign function which is defined as 
sgn(x)= 1 if x>0; 0 if x=0; -1 if x<0.

The method used to calculate the weights remains the same and the process to design it by computational methods is described in the next section  


### Computation algorithm



### Expected Performance




- [1] A. Alfalou and C. Brosseau, Understanding Correlation Techniques for Face Recognition: From Basics to Applications, Face Recognition, 10.5772/8935, 2010, pp. 353-380.
- [2] J.L. de Bougrenet de la Tocnaye, E. Quémener and Y. Pétillot, Composite versus multichanel binary phase-only filtering, Applied Optics, Vol. 36, No. 26, 10th of September 1997,pp. 6646-6653.

