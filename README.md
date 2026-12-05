# IPCV Practicals

Image Processing and Computer Vision (IPCV) lab practicals, written as Jupyter notebooks using Python, OpenCV, NumPy and Matplotlib.

## Final practicals — [`IPCV_Practicals_Final/`](IPCV_Practicals_Final)

| Exp | Notebook |
| --- | --- |
| 1 | [Basics](IPCV_Practicals_Final/Exp_01_Basics.ipynb) |
| 2 | [Point Processing](IPCV_Practicals_Final/Exp_02_Point_Processing.ipynb) |
| 3 | [Low Pass Filters](IPCV_Practicals_Final/Exp_03_Low_Pass_Filters.ipynb) |
| 4 | [High Pass Filters](IPCV_Practicals_Final/Exp_04_High_Pass_Filters.ipynb) |
| 5 | [Histogram](IPCV_Practicals_Final/Exp_05_Histogram.ipynb) |
| 6 | [Ideal Filter Types](IPCV_Practicals_Final/Exp_06_Ideal_Filter_Types.ipynb) |
| 7 | [Line Detection](IPCV_Practicals_Final/Exp_07_Line_Detection.ipynb) |
| 8 | [Prewitt and Sobel Filtering](IPCV_Practicals_Final/Exp_08_Prewitt_and_Sobel_Filtering.ipynb) |
| 10 | [Dilation and Erosion](IPCV_Practicals_Final/Exp_10_Dilation_and_Erosion.ipynb) |

## Extra practice — [`Extra_Practice/`](Extra_Practice)

Additional practice notebooks (averaging, median, high-pass and point-processing filters).

## Setup

```bash
pip install opencv-contrib-python numpy matplotlib pandas jupyter
jupyter notebook
```

The notebooks read `sample_image.jpeg` (and `IMG_2191.JPG`) from the `IPCV_Practicals_Final` folder using relative paths, so run them from inside their own folder.
