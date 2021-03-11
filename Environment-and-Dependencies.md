python version: 3.6 (higher versions are untested and may introduce errors)

# General: 

- Linux: `./setup.sh` in the `Team8` directory should take care of the conda and pip installs described below generating the `meat` environment as intended.

- Raspberry Pi: `./setup_rpi.sh` in the `Team8` directory should take care of the conda and pip installs described below generating the `meat` environment as intended for the controller.

## audio
Linux: `sudo apt-get install portaudio19-dev python-all-dev python3-all-dev libpulse-dev swig` (replace apt-get with whatever package manager your distro uses)

Windows: TODO

`python -m pip install --upgrade pip pyaudio setuptools wheel`

`python -m pip install --upgrade pocketsphinx`

`python -m pip install SpeechRecognition`

## MQTT
`conda install -c conda-forge paho-mqtt`

## homography
`conda install -c conda-forge opencv=4.1.1`

## handtrack
`conda install -c conda-forge opencv=4.1.1`

## gesture
`conda install -c conda-forge cvxpy`

`conda install pandas`

## UI
`conda install -c anaconda pyqt`

## misc
`conda install numpy=1.19`