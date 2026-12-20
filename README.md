
Combined Cycle Power Plant Output Prediction

A deep learning regression project using an Artificial Neural Network (ANN) to predict the net hourly electrical energy output of a Combined Cycle Power Plant from ambient sensor readings.

Dataset

• Inputs: Ambient Temperature (AT), Exhaust Vacuum (V), Ambient Pressure (AP), Relative Humidity (RH)
• Target: Net Hourly Electrical Energy Output (PE in MW)
• Size: 9,568 samples

Implementation

Built with Python, TensorFlow/Keras, Scikit-learn, Pandas, and NumPy. Features were normalized using StandardScaler and trained with a dense ANN (ReLU activation, Adam optimizer, MSE loss) to accurately forecast power generation.
