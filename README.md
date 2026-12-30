# Image Compression with Vector Quantization (LBG)

Team project for the Data Compression course (Faculty of Computing and Data Science, Alexandria University), Problem 3: vector quantization of photos.

The notebook compresses grayscale photos with vector quantization and writes each result as a real binary file, then rebuilds the image from that file alone. It compares 10 settings: block side b = 2 or 4, and codebook size K = 16, 32, 64, 128 or 256.

## Pipeline

1. **File format and bit I/O:** a custom bit-level file format (16-bit height, 16-bit width, 4-bit b, 4-bit log2 K, then the codebook at 8 bits per value and one label per block). Bits are packed and unpacked with NumPy only, with no zlib, pickle or np.save. `encode_image` and `decode_image` use only the file.
2. **Data and blocks:** photos converted to 8-bit grayscale, resized so the longest side is at most 512 px, saved as PNG, and cut into non-overlapping b x b blocks with edge padding.
3. **Nearest codeword and baseline:** vectorised nearest-codeword search with squared Euclidean distance, plus a uniform scalar quantizer as the baseline.
4. **LBG:** codebook training with the Linde-Buzo-Gray algorithm for every (b, K) setting.
5. **Evaluation:** compression ratio, RMSE, rate-distortion curves, codebook share of each file, and visual comparison against the uniform quantizer.

## My part

I built Part 1: the file format and bit-level I/O (`write_bits`, `read_bits`, `encode_image`, `decode_image`), the compression-ratio calculation, the tests that round-trip images through the file, and the analysis of how much of each file the codebook takes.

## Tech stack

Python, NumPy, Pillow, Matplotlib, Google Colab.
