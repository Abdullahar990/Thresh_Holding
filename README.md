# Adaptive thresholding

Turns a grayscale image into black and white with an adaptive Gaussian threshold.

**More:** https://m-abdullah-ab.vercel.app/notebooks

![Saved output of the notebook](output.png)

## Run it

```sh
pip install -r requirements.txt jupyter
jupyter notebook Thresholding.ipynb
```

Tests: `pip install pytest ipykernel nbclient`, then `pytest`. They run the notebook's code cells and check the results.

## Input image

`cat.jpeg` is `skimage.data.chelsea()` from [scikit-image](https://scikit-image.org/), a photo of a cat by Stefan van der Walt, released as CC0. It replaces the original input, which was not in the repo.

## Limits

- The block size (11) and constant (2) are fixed.
- Tried on this one image only.
