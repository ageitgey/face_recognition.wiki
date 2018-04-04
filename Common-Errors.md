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

##### List Index out of Range errors

If you write code like this:

```python
    unknown_face_encoding = face_recognition.face_encodings(unknown_image)[0]
```

You might get an error like this:

```
IndexError: list index out of range
```

This has nothing to do with this library. This is a bug in your own code. The `face_recognition.face_encodings(unknown_image)` function returns an array with one element for each face detected in the image. If you check the first element of the array directly (i.e. element `[0]`) without first testing the length of the array, you'll get this error if no faces were detected in the image.

The safe way to fix the code to avoid this error is like this:

```python
    unknown_face_encodings = face_recognition.face_encodings(unknown_image)

    if len(unknown_face_encodings) > 0:
        unknown_face_encoding = unknown_face_encodings[0]
```