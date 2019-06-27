Welcome to the linux-nvidia-gpu-web-query wiki!


## Readme from "nvidia-smi --help-query-gpu"
* Nvidia version 410.48


## Our system
* Ubuntu Server 16.04 LTS with Apache2, PHP7.0, Nvidia 410.48
* Ubuntu Server 18.04 LTS with Apache2, PHP7.0, Nvidia 410.48
* We've maximum 12 GPUs in one rig


## Note
* The more GPU you have the more time it take to return the result (CPU, Ram, SSD not related)
* If any query provide more than 1 code like ["clocks.current.graphics" or "clocks.gr"]. We'll use the first one
* Size of return JSON file for 12 GPUs is approx 44KB