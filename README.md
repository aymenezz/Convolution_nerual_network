# What Is a Convolutional Neural Network?

A **Convolutional Neural Network (CNN)** is a specialized type of neural network designed to process data with a grid-like structure. Common examples include:

- **Time-series data:** a 1D grid of samples collected at regular intervals.
- **Images:** a 2D grid of pixels.
- **Volumetric data:** a 3D grid, such as a series of image slices.

## What Does "Convolution" Mean?

Convolution is a specialized linear operation. As Goodfellow, Bengio, and Courville explain in *Deep Learning* (Chapter 9):

> “Convolutional networks are simply neural networks that use convolution in place of general matrix multiplication in at least one of their layers.”

### Intuition

Imagine a 5 × 5 input matrix containing 25 values and a smaller 3 × 3 weight matrix called a **kernel** containing 9 values. Instead of multiplying the entire input at once, as a fully connected (dense) layer does, convolution operates locally:

1. Select a region of the input with the same dimensions as the kernel—in this example, 3 × 3.
2. Multiply each value in the region by the corresponding value in the kernel, then add the products to produce one output value.
3. Move the kernel to the next 3 × 3 region and repeat the process until all regions have been processed. The resulting grid is called a **feature map**.

The spacing between kernel positions is called the **stride**. Convolution may also use **padding** around the input to control the size of the feature map.

For a visual example:

![Convolution example](figure_1.0.webp)



## Pooling 

- A pooling replaces the output of the net at a certain location with summary statistic of the neighborhood (location in the same area).
- Pooling helps to make the representation to become approximately invariant to small translations of the input, it means if we translate the input with small amount of changing,   the values of most of the pooling output do not change.
  It's good if we don't care if some feature is located (the location of the feature) but it present.

### Why Is Pooling Useful?

Pooling makes a representation approximately invariant to small translations of the input. For example, if the input is shifted slightly, most pooling outputs remain unchanged. This is useful when it matters whether a feature is present, but not where the feature appears.
Pooling is not always appropriate when precise spatial information is important, such as in object localization or semantic segmentation. It also reduces the spatial resolution of the representation, so the trade-off should be considered for the task at hand.



## Why is pooling an "infinitely strong prior" assumption?
- If cat's ear is at the top_left of the patch => output 1
- If cat's ear is at the top-right of the patch => output is 1
Pooling throws away the exact coordinates, the network literally can not tell the difference between those two positions, because there is no switch, no weight and no amount of training data that can make a max-pool layer care about a 1-pixel shift inside its window.
## What does "statistical efficiency" mean?!
> Means, how many examples do you need to learn well?!
- Without pooling: the network has to see a cat's ear at position (0,0) then another example at (0,1) then (1,0) and learn from scratch that they are the same thing, that waste a lot of training data.
- With pooling: you already forced the rule "small shifts don't matter" 150, it gets accurate with far fewer examples.
>  It's good if this classification task because we don't care about the location.
But in predicting the exact location (x, y) pixel of the cat's eye, pooling destroys the exact location we need, so net gets stuck and underfits

## Research References

The following papers provide theoretical and practical context for pooling strategies in convolutional and vision models:

- Y.-L. Boureau, J. Ponce, and Y. LeCun, "A Theoretical Analysis of Feature Pooling in Visual Recognition," *Proceedings of the 27th International Conference on Machine Learning (ICML)*, 2010. [ICML paper](https://icml.cc/Conferences/2010/papers/638.pdf)
- Y.-L. Boureau, N. Le Roux, F. Bach, J. Ponce, and Y. LeCun, "Ask the Locals: Multi-way Local Pooling for Image Recognition," *Proceedings of the 2011 IEEE International Conference on Computer Vision (ICCV)*, 2011. [HAL repository](https://inria.hal.science/hal-00646816)
- Y. Jia, C. Huang, and T. Darrell, "Beyond Spatial Pyramids: Receptive Field Learning for Pooled Image Features," *Proceedings of the 2012 IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, 2012. [IEEE paper](https://doi.org/10.1109/CVPR.2012.6248076)
