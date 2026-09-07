# Real-Time Crack Detection and Measurement on AR Headsets

This project implements on-device crack detection and measurement for AR headsets using a Canny-based edge-detection pipeline with Sobel gradients. Crack dimensions are measured in image space and converted from pixels to engineering units using camera-to-crack distance and headset orientation.

## Processing pipeline

The workflow combines crack detection and crack measurement in a single image-processing pipeline.

### Crack detection

The headset camera acquires an RGB image, which is converted to grayscale and stored in one-dimensional arrays for processing in Unity/C#. All of the following image operations are performed 1D arrays. A median filter is applied for noise reduction while preserving crack edges. The image gradient is then computed in the horizontal and vertical directions using Sobel operators.

The gradient magnitude and direction are passed through the remaining Canny stages: non-maximum suppression, double thresholding, and edge tracking by hysteresis. The resulting crack-edge pixels are then overlaid on the camera view.

![Crack detection pipeline](./media/CD_method.png)

### Crack measurement

The detected crack edges and their gradient directions are used for pixel-level measurement. Crack width is evaluated across image rows, while the gradient directions at the two crack edges are used to estimate the local crack slope and account for inclined cracks.

The headset also provides camera-to-crack distance and camera orientation. These measurements, together with camera calibration parameters and the pixel-level crack dimensions, are used to convert the image-space measurements to engineering units.

![Crack measurement pipeline](./media/CM_method.svg)

## Field evaluation

The AR measurement pipeline was evaluated on four field cracks using caliper measurements as ground truth. The maximum relative error observed in the field tests was 12.05%.

![Field crack measurement results](./media/CM_results.svg)

https://github.com/user-attachments/assets/8511b876-22a0-483c-a78b-c802519c93e8

