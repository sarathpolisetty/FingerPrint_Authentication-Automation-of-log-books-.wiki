Welcome to the FingerPrint_Authentication-Automation-of-log-books- wiki!

Here is the solution for that:-
1)Initially we can get the images of fingerprints using some fingerprint scanner like R307 along with aurdino.
2)For reading the fingerprint images, one can use "Adafruit fingerprint library" which has a lot number of functions to read the image from scanner, to convert that to template etc. (one has to clearly understand the programmes got with the package, to use them efficiently.)
3)Using the getimage() function present in the programme called Register fingerprint, in Adafruit package one can get the image of fingerprint to the r30x module.
4)After that using python programming one can communicate to the arduino board, in tern with the fingerprint module.(Arduino+Python).
5)From that we can get the image of the fingerprint from the R30x module to arduino, then to python programme and finally from python programme to local storage/Cloud/Sql Data base etc..
6)Here I will explain the process step by step.
# CONNECTING ARDUINO AND ADAFRUIT FINGERPRINT MODULE(R30x series only).# 

![https://drive.google.com/open?id=1rXy2CvySgljvkuXYwFFNK9G5UyTRUO06](https://drive.google.com/open?id=1rXy2CvySgljvkuXYwFFNK9G5UyTRUO06)

R30x pin diagram:

![https://drive.google.com/open?id=18H4IMCvlUpzvzFFYwWcWVzCEbnvOIIu3](https://drive.google.com/open?id=18H4IMCvlUpzvzFFYwWcWVzCEbnvOIIu3)

## Adafruit Fingerprint library:

