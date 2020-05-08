# Welcome to the SimpleOpenCV wiki!
## OpenCV 4.3 Installation script on Ubuntu 18.04.
run the script to install and build OpenCV 4.3.0 on ubuntu. Tested on Ubuntu 18.04.

## How to use.
`chmod +x install.sh`

`sudo ./install.sh`

## so what happens here
* This script download and install the dependencies first and then build the OpenCV 4.3 from the source.
* Opencv 4.3 source will be downloaded from git. If Opencv 4.3 already exists in the same path as this script, the download action will be skipped.

* the environment variables set to `OpenCV_DIR` and `/usr/local/lib`

* at last, the checkinstall will check if the installation completed successfully.

> Feel free to edit this script.