
# WORKSHOP 4 – Coin Detection Using OpenCV in Python

## Name
MUTHUAKASH M

## Register Number
212225230194

## Aim

To detect and count the number of coins in an image using OpenCV and Python by applying grayscale conversion, Gaussian blur, Canny edge detection, contour detection, and minimum enclosing circles.

## Software Required

- Python
- Jupyter Notebook
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## Input Image Required

- `coin.jpg`

Place the input image in the same folder as the Jupyter Notebook or Python program.

## Algorithm

1. Import the required libraries: OpenCV, NumPy, Matplotlib, and OS.
2. Specify the input image path as `coin.jpg`.
3. Load the image using `cv2.imread()`.
4. Check whether the image is loaded successfully. If not, display a file-not-found error.
5. Convert the original image into grayscale using `cv2.cvtColor()`.
6. Apply Gaussian blur using `cv2.GaussianBlur()` with an 11 × 11 kernel to reduce noise.
7. Apply Canny edge detection using threshold values 30 and 150.
8. Find external contours using `cv2.findContours()`.
9. Create a copy of the original image to draw the detected coins.
10. Initialize the coin counter to zero.
11. Calculate the area of each contour using `cv2.contourArea()`.
12. Ignore contours with an area smaller than 300 to remove noise.
13. Find the minimum enclosing circle for each remaining contour.
14. If the radius is greater than 15, count it as a coin.
15. Draw a green circle around each detected coin.
16. Display the coin number using `cv2.putText()`.
17. Print the total number of detected coins.
18. Display the original image and detected coin image.
19. Display the intermediate processing stages: grayscale, blurred, Canny edges, and detected coins.

## Python Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

# Input image path
image_path = "coin.jpg"

# Load image
image = cv2.imread(image_path)

if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

# Convert image to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur
blurred = cv2.GaussianBlur(gray, (11, 11), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blurred, 30, 150)

# Find contours
contours, _ = cv2.findContours(
    edges.copy(),
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

# Copy original image
output = image.copy()

coin_count = 0

for contour in contours:

    # Filter out small contours
    area = cv2.contourArea(contour)

    if area < 300:
        continue

    # Find minimum enclosing circle
    ((x, y), radius) = cv2.minEnclosingCircle(contour)

    if radius > 15:
        coin_count += 1

        # Draw circle around coin
        cv2.circle(
            output,
            (int(x), int(y)),
            int(radius),
            (0, 255, 0),
            2
        )

        # Display coin number
        cv2.putText(
            output,
            f"{coin_count}",
            (int(x - 10), int(y + 10)),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.6,
            (0, 0, 255),
            2
        )

# Print total coin count
print(f"Total coins detected: {coin_count}")

# Display original and detected coin images
plt.figure(figsize=(12, 6))

plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()

# Display all processing stages
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap="gray")
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap="gray")
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap="gray")
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

## Output

The program displays the original image and the detected coin image with green circles around the coins. Each detected coin is marked with a number, and the total number of detected coins is printed.

### Original Image and Detected Coins

![alt text](image-2.png)

### Image Processing Stages

The following stages are displayed:

1. Original Image
2. Grayscale Image
3. Blurred Image
4. Canny Edge Detection
5. Detected Coins

![alt text](image-1.png)

## Result

Thus, coin detection and counting were performed using OpenCV and Python. The image was converted into grayscale, blurred to reduce noise, and processed using Canny edge detection and contour detection. The detected coins were marked with green circles and numbered, and the total number of coins was displayed.

## Files to Upload

- `coin.jpg` – input coin image
- `coin_detection_output.png` – screenshot of original image and detected coins
- `coin_detection_stages.png` – screenshot showing all five image processing stages

Save the output screenshots using the exact filenames above so that they appear correctly in this README on GitHub.
