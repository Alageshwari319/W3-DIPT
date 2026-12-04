# WORKSHOP-3-Canny Edge Detection
## NAME: ALAGESHWARI V
## REG NO: 212224240010

## AIM

To detect the edges in an image using the Canny Edge Detection technique in OpenCV.

## REQUIREMENTS

1.Python

2.OpenCV

3.Matplotlib

4.Jupyter Notebook

5.Input image

## PROCEDURE

Step 1: Import the required libraries.

Step 2: Load the input image using OpenCV.

Step 3: Convert the image into grayscale.

Step 4: Apply Gaussian Blur to remove noise.

Step 5: Perform Canny Edge Detection using threshold values 50 and 150.

Step 6: Store the detected edges in a separate variable.

Step 7: Display the original image and detected edge image.

Step 8: Adjust the threshold values if required.

Step 9: Save the final edge-detected image.

## CODE

```python
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('photo.png',cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150)
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

## OUTPUT:

<img width="917" height="526" alt="image" src="https://github.com/user-attachments/assets/f84e1a47-f335-4a9e-a5ac-dc071b546d64" />


## RESULT
Thus, the edges in the input image were successfully detected using the Canny Edge Detection technique in OpenCV.
