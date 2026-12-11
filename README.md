# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.
## Program:
import cv2
import numpy as np
import matplotlib.pyplot as plt
faceImage = cv2.imread('boy_portrait.jpg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
<img width="690" height="430" alt="Screenshot 2026-12-11 161116" src="https://github.com/user-attachments/assets/38878b6c-e22c-42bd-a171-cee492ee575c" />

faceImage.shape
glassPNG = cv2.imread('sunglass.png',-1)
plt.imshow(glassPNG[:,:,::-1]);plt.title("glassPNG")
<img width="682" height="342" alt="Screenshot 2026-12-11 161134" src="https://github.com/user-attachments/assets/854f0d36-14cb-4ba0-a595-042004c1512c" />

glassPNG = cv2.resize(glassPNG,(260,50))
print("image Dimension ={}".format(glassPNG.shape))
glassBGR = glassPNG[:,:,0:3]
glassMask1 = glassPNG[:,:,3]
plt.figure(figsize=[15,15])
plt.subplot(121);plt.imshow(glassBGR[:,:,::-1]);plt.title('Sunglass Color channels');
plt.subplot(122);plt.imshow(glassMask1,cmap='gray');plt.title('Sunglass Alpha channel');
<img width="903" height="132" alt="Screenshot 2026-12-11 161145" src="https://github.com/user-attachments/assets/b93233a8-e19f-49e0-8960-0e2414db30fc" />

#faceWithGlassesNaive = resized_faceImage.copy()
faceWithGlassesNaive = faceImage.copy()

faceWithGlassesNaive[350:400,370:630]=glassBGR

plt.imshow(faceWithGlassesNaive[...,::-1])
<img width="690" height="407" alt="Screenshot 2026-12-11 161157" src="https://github.com/user-attachments/assets/f499f98d-42b9-4cdd-a5ad-add90f81a1bf" />

glassMask = cv2.merge((glassMask1,glassMask1,glassMask1))


glassMask = np.uint8(glassMask/255)


faceWithGlassesArithmetic = faceImage.copy()

eyeROI= faceWithGlassesArithmetic[350:400,370:630]

maskedEye = cv2.multiply(eyeROI,(1-  glassMask ))


maskedGlass = cv2.multiply(glassBGR,glassMask)


eyeRoiFinal = cv2.add(maskedEye, maskedGlass)

plt.figure(figsize=[20,20])
plt.subplot(131);plt.imshow(maskedEye[...,::-1]);plt.title("Masked Eye Region")
plt.subplot(132);plt.imshow(maskedGlass[...,::-1]);plt.title("Masked Sunglass Region")
plt.subplot(133);plt.imshow(eyeRoiFinal[...,::-1]);plt.title("Augmented Eye and Sunglass")


faceWithGlassesArithmetic[350:400,370:630]=eyeRoiFinal

plt.figure(figsize=[20,20]);
plt.subplot(121);plt.imshow(faceImage[:,:,::-1]); plt.title("Original Image");
plt.subplot(122);plt.imshow(faceWithGlassesArithmetic[:,:,::-1]);plt.title("With Sunglasses");

<img width="901" height="102" alt="Screenshot 2026-12-11 161208" src="https://github.com/user-attachments/assets/65b0cb4e-83ce-4551-bb8f-c6cf65b43324" />

# OUTPUT
<img width="901" height="260" alt="Screenshot 2026-12-11 161219" src="https://github.com/user-attachments/assets/42fe7280-ca6b-4bc9-a37d-b35cf4d38d6e" />

### RESULT:
Thus Adding Sunglasses to Your Passport Photo Using OpenCV is done successfully.
