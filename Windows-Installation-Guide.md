## Prerequisite
- Install [Visual Studio](https://visualstudio.microsoft.com/) 2015 or newer.
- Install [CMake](https://cmake.org/).
- Install Git. I recommend [SourceTree](https://www.sourcetreeapp.com/) or [GitKraken](https://www.gitkraken.com/).

## Dependencies
Install the following dependencies by following the provided links.  
It's best to install all the libraries under the same directory then set the CMAKE_INSTALL_PREFIX environment variable to that directory to help CMake find them automatically. Boost and OpenCV have their own special environment variables for that.

| Library                                                            | Minimum Version | Notes                                    |
|--------------------------------------------------------------------|-----------------|------------------------------------------|
| [Boost](http://www.boost.org/)                                     | 1.65.1          |                                          |
| [OpenCV](http://opencv.org/)                                       | 3.0             |                                          |
| [Caffe](https://github.com/BVLC/caffe)                             | 1.0             |☕️                                        |
| [Eigen](http://eigen.tuxfamily.org)                                | 3.0.0           |                                          |

## Face Swap
- Use CMake and your favorite compiler to build and install the library.
- Download the [landmarks model file](http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2) and extract to "data" in the installation directory.
- Download the [face_seg_fcn8s.zip](https://github.com/YuvalNirkin/face_segmentation/releases/download/1.0/face_seg_fcn8s.zip) and extract to "data" in the installation directory.
- Download the [face_seg_fcn8s_300_no_aug.zip](https://github.com/YuvalNirkin/face_segmentation/releases/download/1.1/face_seg_fcn8s_300_no_aug.zip) and extract to "data" in the installation directory.
- Download the [3dmm_cnn_resnet_101.zip](https://github.com/YuvalNirkin/face_swap/releases/download/0.9/3dmm_cnn_resnet_101.zip) and extract to "data" in the installation directory.
- Add face_swap/bin to path.