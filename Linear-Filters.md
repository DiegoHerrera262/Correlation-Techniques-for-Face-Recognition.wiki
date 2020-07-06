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

As can be seen in the figure above, the MACE filter produces very sharp peaks for images in the true class, and a quite noisy correlation plane for impostor or false images. In principle, this is due to the *whitening* of the image spectra. However, even though some finer details can be introduced to the filter, the high-frequency noise present in the raw images can have a profound influence in the correlation output. Hence, the MACE filter tends to be **quite sensitive to noise in the image**. This problem can be largely overcome by the application of a Wiener filter in the preprocessing stage.