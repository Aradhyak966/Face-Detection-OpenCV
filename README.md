1) Imports the OpenCV library — essential for image and video processing.
2) Loads a pre-trained Haar Cascade model for frontal face detection (provided by OpenCV).
3) Reads an image from your local system. The r ensures the path is treated as a raw string (avoiding escape errors).
4) Checks whether the image was loaded successfully or not.
5) Converts the image to grayscale since face detection works better on grayscale images.
6) Detects faces in the image using the Haar Cascade classifier.
7) Draws blue rectangles around detected faces.Displays the result and waits for any key to close the window.
8) Output: The image opens in a window showing blue rectangles around detected faces.
