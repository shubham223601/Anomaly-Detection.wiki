Referenced from http://arxiv.org/abs/1802.09088

consist of two Deep Networks, refinement and the discriminator



1. Refinement stage, reconstructs the input X, by generating x' and tries to fool D, so that Discrimator is not able to distingish between the actual and reconstucted image. Refinement Network is trained using encode-decoder network on samples from target class so as to map any given input to taget class. This network will efficiently reconstruct the samples which shares similar concept same as trained taget class and for the outliers the reconstruction would be poor <br /><br />

2. During Training Discrimator has the actual image available, so this network learns to differentiate between the actual and reconstructed image. Discrimator consist of sequence of convolutional layers, that are trained to distinguish the outliers. <br /><br />

During testing discriminator network identifies the outliers and role of refinement network is to support discriminator in distinguishing by adequately reconstructing the positive samples and distorting the negative samples<br /><br />

Difference between Gan and this implementation :<br /><br />

Key idea of GAN is to generate the samples that follows the same distribution as the original data by adversial learning of generator and discriminator. Here G learns to map any random vector from latent space following distribution z to a sample that follows real data distribution and D tries to discriminate between the actual and fake data<br /><br />

where as in the proposed solution Refinement network generate samples with probability distribution, where in the sample noise is added from normal distribution. The loss function which is minimized in this case is the combined loss of refinement and discriminator network plus the loss of refinement network so as to produce images as close to original samples.<br /><br />