# Welcome to the Raspberry_Pi_Recorder wiki!
This projects main purpose is to use the Raspberry Pi as a platform to easily develop and test our ideas as to what is needed in a device that will be used to control and monitor pests in New Zealand.

Why the Raspberry Pi? The community, available hardware and software makes the Raspberry Pi a great place for testing our ideas without too much cost and time. The android platform was previously used when we intended to just record audio from birds but as we wanted to test other ideas (thermal and IR cameras to monitor pests) we found the Raspberry Pi to be a better place for development.

## The different parts

### IR Video Recording
An IR night vision camera is used to record video at night and day, assisted by IR LEDs when the natural lighting is not sufficient.  
The camera is currently triggered by a motion sensor (PIR).

#### Hardware 
* https://nicegear.co.nz/raspberry-pi/5mp-night-vision-camera-for-raspberry-pi/

#### Tasks
* Improve the PIR sensor. At the moment the sensor seams to be too sensitive and there are allot of false positives. 

### Thermal Video Recording
A Lepton thermal camera is used to capture images as 5 fps while analyzing them to see if there is a "hot spot" in the image, normally caused by an animal. When a "hot spot" is found it will continue to take images at 5 fps but will now save them in a folder. After the "hot spot" is no longer detected the images will be converted to a .avi using ffmpeg then uploaded to the server.

#### Hardware
* https://www.sparkfun.com/products/13233

#### Tasks
* The way of detecting if there is a animal in frame is very crude and needs to be tested as to how reliable it is. 
* The current Lepton library only has an option for capturing images and not video, so adding a proper way to record video that doesn't involve recording lots of images then converting them into an AVI using ffmpeg.

## To-Do
* Sound Recorder. The Raspberry Pi with some additional hardware is able to record sound.  
This could be used to listen to bird calls.
* Adding 3G, GPS.  
This allows the device to be outside of wifi range and can add latitude and longitude onto the data.