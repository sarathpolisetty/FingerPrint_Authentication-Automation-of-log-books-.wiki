Welcome to the FingerPrint_Authentication-Automation-of-log-books- wiki!

Here is the solution for that:-
* Initially we can get the images of fingerprints using some fingerprint scanner like R307 along with aurdino.
* For reading the fingerprint images, one can use "Adafruit fingerprint library" which has a lot number of functions to read the image from scanner, to convert that to template etc. (one has to clearly understand the programmes got with the package, to use them efficiently.)
* Using the getimage() function present in the programme called Register fingerprint, in Adafruit package one can get the image of fingerprint to the r30x module.
* After that using python programming one can communicate to the arduino board, in tern with the fingerprint module.(Arduino+Python).
* From that we can get the image of the fingerprint from the R30x module to arduino, then to python programme and finally from python programme to local storage/Cloud/Sql Data base etc..
* Here I will explain the process step by step.
* # CONNECTING ARDUINO AND ADAFRUIT FINGERPRINT MODULE(R30x series only).# 

![https://drive.google.com/open?id=1rXy2CvySgljvkuXYwFFNK9G5UyTRUO06](https://drive.google.com/open?id=1rXy2CvySgljvkuXYwFFNK9G5UyTRUO06)

R30x pin diagram:

![https://drive.google.com/open?id=18H4IMCvlUpzvzFFYwWcWVzCEbnvOIIu3](https://drive.google.com/open?id=18H4IMCvlUpzvzFFYwWcWVzCEbnvOIIu3)

## Adafruit Fingerprint library:
https://github.com/adafruit/Adafruit-Fingerprint-Sensor-Library


Next copy the code in the code section to the arduino software and dump it into the arduino board and do execute it.


