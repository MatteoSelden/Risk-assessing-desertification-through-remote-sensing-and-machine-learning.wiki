_Welcome to the model's tutorial page!_

I'll hopefully do a good job at explaining how to set up and run the image recognition model quickly, or either having some fun changing its parameteres and structure.
The tutorial will explain:
1. How to load data
2. How to use the model to make predictions
3. How to train a new version of the model

> You can look up from the 'Directory organization' page of this wiki a pre-made directory architecture guideline, so you don't have to go through the tedious process of figuring out the folder organization I've set-up and the model is used to deal with. 

# How to load the data
## Selecting the data
The resource I've used to obtain the training and testing data was: [Earth Explorer](https://earthexplorer.usgs.gov/).
The website is easy to access and I suggest registering with an account to save your preferences, it helps out in the long run.

The website has a pretty intuitive menu, but I will provide you some guidance to get the images that are required to make the model work.

From here, select, either numberically or by just clicking on the map, the coordinates of your area of interest:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/a70e2ad20f41c6108f144dd36f56a8e8bbafcf9d/Tutorial%20images/Coordinate%20selection.png)

Now, make sure the images have low cloud coverage, by filtering them to the minimum cloud cover possible. This is essential because it ensures the predictions aren't affected by the variability of cloud coverage in different images. The labelling and prediction functions both exclude the prediction of cloud cover and they work properly only if the inputted images satisfy low cloud coverage requirements (which I considered to be acceptable if under 1%). You can select this in the following menu:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/15e842e300b1a61e7798df1f4690ff6d3c878f3a/Tutorial%20images/Cloud%20cover.png)

Additionally, you can select a time period for the images you request. For the training process, I only selected images from the month of September to provide consistency with the vegetation cycles. You can do this from the this menu:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/b6901b2208bb5c30832dea5aef0046d754831252/Tutorial%20images/Date%20selection.png)

Now, let's choose the images to work with. I decided to train the model with images from Landsat 8-9 OLI/TIRS C2 L1 datasets. You can select those from the 'Data sets' section:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/62865cf7720aaad8820a68e87e25e3386900fce6/Tutorial%20images/Landsat%20selection.png)

## Downloading the data

You can now go to the 'Results' section and visualize all the images that match your requests. I will leave it to you to discover all the useful tools provided by the platform, rather focusing on the essentials.

There are two ways to downloaded the data desired:
- **Manual download:**

Click on the 'Download Options' icon under the specific image you want to download. This will open a menu will all possible data you can download regarding such image. I have downloaded the images as Full Resolution Browse (Reflective Color) GeoTIFF (14.00 MiB) files, since it provided good balance between good resolution and storage usage.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/acd08ab0ccd35bc6a585d1147f2995c045ad2ba1/Tutorial%20images/Download%20selection.png)

- **Bulk order:**

You can request a bulk order containing all files that match your requests. You can view selected files by clicking on the 'View Item Basket' button. You can request the download by clicking on 'Submit Standing Request' and following from there the platform's guidelines.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/c6d65a8b490de4fdb84f2197fa7ecf7cf76d3212/Tutorial%20images/Bulk%20download%20buttons.png)

Items you have selected for a bulk download will appear highlighted as shown here under. By clicking on the 'Add to Bulk Download' icon you can manually select/deselect images yourself.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/acd08ab0ccd35bc6a585d1147f2995c045ad2ba1/Tutorial%20images/Bulk%20download%20selection.png)

# How to use the model to make predictions
## Data and folder set-up
Data to be elaborated with the model needs to be downloaded in .TIF files, with dimensions of at least 5120x5120 pixels. Create a 'Test data' folder. Create 3 subfolders, to create the following organization in the directory:

'Data' -> 'Test data'
* -> 'Raw images'
* -> 'Cropped images'
* -> 'Patches'

> Already well thought-out directory architecture can be copied from the dedicated page in this wiki as I went and did it myself, avoiding you the work. You're welcome.

Store the images in the 'Raw images' folder. These will go through preprocessing, mainly getting cropped (storing them in 'Cropped images') and dividing them in easier to handle 128x128 pixels patches (stored in the 'Patches' folder). 

> !: Consider that each image gets processed by the model as 1600 _(=(5120:128)^2)_ patches, so computation is effectively scaled by a large factor even though the number of images may look small.

