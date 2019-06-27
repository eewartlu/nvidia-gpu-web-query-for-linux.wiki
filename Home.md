Welcome to the NVIDIA GPU web query for Linux


## Readme from "nvidia-smi --help-query-gpu"
* [NVIDIA version 410.48](https://github.com/eewartlu/nvidia-gpu-web-query-for-linux/wiki/Help-of-Nvidia-410.48)


## Our system
* Ubuntu Server 16.04 LTS with Apache2, PHP7.0, Nvidia 410.48
* Ubuntu Server 18.04 LTS with Apache2, PHP7.0, Nvidia 410.48
* We've maximum 12 GPUs in one rig


## Note
* The more GPU you have the more time it takes to return the result (CPU, Ram and SSD are not related)
* If any query provide more than 1 code like ["clocks.current.graphics" or "clocks.gr"]. We'll use the first one
* Size of JSON file for 12 GPUs is approx 44KB