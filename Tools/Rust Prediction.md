# Purpose
The rust prediction tool detects if a steel part is rusty. The output depends on if there is any amount of rust visible in the provided image. This means the prediction returns a **boolean** value.

# Usage
1. Open the *Rust* tool page in the navigation menu.
2. Select the trained machine learning model you want to use on the left side.
3. Select a folder containing small images of steel to run the classification on. **You have to be careful that all the images have the size which the selected model expects.** The expected image size is encoded after the `_input-` part in the model filename.
4. Press *Predict* and wait for the results. This can take some time.
5. The result will be a message which says if there is any rust in any of the provided images. The first rusty steel segment will also be shown, if applicable.

# Implementation
First, the code loads the model file and all the images from the database into main memory.

Secondly, the code parses the filename of the selected model. It contains important details on what kind of data it expects: If the images should be grayscaled, normalized or some special preprocessing is necessary.

Thirdly, the images get parsed and preprocessed, if necessary. This automatically executes the necessary processing determined in the previous step. This means, the tool can load color images from the database even if the model only supports grayscale. Then it would grayscale the images on-the-fly.

Fourthly, the classification model is invoked to detect rust on the prepared steel images. It predicts `True` for a specific image when it contains any amount of rust.

Lastly, the model output is analyzed. The code checks if there was any image in the set which contained visible rust. The first rust image gets displayed. If there was none, a corresponding text message appears.

# Credits
The rust prediction was developed by Valerie Durbach during her master thesis. Students working on *CogniForge* integrated her code later.