# Architecture
All segmentation models were trained using the AGU-Net architecture set up with 5 levels, [16, 32, 128, 256, 256] as convolution blocks, multi-scale input, deep supervision, and a single attention scheme. The full details can be found in this [article](https://www.frontiersin.org/articles/10.3389/fradi.2021.711514/full).  

[[https://user-images.githubusercontent.com/24223628/177963089-3c880381-17f7-49ff-9c33-8b09826d06a3.png|width=600px]]


# Models specificities
## 1. Glioblastomas
* Dataset: The model has been trained from **2134** Gd-enhanced T1-weighted MRI volumes, coming from fourteen different hospitals.
* Preprocessing: (i) resampling to an isotropic space of 1 cubic mm, (ii) skull-stripping, (iii) volume resizing to 128x128x144 voxels, (iv) intensity normalozation to [0, 1].
* Training: from scratch using the Adam optimizer (with 1e-3 as learning rate), over a batch size of 32 samples using gradiant accumulation, stopped after 30 consecutive without validation loss improvement.

## 2. Lower-grade diffuse gliomas
* Dataset: The model has been trained from **659** FLAIR MRI volumes, gathered from four different hospitals.
* Preprocessing: (i) resampling to an isotropic space of 1 cubic mm, (ii) tight clipping around the patient head, (iii) volume resizing to 128x128x144 voxels, (iv) intensity normalozation to [0, 1].
* Training: from scratch using the Adam optimizer (with 1e-3 as learning rate), over a batch size of 32 samples using gradiant accumulation, stopped after 30 consecutive without validation loss improvement.

## 3. Meningiomas
* Dataset: The model has been trained from **719** Gd-enhanced T1-weighted MRI volumes, collected from different hospital and clinics within Trondheim, Norway.
* Preprocessing: (i) resampling to an isotropic space of 1 cubic mm, (ii) tight clipping around the patient head, (iii) volume resizing to 128x128x144 voxels, (iv) intensity normalozation to [0, 1].
* Training: from scratch using the Adam optimizer (with 1e-3 as learning rate), over a batch size of 32 samples using gradiant accumulation, stopped after 30 consecutive without validation loss improvement.

## 4. Metastases
* Dataset: The model has been trained from **396** Gd-enhanced T1-weighted MRI volumes, coming from two different hospitals. 
* Preprocessing: (i) resampling to an isotropic space of 1 cubic mm, (ii) tight clipping around the patient head, (iii) volume resizing to 128x128x144 voxels, (iv) intensity normalozation to [0, 1].
* Training: fine-tuned over the best glioblastoma model, using the Adam optimizer (with 1e-4 as learning rate), over a batch size of 32 samples using gradiant accumulation, stopped after 30 consecutive without validation loss improvement.

# Assessed segmentation performance
![image](https://user-images.githubusercontent.com/24223628/178284230-50c49b0b-517f-420c-8d40-45acecd90e8c.png)

