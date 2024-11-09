_Welcome to the model's tutorial page!_

I'll hopefully do a good job at explaining how to set up and run the image recognition model quickly, or either having some fun changing its parameteres and structure.
The tutorial will explain:
1. How to load data
2. How to use the model to make predictions
3. How to train a new version of the model

# How to load the data
## Downloading the data
The resource I've used to obtain the training and testing data was: [Earth Explorer](https://earthexplorer.usgs.gov/).
The website is easy to access and I suggest registering with an account to save your preferences, it helps out in the long run.

The website has a pretty intuitive menu, but I will provide you some guidance to get the images that are required to make the model work.

From here, select, either numberically or by just clicking on the map, the coordinates of your area of interest:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/a70e2ad20f41c6108f144dd36f56a8e8bbafcf9d/Tutorial%20images/Coordinate%20selection.png)

Now, make sure the images have low cloud coverage, by filtering them to the minimum cloud cover possible. This is essential because it ensures the predictions aren't affected by the variability of cloud coverage in different images. The labelling and prediction functions both exclude the prediction of cloud cover and they work properly only if the inputted images satisfy low cloud coverage requirements (which I considered to be acceptable if under 1%). You can select this in the following menu:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/15e842e300b1a61e7798df1f4690ff6d3c878f3a/Tutorial%20images/Cloud%20cover.png)

Additionally, you can select a time period for the images you request. For the training process, I only selected images from the month of September to provide consistency with the vegetation cycles. You can do this from the this menu:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/3beb0a22bba31d32f698a053d0706d602478bafc/Tutorial%20images/Date%20selection.png)

Now, let's choose the images to work with. I decided to train the model with images from Landsat 8-9 OLI/TIRS C2 L1 datasets. You can select those from the 'Data sets' section:

![](https://github.com/MatteoSelden/Risk-assessing-desertification-through-remote-sensing-and-machine-learning/blob/62865cf7720aaad8820a68e87e25e3386900fce6/Tutorial%20images/Landsat%20selection.png)