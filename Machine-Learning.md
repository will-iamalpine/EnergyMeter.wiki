# Machine Learning Overview
Our model was constructed with Keras & Tensorflow. This is a multi-class classification problem. There is some overlap among electronic signatures of appliances with similar electrical components (a toaster and a hot plat are both resistive loads and it follows that they would have similar load signatures). If we were implementing classification at a finer level there may be some overlap among different make/models in appliance types, however this is beyond the scope of our project, so it is not our concern.

# Featureset Description
Using the EmonPi, we collected the appliance type (inputted by user), and the consumption signature of the device in a CSV format. These fields include: time, power factor, phase angle, real/reactive/apparent power, and RMS voltage/current. This constitutes 8 features that are recorded in a rolling window, which is used to perform the classification. 

# Data Collection Procedure 
Data collection was done manually. We wrote a script which prompts the user for the type of the appliance being sampled. This is used to label a window of data containing different electronic signature features over a set time period. After the type of the appliance is entered, the script starts a short countdown before prompting the user to initiate the appliance. The script has built in error detection that halts collection for various reasons including erroneous power data, serial read errors, and output errors. Each sample is saved to a CSV which is then added to the training dataset.

# Dataset Training
Given the simplicity of our neural network, we initially attempted a run with 20 samples for each device. This gave us a 60% accuracy rate. Along the way, we discovered numerous issues with our data formatting, so rewrote our data pipeline. After tuning our model, we achieved ~90% accuracy with 100 samples per device.

# Dataset Labels
Due due our previously defined scope, we chose to limit the detail of the appliance classification to seven appliances for our proof of concept. Labels are used to describe the appliance class (heatpad, kettle, laptop, inductioncooktop, hairdryer). During training data collection, the appliance label is input at the start of each session, and the files are automatically incremented with the run number. There is little room for interpretation regarding appliance labels on behalf of the user, so it is unlikely there is any bias inserted.

# Neural Network Model Design/Architecture
For simplicity, we chose a three-layer dense network. There was no significant performance difference between architectures that warranted additional work. We are still studying our model, but focusing on real-world data collection, and less on model accuracy.
![Image](https://user-images.githubusercontent.com/8934290/54455367-d7fd4e00-4718-11e9-9492-52c09460da44.png)

# Hyperparameters Of Model
* Optimization algorithm: adam
* Training: 20 epochs
* Regularization: relu and softmax (final layer)

How will you evaluate the progress of your training. Do you think your validation accuracy will reflect real life? This is a low-precision application, as it is used to inform behavioral change. The validation accuracy will be sufficient for real-life feedback

# Data Augmentation
