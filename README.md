# Neural Style Transfer
An algorithm that blends the content of one image with the style of another to generate new artistic images, using a pretrained VGG convolutional network.

## What it does
- Extracts content features from a "content" image and style features from a "style" image using a pretrained VGG-19 network
- Defines a content cost function to preserve the structure of the content image
- Defines a style cost function (using Gram matrices) to capture textures/patterns from the style image
- Runs gradient descent on a generated image to minimize a combined content + style cost
- Outputs a new image that merges the content of one photo with the artistic style of another

## Note
Assignment from the [Convolutional Neural Networks](https://www.coursera.org/learn/convolutional-neural-networks) course, part of the Deep Learning Specialization by DeepLearning.AI.
