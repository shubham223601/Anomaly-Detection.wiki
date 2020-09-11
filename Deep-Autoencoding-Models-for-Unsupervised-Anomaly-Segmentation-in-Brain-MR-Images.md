Referenced from http://arxiv.org/abs/1804.04488

Approach utilizes spatial auto encoding model instead of a patch based model to capture the variability of MRI image.<br /><br />

Main difference between traditional Auto encoders and AnoVAEGAN is AE are able to create high resolution images but they create blurry images because of memorization problems where as AnoVAEGAN builds model in form of spatial variational autoencoders to build a model that captures global appearence instead of local patches.<br />

input is trained with the help of encode and decoder network capturing the spatial information, where decoder is used to reconstruct the image and the discriminator is used to discriminate between reconstructed and the original image. At encoder side mapping from input image to a lower dimensional representation z takes place and back to high quality image using decoder. Z Space is constrained to follow Multivariate normal distribution<br /><br />

Here Loss function comprises of there terms : <br />

* Reconstruction loss - pixel wise l1 distance between orginal and reconstructed image<br />
* Prior loss - KL Divergence between MVN distribuion and the distribution of z<br />
* Adversial loss - which forces decoder to generate the image which is likely to fool discriminator in task of differentiating between actual and reconstructed image<br />







