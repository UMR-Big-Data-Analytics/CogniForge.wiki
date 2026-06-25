# Purpose
The rust prediction tool detects if a steel part is rusty. The output depends on if there is any amount of rust visible in the provided image. This means the prediction returns a **boolean** value. So the model will return `True` when there is some rust, otherwise `False`.

# Usage
## Detection using existing model
1. Open the *Rust Detection - Inference* tool page in the navigation menu.
2. On the *Data* tab, select a folder containing small photos of steel to run the classification on. A message will appear which shows the resolution of the dataset. This is important for the next step.
3. Switch to the *Model Selection* tab. Using the dropdown menu, select a machine learning model which was trained beforehand. The available models will be filtered to those specialized for rust detection to prevent errors later on. Also, it is checked that the model can work with the resolution of the images selected in the *Data* tab.
4. After selecting a model, check the table on the bottom to be sure you chose the one you wanted. It will contain detailed information about the machine learning model, like the optimizer used during training.
5. Then go to the *Prediction Analysis* tab. There you first have to enter a name for the analysis results and specify where to store them in the database.
6. Press *Predict* and wait for the results. This can take some time.
7. On success, a table will show which images contained rust or not. Also you can see metrics like the overall percentage of rusty steel images.
8. For a more in depth analysis you can directly go to the FURTHRmind database and download the results of the prediction as a CSV file. You can find them at the location specified in step 5.

## Training a new model
1. Open the *Rust Detection - Training* tool page in the navigation menu.
2. On the *Data* tab, select two folders containing small photos of steel to use as a training dataset. A message will appear which shows the resolution of the dataset. The user interface will ensure that you select one folder with images containing rust and another one without rust.
3. Switch to the *Model Config* tab. There you can specify the kinds of models you want to train on the previously selected data. You can select multiple options of the same type, like multiple optimizers.
4. Then go to the *Training Process* tab and press *Train X models*. Now a new machine learning model will be trained for each possible combination of the chosen settings on the *Model Config* tab. You will see log messages with timestamps during the long running process.
5. When the training finished, you can see how the newly trained models performed using the plots and metrics saved in the FURTHRmind database.

# Implementation
## Inference
First, the code loads the model file and all the images from the database into main memory.

Secondly, the code reads the metadata fields associated with the selected model. They contain important details on what kind of data it expects: If the images should be grayscaled, normalized or some special preprocessing is necessary.

Thirdly, the images get parsed and preprocessed, if necessary. This automatically executes the necessary processing determined in the previous step. This means, the tool can load color images from the database even if the model only supports grayscale. Then it would grayscale the images on-the-fly.

Fourthly, the classification model is invoked to detect rust on the prepared steel images. It predicts `True` for a specific image when it contains any amount of rust, otherwise `False`.

Fifthly, the model output is analyzed. The code renders a table with rows for each image, containing the filename, a link to an image viewer and a boolean for the rust status. Also the overall percentage of rusty images will be computed and displayed.

Lastly, the result table is saved in the database. To be able to later see to which dataset and model it corresponds, links will be created from the table to the files used during inference.

## Training
First, the code generates all possible combinations of the chosen settings (cartesian product).

Secondly, for each setting, it gets checked for validity.  This is needed because not every option is compatible with every other option. For example, when using a pretrained model, grayscaling must be disabled. Those invalid setting combinations will be skipped instead of throwing an exception later on.

Thirdly, the rusty and stainless images get downloaded, parsed and preprocessed according to the currently selected setting. The dataset is automatically split into training, testing and evaluation data for the later steps.

Fourthly, a blank instance of the model based on the settings is generated and trained. Relatively often an error happens during this step, because a specific model is not compatible with all kinds of images or preprocessing steps. Because of the wide variety of models and settings not all of these cases can be checked beforehand during step 2. When an error happens here, a detailed message is printed out and the training process continues with the next setting combination, instead of crashing hard.

Lastly, the trained model is uploaded to the FURTHRmind database together with multiple evaluation metrics. Links between the model, the image dataset and the metrics will be created for easy reference later. The generated evaluation data includes a confusion matrix, the accuracy and many more metrics.

# Credits
The rust prediction was developed by Valerie Durbach during her master thesis. Lutz Kremer later integrated her code into *CogniForge* and created a graphical user interface for it.