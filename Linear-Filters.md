## MACE Filters

Linear filters are computed by forming linear combinations of training images in frequency space. Although this sounds simple, the characteristics of the correlation output can be controlled by choosing the superposition coefficients so that a particular property is optimized. That is the particular case of linear filters like the MACE. The MACE Filter **minimizes the Average Correlation Energy** of the correlation output (hence the name). But also, this particular filter is designed so that the correlation output has a fixed peak size for the training images used. So, the MACE filter is a *constrained linear filter*.

### Mathematical definition

When training images are viewed as column vectors **x<sub>i</sub>**, and the MACE correlation filter, as a column vector **h**, the correlation output of the ith training image is simply **g<sub>i</sub>** = **X<sub>i</sub>** · **h**. Where the dot product is defined in a complex space, and **X<sub>i</sub>** is a diagonal matrix with **x<sub>i</sub>** along its diagonal. The Average Correlation Energy is simply

<p align="center">
N E<sub>ave</sub> = &Sigma;<sub>i</sub> E<sub>i</sub> = &Sigma;<sub>i</sub> <b>g<sub>i</sub></b> · <b>g<sub>i</sub></b> = &Sigma;<sub>i</sub> <b>h</b> · <b>D<sub>i</sub></b> · <b>h</b>
</p>

Where **D<sub>i</sub>** is a diagonal matrix that contains the *power spectrum of the ith image*. If the matrix **D<sub>ave</sub>** is defined as one that contains the *average power spectrum of the training set*, then:

<p align="center">
E<sub>ave</sub> = &Sigma;<sub>i</sub> <b>h</b> · <b>D<sub>ave</sub></b> · <b>h</b>
</p>

The MACE filter is chosen to minimize this quantity constrained by the requirement that the peak intensities for the training set, <b>X</b> · <b>h</b> = **u**. Where <b>X</b> is a matrix whose columns are the images inside the training set, and **u** is a predefined vector, usually with all components equal to one. By means of the Lagrange multipliers method it can be shown that the optimization process leads to:

<p align="center">
<b>h</b> = <b>D<sup>-1</sup><\b> · <b>X<\b> (<b>X<\b> · <b>D<sup>-1</sup><\b> · <b>X<\b>)<sup>-1</sup> <b>u<\b>
</p>

