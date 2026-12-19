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

A pooling operation replaces the output at a location with a summary statistic computed over a nearby region.

### Why Is Pooling Useful?

Pooling makes a representation approximately invariant to small translations of the input. For example, if the input is shifted slightly, most pooling outputs remain unchanged. This is useful when it matters whether a feature is present, but not where the feature appears.

Pooling is not always appropriate when precise spatial information is important, such as in object localization or semantic segmentation. It also reduces the spatial resolution of the representation, so the trade-off should be considered for the task at hand.
