Make sure you built face_swap with the python binding enabled.  
Add "path/to/face_swap/interfaces/python" to Python path.

First initialize the FaceSwap class:
```Python
import face_swap_py as fspy
import numpy as np
import cv2

# Initialize face swap
landmarks_path = 'data/shape_predictor_68_face_landmarks.dat'
model_3dmm_h5_path = 'data/BaselFaceModel_mod_wForehead_noEars.h5'
model_3dmm_dat_path = 'data/BaselFace.dat'
reg_model_path = 'data/3dmm_cnn_resnet_101.caffemodel'
reg_deploy_path = 'data/3dmm_cnn_resnet_101_deploy.prototxt'
reg_mean_path = 'data/3dmm_cnn_resnet_101_mean.binaryproto'
seg_model_path = 'data/face_seg_fcn8s.caffemodel'          # or 'data/face_seg_fcn8s_300.caffemodel' for lower resolution
seg_deploy_path = 'data/face_seg_fcn8s_deploy.prototxt'    # or 'data/face_seg_fcn8s_300_deploy.prototxt' for lower resolution
generic = False
with_expr = True
with_gpu = False
gpu_device_id = 0
fs = fspy.FaceSwap(landmarks_path, model_3dmm_h5_path,
            model_3dmm_dat_path, reg_model_path,
            reg_deploy_path, reg_mean_path,
            seg_model_path, seg_deploy_path,
            generic, with_expr, with_gpu, gpu_device_id)
```

Face swapping 2 images:
```Python
img1 = cv2.imread('data/images/brad_pitt_01.jpg')
img2 = cv2.imread('data/images/bruce_willis_01.jpg')
fd1 = fspy.FaceData(img1)
fd2 = fspy.FaceData(img2)
result_img = fs.swap(fd1, fd2)
```

For more control each image can be processed independently. Intermediate data for each image will be stored in it's corresponding FaceData object.
```Python
fs.process(fd1)
fs.process(fd2)
result_img = fs.swap(fd1, fd2)
```