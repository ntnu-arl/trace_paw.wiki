## Setting up Nicla Vision
- The prototyping for the TRACEPaw utilized [OpenMV firmware](https://github.com/openmv/openmv) to power use MicroPython for fast and easy experimentation.
[Arduino's tutorial](https://docs.arduino.cc/tutorials/nicla-vision/getting-started) provides the first steps to configure Nicla Vision with OpenMV and MicroPython. You can find more details about the available MicroPython libraries and their documentation [here](https://docs.openmv.io/library/index.html).

- To execute a script independently of the OpenMV IDE, it is necessary to save the script as main.py on Nicla Vision. This enables the automatic execution of the script upon powering up the Nicla Vision platform.

## Data Collection and Cleaning
This section describes the process of collecting, synchronizing, and cleaning the data from various sensors for vision-based force estimation and terrain recognition.
### Data collection for vision-based force estimation
- Run [`dataCollection.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/dataCollection.py) on the host computer while upload the [`sensors/NiclaVision/device_code/image/main.py`](https://github.com/ntnu-arl/trace_paw/blob/main/SmartPawDataset/sensors/NiclaVision/device_code/image/main.py) on the Nicla Vision.
- **Note**: Before you execute the above `dataCollection.py`, please set the following variables according to your PC setup:
  - outputPath: path to the desired output directory
  - Nicla Vision COM port
  - pathCalMatrix: path to the calibration matrix for the external camera that you use
  - pathDistCoeff: path to the distortion coefficients for the external camera that you use
  - aruco_dct_type(i.e. DICT_5X5_100)


### Data collection for sound-based terrain recognition


## Neural Network Training and Deployment
