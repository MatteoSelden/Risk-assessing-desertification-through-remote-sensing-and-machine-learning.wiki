> _Unfortunately_, I have not figured out how to upload an empty example directory on GitHub. So, pardon my incompetence and deal with this detailed page showcasing how you should set-up the folders in order for them to match the names and structure I've used in the MATLAB code.

For clarity: bullet points indented mean _folder inside another folder_.
For example: 'Data/Test data' will be indicated as:

'Data'
* 'Test data' 

***

The strucure is hereby described:

Desertification modelling _(or any fun name you want to name this project)_
* 'Data'
* * 'Training data'
* * * 'Raw images'
* * * 'Cropped images'
* * * 'Patches'
* * 'Test data'
* * * 'Raw images'
* * * 'Cropped images'
* * * 'Patches'

* 'Models'
* * 'Layers and options'
* * 'Checkpoints'

* 'Results'
* * 'Graphs'
* * 'Metrics'
* * 'Predictions'
* * * 'Visualized predictions'
* * 'Training'