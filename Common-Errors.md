##### Issue: `Illegal instruction (core dumped)` when using face_recognition or running examples.

`dlib` is compiled with SSE4 or AVX support, but your CPU is too old and doesn't support that.
You'll need to recompile `dlib` after [making the code change outlined here](https://github.com/ageitgey/face_recognition/issues/11#issuecomment-287398611).

##### Issue: `RuntimeError: Unsupported image type, must be 8bit gray or RGB image.` when running the webcam examples.

Your webcam probably isn't set up correctly with OpenCV. [Look here for more](https://github.com/ageitgey/face_recognition/issues/21#issuecomment-287779524).

##### Issue: `MemoryError` when running `pip2 install face_recognition`

The face_recognition_models file is too big for your available pip cache memory. Instead,
try `pip2 --no-cache-dir install face_recognition` to avoid the issue.

##### `AttributeError: 'module' object has no attribute 'face_recognition_model_v1'`

The version of `dlib` you have installed is too old. You need version 19.7 or newer. Upgrade `dlib`.

##### `Attribute Error: 'Module' object has no attribute 'cnn_face_detection_model_v1'`

The version of `dlib` you have installed is too old. You need version 19.7 or newer. Upgrade `dlib`.

##### `TypeError: imread() got an unexpected keyword argument 'mode'`

This error should go away in the latest version of face_recognition as scipy is no longer a requirement.

But the root cause in older versions was that the version of `scipy` you have installed is too old. You need version 0.17 or newer.