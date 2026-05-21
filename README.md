# Geometric Transformations Using OpenCV
## Developed By : DINESH R
## Register No  : 212224240037

## Aim

To write a Python program using OpenCV to perform various geometric transformations on an image.

The program performs the following operations:

- Image Translation  
- Image Scaling (Resizing)  
- Image Shearing  
- Image Reflection (Flipping)  
- Image Rotation  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image in color mode.

### Step 3: Image Translation
- Create a translation matrix to shift the image  
- Move the image 50 pixels to the right and 80 pixels down  
- Apply transformation using `cv2.warpAffine()`  
- Display original and translated images  

### Step 4: Image Scaling
- Resize the image to 0.5× (downscale)  
- Resize the image to 2× (upscale)  
- Use `cv2.resize()`  
- Display original, downscaled, and upscaled images  

### Step 5: Image Shearing
- Create transformation matrices for:
  - Horizontal shearing  
  - Vertical shearing  
- Apply transformations using `cv2.warpAffine()`  
- Display original and sheared images  

### Step 6: Image Reflection
- Perform flipping using `cv2.flip()`:
  - Horizontal reflection  
  - Vertical reflection  
  - Both axes  
- Display all reflected images  

### Step 7: Image Rotation
- Create rotation matrices for:
  - 45° rotation  
  - 90° rotation  
- Use `cv2.getRotationMatrix2D()` and `cv2.warpAffine()`  
- Display original and rotated images  

---

##  Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
```
image = cv2.imread("C:\\Users\\admin\\Downloads\\baseball.jpg") file
```
```
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  display
plt.title("Original Image")  
plt.axis('off')
print("Name :DINESH R")
print("REG NO: 212224240037")
```

```
tx, ty = 100, 50  
M_translation = np.float32([[1, 0, tx], [0, 1, ty]])  
translated_image = cv2.warpAffine(image, M_translation, (image.shape[1], image.shape[0]))
```
``` 
plt.imshow(cv2.cvtColor(translated_image, cv2.COLOR_BGR2RGB))  
plt.title("Translated Image")  
plt.axis('off')
print("Name : DINESH R")
print("REG NO: 212224240037")
```
```

fx, fy = 5.0, 2.0  
scaled_image = cv2.resize(image, None, fx=fx, fy=fy, interpolation=cv2.INTER_LINEAR)
```
```
plt.imshow(cv2.cvtColor(scaled_image, cv2.COLOR_BGR2RGB))  
plt.title("Scaled Image")  
plt.axis('off')
print("Name :  DINESH R")
print("REG NO: 212224240037")
```
```
shear_matrix = np.float32([[1, 0.5, 0], [0.5, 1, 0]])  
sheared_image = cv2.warpAffine(image, shear_matrix, (image.shape[1], image.shape[0]))
```
```
plt.imshow(cv2.cvtColor(sheared_image, cv2.COLOR_BGR2RGB)) 
plt.title("Sheared Image") 
plt.axis('off')
print("Name :  DINESH R")
print("REG NO: 212224240037")
```
```
reflected_image = cv2.flip(image, 2)  
```
```
plt.imshow(cv2.cvtColor(reflected_image, cv2.COLOR_BGR2RGB))  image
plt.title("Reflected Image")
plt.axis('off')
print("Name :  DINESH R")
print("REG NO: 212224240037")
```
```
(height, width) = image.shape[:2]  
angle = 45  
center = (width // 2, height // 2)  
M_rotation = cv2.getRotationMatrix2D(center, angle, 1)  
)
rotated_image = cv2.warpAffine(image, M_rotation, (width, height)) 
```
```
plt.imshow(cv2.cvtColor(rotated_image, cv2.COLOR_BGR2RGB))  
plt.title("Rotated Image")  
plt.axis('off')
print("Name :  DINESH R")
print("REG NO: 212224240037")
```
```
x, y, w, h = 100, 100, 200, 150 
cropped_image = image[y:y+h, x:x+w]
```
```
plt.imshow(cv2.cvtColor(cropped_image, cv2.COLOR_BGR2RGB))  
plt.title("Cropped Image")  
plt.axis('off')
print("Name : DINESH R")
print("REG NO: 212224240037")
```
##  Output
### Original Image 
<img width="620" height="413" alt="image" src="https://github.com/user-attachments/assets/2d41e272-f937-45b5-9e3d-a3977185cea8" />

### Image Translation

<img width="628" height="417" alt="image" src="https://github.com/user-attachments/assets/3bc50269-3898-44c5-bf9f-dfb265e2d7ef" />

### Image Scaling

<img width="601" height="215" alt="image" src="https://github.com/user-attachments/assets/58efcdf8-4cbf-4f43-b813-34c5e12c6e36" />


### Image Shearing
  
<img width="630" height="408" alt="image" src="https://github.com/user-attachments/assets/45e1e2ff-1726-4380-b28e-1717e2ec387d" />


### Image Reflection

<img width="613" height="423" alt="image" src="https://github.com/user-attachments/assets/bbf8606c-0d23-4d8a-8783-ab8ba89cb925" />

### Image Rotation

<img width="647" height="421" alt="image" src="https://github.com/user-attachments/assets/b6a9a115-1c16-4542-a753-36d969372f97" />


##  Result

Thus, various geometric transformations such as translation, scaling, shearing, reflection, and rotation are successfully performed using OpenCV. These transformations demonstrate how images can be spatially manipulated for different computer vision applications.
