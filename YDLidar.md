# Setup

Clone the YDLIDAR repo into the `src` folder https://github.com/YDLIDAR/ydlidar_ros This should already be included in our repo via a submodule.

Run catkin_make in `igvc_ws` to build ydlidar_node and ydlidar_client

Create the udev name "/dev/ydlidar" for YDLIDAR via the following steps
```bash
roscd ydlidar/startup
sudo chmod 777 ./*
sudo sh initenv.sh
```

# More info
## Website http://www.ydlidar.com/product/X4