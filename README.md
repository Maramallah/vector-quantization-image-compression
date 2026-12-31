# Image Compression with Vector Quantization

A lossy image compressor built from first principles with NumPy. It trains a codebook with the Linde-Buzo-Gray (LBG) algorithm, writes each image to a custom bit-level binary file, and rebuilds the image from that file alone.

**Stack:** Python · NumPy · Pillow · Matplotlib

## Results

At nearly the same compression ratio, vector quantization cuts the reconstruction error to about a third of the uniform quantizer's.

| Method | Setting | Compression ratio | RMSE |
|---|---|---:|---:|
| Uniform quantizer (baseline) | 1 bit per pixel | 8.00 | 34.83 |
| Vector quantization | b = 2, K = 16 | 7.97 | **11.20** |
| Vector quantization | b = 2, K = 256 | 3.91 | 5.26 |
| Vector quantization | b = 4, K = 16 | **30.51** | 16.75 |
| Vector quantization | b = 4, K = 256 | 11.71 | 10.85 |

`b` is the side of each pixel block and `K` is the number of codewords. Larger blocks compress more, and larger codebooks give better quality.

## How it works

```mermaid
flowchart LR
    A[Grayscale image] --> B[Split into b x b blocks]
    B --> C[Train codebook with LBG]
    C --> D[Label each block with its nearest codeword]
    D --> E[(Binary file)]
    E --> F[Decode and rebuild image]
```

### File format

Everything the decoder needs is inside the file. Bits are packed with NumPy only, with no zlib, pickle or `np.save`.

| Part | Size in bits |
|---|---|
| Height | 16 |
| Width | 16 |
| Block side `b` | 4 |
| log2 `K` | 4 |
| Codebook | K x b² x 8 |
| Labels | blocks x log2 K |

### Main functions

| Function | Purpose |
|---|---|
| `encode_image(img, path, (b, K))` | Compress an image and return its size in bits |
| `decode_image(path)` | Rebuild the image from the file only |
| `lbg(vectors, K)` | Train the codebook |
| `nearest(vectors, codebook)` | Vectorised nearest-codeword search |
| `file_breakdown(height, width, (b, K))` | Show how many bits each part of the file uses |

### Evaluation

Ten settings (b = 2 or 4, K = 16 to 256) are tested on four kinds of photos: cats, documents, indoor and outdoor. The notebook covers compression ratio, RMSE, rate-distortion curves, the codebook's share of each file and side-by-side visual comparisons.

## My contribution

This was built as a team project. I built the file format and bit-level I/O (`write_bits`, `read_bits`, `encode_image`, `decode_image`), the compression-ratio calculation, the round-trip tests and the codebook-share analysis.

## Getting started

1. Open `vector_quantization.ipynb` in Google Colab or Jupyter.
2. Provide a `photos.zip` file with one folder per image category, or change the paths in the data section. The photos are not included in this repository.
3. Run the cells in order. Codebook training takes from about 15 seconds to 7 minutes per setting.
