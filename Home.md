Welcome to the Music_Maker_Final_Project wiki!

# What is the Music Maker?
The Music Maker is an embedded system that allows the user to create music in different ways. This includes using sensory input to playback prerecorded songs, or tilting a gyroscope to play individual notes. This device allows the user to explore digitally created music and offers a unique, hand-operated tilt input to control the music produced by the Music Maker. In addition, the device is fully customizable, leaving room to use different sensors and to embed different songs and tempos.
# What does the Music Maker do?
The Music maker has two main functions. The first is to use a buzzer to play music that varies with a tilt. The GY-80 module includes a three-axis gyroscope that is used to detect tilt in the X-axis. The value of this tilt then correlates with the frequency being played. This function actually consists of two separate modes. In the pitch mode, the gyroscope shifts between discrete musical notes that are in the Western musical scale. This is in contrast to the second mode where the gyroscope varies continuously between pitches by playing every integer frequency in between. 

The second function of the Music Maker is for using sensory input to play songs. Three sensors are used. The first is a photo resistor to detect changes in light intensity. The second is a thermistor to detect changes in temperature. The third is 38 kHz infrared (IR) sensor. These sensors activate the following songs:  
* Lights go out - Halloween Theme song
* Temperature rises - Hot Cross Buns
* Remote control signal - Crazy Train 

# How does the Music Maker work?
The GY-80 module communicates with the Arduino Uno board using I2C Serial Protocol. The chip includes an accelerometer, magnetometer, thermometer, and barometer, but readings were only taken from the gyroscope for this project. When the device is first turned on, the gyroscope calibrates by reading in values from the module sitting on a flat surface. These initial values are used throughout the rest of the program to determine the tilt of the gyroscope. If the difference between the initial value and the current measured value is large enough, the pitch of frequency would change. 

The photo resistor is wired between ground and 3.3 volts in series with a 1k Ohm resistor. There is also a connection  between analog pin 0 and the connection between the photo resistor and resistor. This allows the analog pin to read the voltage drop over the photo resistor. As the light hitting the photo resistor diminishes from the lights going out, the resistance and therefore the voltage drop increases. The pin reads in an analog value from 0 to 1023 corresponding to 0 to 3.3 volts. When the Arduino detects a value above 550, the “Halloween Theme song” iss played.

Input from the the thermistor is similarity used to control a different song. The thermistor is connected in series to two 10 Ohm resistors from ground to 3.3 volts and fed to analog pin 1. Smaller resistors were used because of the thermistor's lower resistance than that of the photo resistor. At startup, an initial value is read from the thermistor. As the temperature rises, the resistance drops and the measured voltage drop increases. This new value is compared to the initial value, and begins “Hot Cross Buns” when the difference is greater than 20. 

The last sensor used is the 38 kHz IR receiver. The device is digital and only responds to IR waves at a 38 kHz frequency. All other frequencies are ignored, a trait that allows background IR noise to be filtered. When a TV remote button is pressed and released a signal, the IR receiver goes from a value of 1 to 0, signaling the beginning of “Crazy Train”.

# What is in the Music Maker?
