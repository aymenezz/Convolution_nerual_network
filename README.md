# What Is a Convolutional Neural Network?

A **Convolutional Neural Network (CNN)** is a specialized type of neural network designed for processing data with a grid-like topology. Common examples include:

- **Time-series data:** a 1-D grid of samples taken at regular time intervals.
- **Images:** a 2-D grid of pixels.
- **Volumetric data:** a 3-D grid, such as a stack of image slices.

## What Does "Convolution" Mean?

Convolution is a specialized kind of linear operation. As Goodfellow, Bengio, and Courville define it in *Deep Learning* (Chapter 9):

> “Convolutional networks are simply neural networks that use convolution in place of general matrix multiplication in at least one of their layers.”

### Intuition

Imagine a 5 × 5 input matrix (a grid of 25 numbers) and a smaller 3 × 3 weight grid called a **kernel** (9 numbers). Instead of multiplying the entire input at once, as a standard dense layer does, convolution operates locally:

1. Select a local patch of the input with the same dimensions as the kernel—in this example, 3 × 3.
2. Multiply each element in the patch by the corresponding element in the kernel, then sum the products to produce one output value.
3. Move the kernel to the next 3 × 3 region and repeat the process until the input has been covered. The resulting grid is called a **feature map**.

The spacing between kernel positions is called the **stride**. A convolution may also use **padding** around the input to control the size of the feature map.

For more intuition:

![Convolution example](figure_1.0.webp)

## Pooling

A pooling operation replaces the output at a certain location with a summary statistic computed over the neighboring region.

### Why Do We Need Pooling?

Pooling makes a representation approximately invariant to small translations of the input. For example, if the input is shifted slightly, most pooling outputs remain unchanged. This is useful when we care more about whether a feature is present than about its exact location.

Pooling is not always appropriate when precise spatial information is important, as in object localization or semantic segmentation. It also may reduce the spatial resolution of the representation, so the trade-off must be considered for the task at hand.
