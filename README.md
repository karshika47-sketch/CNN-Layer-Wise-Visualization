# CNN Layer-Wise Visualization

A deep learning notebook built in Google Colab using TensorFlow/Keras to load, preprocess, and visualize how a Convolutional Neural Network (CNN) processes an input image layer by layer.

## Repository Contents
- `cnn_layer_wise.ipynb` — Google Colab notebook containing image upload, grayscale preprocessing, normalization, and layer-wise CNN feature map visualization.

## Tools & Libraries
- **Python 3** (Google Colab)
- **TensorFlow / Keras** — Image loading, preprocessing, and CNN layers
- **Matplotlib** — Displaying input images and layer outputs

## Key Steps Performed
1. **Image Upload & Preprocessing** — Uploaded an input image, converted it to grayscale, resized it to `300 × 300`, and normalized pixel values to `[0, 1]`.
2. **Layer-Wise Processing** — Passed the preprocessed image through CNN layers to inspect intermediate feature maps and transformations.
3. **Visualization** — Plotted the input image and resulting layer outputs using Matplotlib.

## How to Run
1. Click the **Open in Colab** badge at the top of `cnn_layer_wise.ipynb`.
2. Run the cells sequentially (`Runtime → Run all`) and upload any sample image when prompted by the file upload widget.
