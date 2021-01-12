# Theory
Convolutional Neural Networks (CNNs) are a class of deep neural networks that have yielded significant breakthroughs for visual imagery tasks. A major strength of CNNs is their ability to learn the filters that extract the significant information, which previously required much human intervention. The design of this networks hidden are generally comprised of activation, convolution, pooling, fully connected, and normalization layers. This project utilized the FCN8 CNN architecture.

# FCN
The Fully Convolutional Networks (FCN) were a major breakthrough for CNN architectures because this approach of networks leverages only locally connected layers, which prevents from having to use densely connected layers at the end of the model, and significantly reducing the number of training parameters and computation time. The network is structured into two parts -- downsampling and upsampling paths. The downsampling path is used to extract the significant information found in an image, while the upsampling layers focus on finding the specific location a highlighted of region of interests exists with respect to the original dimensions of the input. Additionally, this architecture introduced the usage of skip connections between downsampling and upsampling layers where the output dimensions were the same, which greatly improved the image reconstruction process that occurs during upsampling. 

![](http://deeplearning.net/tutorial/_images/fcn.png)

# References
1. https://en.wikipedia.org/wiki/Convolutional_neural_network
2. http://deeplearning.net/tutorial/fcn_2D_segm.html
3. https://people.eecs.berkeley.edu/~jonlong/long_shelhamer_fcn.pdf
