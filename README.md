# IMPLEMENTATION-OF-OPENING-AND-CLOSING
# NAME : UDHAYA S
# REG NO : 212225230287
# Implementation of Morphological Opening and Closing Using OpenCV

## Aim

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

## Software Required

1. Anaconda – Python 3.7
2. Jupyter Notebook / VS Code
3. OpenCV (`cv2`)
4. NumPy
5. Matplotlib

## Algorithm

**Step 1:** Import the required libraries: OpenCV, NumPy, and Matplotlib.

**Step 2:** Create or load an input image containing foreground objects.

**Step 3:** Display the original input image.

**Step 4:** Create a structuring element (kernel) of suitable size.

**Step 5: Morphological Opening**
- Apply the Opening operation using `cv2.morphologyEx()`.
- Opening consists of Erosion followed by Dilation.
- Remove small foreground noises while preserving larger objects.
- Display the opened image.

**Step 6: Morphological Closing**
- Apply the Closing operation using `cv2.morphologyEx()`.
- Closing consists of Dilation followed by Erosion.
- Fill small holes and gaps within foreground objects.
- Display the closed image.


## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'UDHAYA S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('oN')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('oN')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("closed Operation")
plt.axis('oN')


```
## Output

### 1. Original Image
<img width="478" height="488" alt="image" src="https://github.com/user-attachments/assets/3f748f41-d4dd-4bb5-949a-89d55a3e5e31" />


### 2. Opening Operation
<img width="475" height="482" alt="image" src="https://github.com/user-attachments/assets/206033bc-70d4-435b-aac9-a83b516d3336" />



### 3. Closing Operation
<img width="478" height="492" alt="image" src="https://github.com/user-attachments/assets/9750a329-c2ab-42aa-8422-cc47543830d1" />



## Result

Thus, the morphological operations **Opening and Closing** are successfully implemented using Python and OpenCV.
