# Welcome to the SimpleOpencv wiki!
## OpenCV 3.2 Installation script on Ubuntu 16.04.
run the script to install and build opencv 3.2.0 on ubuntu OS. Tested on Ubuntu 16.04.

## How to use.
`chmod +x opencv3.2.sh`

`sudo ./opencv3.2.sh`

## so what happens here
* This script download and install the dependencies first and then build the OpenCV 3.2 from source.
* Opencv 3.2 source will be downloaded from git. If Opencv 3.2 already exists in the same path as this script, the download action will be skiped.

* the environment variables set to `OpenCV_DIR` and `/usr/local/lib`

* at last the checkinstall will check if the installation completed successfully.

> Feel free to edit this script.