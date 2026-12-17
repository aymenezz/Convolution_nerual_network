## What Is a Convolutional Neural Network?

A **Convolutional Neural Network (CNN)** is a specialized type of neural network designed for processing data with a grid-like topology. Common examples include:

* **Time-series data:** a 1-D grid of samples taken at regular time intervals.
* **Images:** a 2-D grid of pixels.

But what does **"convolution"** actually mean here?

Convolution is a specialized kind of linear operation. As Goodfellow, Bengio, and Courville define it in *Deep Learning* (Chapter 9):

> "Convolutional networks are simply neural networks that use convolution in place of general matrix multiplication in at least one of their layers."

### Breaking Down the Intuition

That definition can feel abstract at first, so let's visualize it as grids.

Imagine you have a (5x5) input matrix (a grid of 25 numbers) and a smaller (3x3) weight grid called a **kernel** (9 numbers). Instead of multiplying the entire input at once like a standard dense layer, convolution works locally:
so, let's see this step by ste :
1. select a local patch : it is  a region has the same shape as kernel in this example is (3x3) so this region is (3x3)
the kernel oprate over this region of the input 
2. each Element in the region multply by the corrspond elment in the kernel then sum them to produce the output 
3. shifte the slid to the next (3x3) region and repead the same processing till cover the entire input  and the output often called **featur map**

for more intuition:
![figure_1.0](https://github.com/aymenezz/Convolution_nerual_network/blob/main/figure_1.0.webp)


## Pooling 
A pooling replace the otuput of the net at a certain loction with summary statistic in the nighborgood (the location in the same local location)

### why do we need pooling function?
pooling helps us to make the represention become approximatly invariant to small translations of the input , it means if we translate the input with small amount of the changing , 

the values of the most of the pooling output do not change 
and it is useful if we don not care about the location or where the feature is  but we care about if the featuer is present or not but sometimes we need to know the location of the featuer ((x,y) pixel) so if we apply the pooling destorys the exact location we need , and this incur underfits problem 















