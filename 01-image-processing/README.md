# Image Processing and Analysis System

A practical computer vision project built using Python and OpenCV to explore fundamental image processing techniques and understand how digital images can be analysed and transformed.

## Overview

This project implements a collection of image processing operations in a reusable workflow. It takes an input image and applies different transformations and analysis techniques to demonstrate how computer vision systems process visual information.

The project also includes a reusable function, `process_image(image_path)`, that allows the operations to be applied to different input images.

## Features

### 1. Image Loading and Inspection
- Load images using OpenCV.
- Examine image dimensions and pixel values.
- Understand image channels and BGR representation.

### 2. Colour Space Conversion
- Convert images to Grayscale.
- Convert BGR images to HSV.
- Convert BGR images to LAB.

### 3. Image Filtering
- Gaussian Blur
- Median Blur
- Bilateral Filtering

These filters demonstrate different approaches to image smoothing and noise reduction.

### 4. Edge Detection
- Sobel Edge Detection
- Laplacian Edge Detection
- Canny Edge Detection

### 5. Thresholding
- Apply image thresholding techniques.
- Understand how thresholding separates regions based on pixel intensity.

### 6. Morphological Operations
- Erosion
- Dilation
- Opening
- Closing

### 7. Histogram Analysis
- Analyse image intensity distributions.
- Visualise histograms to understand pixel-value variations.

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Google Colab / Jupyter Notebook

## Project Structure

```text
01-image-processing/
│
├── image_processing.ipynb
└── README.md
```

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required libraries if they are not already available.
3. Upload an image or provide its file path.
4. Run the notebook cells sequentially.
5. Explore the outputs of the different image processing operations.

## Key Learning Outcomes

Through this project, I explored:

- How digital images are represented and stored.
- How colour spaces affect image representation.
- How filtering techniques modify image appearance.
- How edge detection identifies boundaries.
- How thresholding and morphological operations help process image regions.
- How histograms provide information about image intensity distributions.
- How to organise image processing operations into a reusable Python function.

## Limitations

- The project focuses on fundamental image processing techniques rather than trained machine learning or deep learning models.
- The effectiveness of individual operations depends on the input image and selected parameters.
- Different images may require different processing parameters to obtain useful results.

## Future Improvements

- Add interactive parameter adjustment.
- Implement automatic image enhancement.
- Compare the performance of different filtering techniques.
- Extend the system with segmentation and feature extraction methods.
