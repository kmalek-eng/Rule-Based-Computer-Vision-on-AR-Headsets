# Automatic ROI Localization for Crack Measurement

This project implements an automatic ROI selection method for crack measurement on AR headsets. The goal is to reduce on-device image-processing time while maintaining measurement accuracy.

## Methodology

The AR-ROI algorithm integrates automatic region-of-interest selection with the crack-measurement pipeline, which uses Canny edge detection and horizontal pixel analysis to detect crack edges and estimate crack dimensions.

The image is divided into rectangular segments and scanned until the fraction of detected edge pixels exceeds a user-defined threshold. Once a candidate segment is found, crack measurement is applied to that segment and its two neighbors. The segment with the highest edge-pixel count defines the search region in the next row.

The process continues row by row, with a limited look-ahead to handle discontinuous cracks, until the crack ends or no qualifying segment is found.

![AR-ROI method](../ROI_method.png)

## Runtime analysis

For an $n \times m$ image region, the original crack-measurement algorithm has asymptotic runtime

$$
O(nmp^2)
$$

where $p$ is the size of the largest image-processing kernel.

For AR-ROI,

$$
O\left(n\frac{m}{m'}p^2\right)=O(np'p^2)
$$

where $m'$ is the number of horizontal segments and

$$
p'=\frac{m}{m'}
$$

is the segment width in pixels. Thus, increasing the number of horizontal segments reduces the asymptotic runtime, while the number of vertical segments $n'$ does not affect its asymptotic order. Since $p' \ge p$, the minimum asymptotic runtime is bounded by

$$
\Omega(np^3)
$$

The experiments show the same trend for 876×1560, 876×780, and 576×680 images: processing time decreases as the number of horizontal segments increases.

![Runtime vs. number of horizontal segments](../ROI_time.png)


https://github.com/user-attachments/assets/29938df0-a6ef-4b60-9cbd-13346c809c21
