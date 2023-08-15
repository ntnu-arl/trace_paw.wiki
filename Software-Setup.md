## Setting up Nicla Vision
- The prototyping for the TRACEPaw utilized [OpenMV firmware](https://github.com/openmv/openmv) to power use MicroPython for fast and easy experimentation.
[Arduino's tutorial](https://docs.arduino.cc/tutorials/nicla-vision/getting-started) provides the first steps to configure Nicla Vision with OpenMV and MicroPython. You can find more details about the available MicroPython libraries and their documentation [here](https://docs.openmv.io/library/index.html).

- To execute a script independently of the OpenMV IDE, it is necessary to save the script as main.py on Nicla Vision. This enables the automatic execution of the script upon powering up the Nicla Vision platform.

## Data Collection and Cleaning
This section describes the process of collecting, synchronizing, and cleaning the data from various sensors for vision-based force estimation and terrain recognition.

### For vision-based force estimation
- <u>Data Collection</u>
  - Run [`dataCollection.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/dataCollection.py) on the host computer while upload the [`sensors/NiclaVision/device_code/image/main.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/sensors/NiclaVision/device_code/image/main.py) on the Nicla Vision.
  - **Note**: Before you execute the above `dataCollection.py`, please set the following variables according to your PC setup:
    - `outputPath`: path to the desired output directory
    - `Nicla Vision COM port`
    - `pathCalMatrix`: path to the calibration matrix for the external camera that you use
    - `pathDistCoeff`: path to the distortion coefficients for the external camera that you use
    - `aruco_dct_type`(i.e. DICT_5X5_100)
  - Manage the recording with keyboard commands as follows:
    - Press `'r'` to start recording
    - Press `'p'` to pause recording
    - Press `'q'` to exit program

- <u>Data Cleaning and Processing</u>
  - Run [`dataCleaning.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/dataCleaning.py) to clean the data(remove data for the configurations where two aruco markers are not visible, extract relative paw-platform orientation and normalize the force output between 0 and 1). This returns a new `.csv` file.


### For sound-based terrain recognition
- <u>Data Collection</u>
  - Run [`soundCollection.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/soundCollection.py) to collect the data, while execute the [`sensors/NiclaVision/device_code/sound/main.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/sensors/NiclaVision/device_code/sound/main.py) script on the Nicla Vision.
  - Set variables — `outputPath`, `Nicla Vision COM Port`, and `desired terrain classes` inside `soundCollection.py`
  - Manage the recording with keyboard commands as follows:
    - Press `'r'` to start recording
    - Press `'p'` to pause recording
    - Press `'q'` to exit program

- <u>Data Processing</u>
  - [`audio.ipynb`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/audio.ipynb) focuses on constructing data loading structures by creating data corresponding to its respective class folder. Additionally, it performs audio data analysis using power spectrum
  - [`audioVisualization.ipynb`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/audioVisualization.ipynb) serves to isolate the impactful portions of audio tracks and conducts feature extraction and visualization through MFCC (Mel Frequency Cepstral Coefficients).

You can access the dataset generated during our experiments by visiting this link: [here](https://github.com/ntnu-arl/trace_paw/wiki/Training-&-Test-Dataset).

## Neural Network Training and Deployment
This section describes the training of neural networks for force estimation and audio classification and the deployment of the models to the Nicla Vision.

### Training
- [`forceEstimation.ipynb`](https://github.com/ntnu-arl/trace_paw/blob/main/NeuralNetwork/forceEstimation.ipynb): provides insights into the preprocessing, analyzing done to the image data to calculate forces, detailing the hyperparameter searches done
- [`audioClassification.ipynb`](https://github.com/ntnu-arl/trace_paw/blob/main/NeuralNetwork/audioClassification.ipynb): handles audio data and facilitates terrain classification tasks using different supervised learning techniques.
- The [folder](https://github.com/ntnu-arl/trace_paw/tree/main/NeuralNetwork) also contains various scripts to plot the results obtained.

### Model Deployment on Nicla Vision
- Running the saved ML models on Nicla Vision requires us to port the models to TensorFlowLite(`TFLite`). The [`port_tflite.py`](https://github.com/ntnu-arl/trace_paw/blob/main/NeuralNetwork/port_tflite.py) does the same job. In order to preserve the accuracy of the models, the validated models haven't been quantized. If you need to quantize them, please refer to the comments in the same script. Some of the ported models in our experiments can be found under the [`Pretrained-Models`](https://github.com/ntnu-arl/trace_paw/wiki/Pretrained-Models) page.
- After porting the model to TFLite, transfer it into the storage memory of the Nicla Vision and use the [`MCU_Testcode.py`](https://github.com/ntnu-arl/trace_paw/blob/main/MCU_Testcode.py) script in the repository with OpenMV IDE to execute the models.


