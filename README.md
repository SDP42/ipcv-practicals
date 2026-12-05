# IPCV Practicals

Image Processing and Computer Vision (IPCV) lab practicals, written as Jupyter notebooks using Python, OpenCV, NumPy and Matplotlib.

## Experiments

| Notebook | Topic |
| --- | --- |
| [pointprocessing.ipynb](pointprocessing.ipynb) | Point processing: negative, thresholding, log and power-law transforms |
| [averagingfilterpractice.ipynb](averagingfilterpractice.ipynb) | Averaging (mean) filter |
| [averagingmedianfilter.ipynb](averagingmedianfilter.ipynb) | Averaging vs. median filtering for noise removal |
| [highpassfilter.ipynb](highpassfilter.ipynb) | High-pass filtering / sharpening |
| [ideallowpasstypes.ipynb](ideallowpasstypes.ipynb) | Frequency-domain low-pass filters (Ideal, Butterworth, Gaussian) |
| [Experiment_7_Line_Detection.ipynb](Experiment_7_Line_Detection.ipynb) | Experiment 7: line detection in various directions |

### Practice

| Notebook | Topic |
| --- | --- |
| [practice/exp1basics.ipynb](practice/exp1basics.ipynb) | Basics: reading, displaying and converting images |
| [practice/pointprocessing.ipynb](practice/pointprocessing.ipynb) | Point processing |
| [practice/histogram.ipynb](practice/histogram.ipynb) | Histogram and histogram equalization |
| [practice/lowpassfilters.ipynb](practice/lowpassfilters.ipynb) | Low-pass filters |
| [practice/highpassfilter.ipynb](practice/highpassfilter.ipynb) | High-pass filters |

## Setup

```bash
pip install opencv-contrib-python numpy matplotlib jupyter
jupyter notebook
```

The notebooks read the sample images in this repository. If you clone it somewhere else, update the path passed to `cv2.imread(...)` to point to your copy of the image.
