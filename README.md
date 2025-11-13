## WORKSHOP-3-Canny-Edge-Detection


### Name : THAANESH V
### Reg No : 212223230028

## PROGRAM:
```
import cv2
import matplotlib.pyplot as plt
# Read the image
img = cv2.imread('ilaya.jpg',cv2.IMREAD_GRAYSCALE)
# Apply Gaussian blur to reduce noise
blurred =cv2.GaussianBlur(img, (5,5),0)
# Detect edges using Canny
edges = cv2.Canny(blurred, 50, 150) #Adjust threshold values as needed
# Plot the original image and the detected edges
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()

```
## OUTPUT:
<img width="1277" height="576" alt="image" src="https://github.com/user-attachments/assets/6c874f5e-f94f-4baf-a6e4-34ec11246ec2" />
