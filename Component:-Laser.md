The type of sensor used for this project is the KY-008 Laser and Laser Detector. 

## Approach to Sensor

This is a preliminary approach to using the laser in our project.

1. Keep an array of number of samples per rotation
  * Easiest way is probably to see how many 0's compared to 1's, and how many 0's in a row there are. A '0' indicates that the laser was detected
2. Use the average in the array to calculate when to change the LED display.
  * This helps determine how many radians each sample covers
3. At the appropriate location in the rotation, set the LED values using the bitmap information.

## References
* https://www.elabpeers.com/ky-008-laser-x-laser-detector.html
* https://www.youtube.com/watch?v=KX_-MPOJNXY