## Running the model
Download the code for the model (link) and open it on MATLAB. Go to the 'Testing' section of the code and make sure it's the only part of the code running.

> Have the 'Set-up introduction' part at the top of the code always running to avoid problems with folder's definitions and result's saving processes.

Select the model you want to use to make predictions and pick a nice name for it in the following lines of code:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/df714b5fe45f60baffa443440f47ac10e8f1fa0e/Tutorial%20images/Model%20selection.png)

> During development of this code, I have trained many models and I have uploaded the best one I could achieve. You can download the model from the repository (currently it's: model_BRG±5%_SAT±5%.mat).

Simply run the code. Yes, it's that simple. All results will be saved automatically for easy handling.

## Checking for results
You can find results stored in the 'Results' folder as follows:

* 'Results' -> 'Predictions': predictions on the data are stored as .mat and .csv files
* 'Results' -> 'Predictions' -> 'Visualized predictions': images in 40x40 resolution show the main class predicted patch-by-patch by the model
* 'Results' -> 'Metrics': useful metrics to evaluate model's performance are saved as .txt files
* 'Results' -> 'Graphs': graphs regarding model's performance are saved as .png images

# How to train a new version of the model
## Training the model
Simply run the 'Cosine annealing training' section and hope your computer can hold steady without exploding during the heavy training process. Checkpoints will be saved alongside the final model in the 'Models' folder, so even if traning fails midway or the model overfits/worsens, you can still track back to intermediate versions. Data about the traning process are also stored in the 'Training' sub-folder found in the 'Results' folder.

> !: The model process a lot of information, especially during launch and validation iterations. Take that into account when launching a training session and calibrate your traning attempts by first trying with a small test. Or don't (and hope your computer doesn't die on the spot!).

## Model parameters and architecture
I'll go through the main parameters you can tweak when training the model yourself, hopefully without forgetting any. The set-up uploaded is the one I used to squeeze the best results I could obtain myself, but I encourage playing around with the values and architecture to find your own best solutions.

### Model architecture
Here you can change the Convolutional Neural Network's (CNN) layer architecture, adjusting it or varying the parameters (like the droput rate). Just be sure you always feed in input the [128 128 3] array as it holds the 128x128 pixels of the patches it trains on (unless you match such changes in the pre-processing procedure), each having 3 values characterizing it (RGB spectrum).

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/bf7fc317e5f22d3dbb3c9d55f1e2c01879eb478b/Tutorial%20images/Layer%20architecture.png)

### Cosine annealing with warm-up function
I have set-up a custom function to determine the learning rates during training, implementing an initial warm-up sections (to provide a slow start that really helps with convergence) and a cosine annealing based main training period (that aids the model when it gets stuck in local minima). There isn't much to change over here, but more fundamentally, consider this as your free space to try out different ways to play with the learning rates during training.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/bf7fc317e5f22d3dbb3c9d55f1e2c01879eb478b/Tutorial%20images/Cosine%20annealing%20with%20warm-up%20function.png)

### Cosine annealing traning parameters
Parameters that determine the duration of traning are defined in this section. You can modify the reference learning rates the custom function works with to determine the learning rates ad-hoc for each epoch, as well as defining the total training epochs. The 'patience' parameter defined how many times the training process will tolerate a worsening in the validation loss at the end of an epoch. If the 'patience' limit is reached, training will stop prematurely, avoiding waste of computational resources.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/bf7fc317e5f22d3dbb3c9d55f1e2c01879eb478b/Tutorial%20images/Cosine%20annealing%20parameters.png)

### Training options
Here you can define the training options, choosing the validation dataset (and validation frequency, here for practicality it's been put to 1700 to be once per epoch with that specific set-up), the folder to save the checkpoints, the mini batch size and L2 regularization parameter. These options will be repeated for each epoch identically, as changing options are defined in a separate custom function.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/bf7fc317e5f22d3dbb3c9d55f1e2c01879eb478b/Tutorial%20images/Training%20options.png)

### Validation subset
The validation split used in traning can be modified here. It's useful to modulate depending on the behaviour of the model and the computing power sustainable during traning.

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/bf7fc317e5f22d3dbb3c9d55f1e2c01879eb478b/Tutorial%20images/Validation%20split.png)