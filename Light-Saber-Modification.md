##Introduction
I purchased a $4.00 light saber which originally lit up and made a noise, and made a sound effect if it was hit against something hard. I modified the sound by replacing the clash sensor in it with my accelerometer. This allowed the sword to make noises when in was swung through help of the arduino. Additionally the noises it makes I changed over to my own sound effects. Finally, to add a simple cool feature to the sword, I added a dimmer switch to allow from dimmer of the 'blade' light. 

![alt tag](https://github.com/sulliv35/ECE387FinalLightSaberMod/blob/master/Images/allComponentsWiredandHidden.jpg)
(completed project)


##How It Works
The main component of the light saber is the accelerometer and speaker. When the sword is swung, either up, down, left, or right, the device will make a different sound effect. I used the speaker that came with the device and rewired it to connect to my arduino to produce the sound. In order to determine which direction the sword was swung based off the acceleration values first required a lot of sampling. Everything would be hooked up and the sword would be swung multiple times in a direction and based off the change in values you could determine the thresholds to be set. These thresholds are the limits of acceleration in certain directions, if passed, will tell the program it should play a sound effect. For example, an increase in acceleration in the y-axis and a decrease in the z-axis past a certain point meant the sword was swung upward. These threshold were found an recorded for all four directions then added to if statements for playing the sounds. A schematic of this section and a picture of the accelerometer connected below:

![alt tag](https://github.com/sulliv35/ECE387FinalLightSaberMod/blob/master/Images/LightSaberModAccelScehmatic.png)
(Speaker and Accelerometer Schematic)

![alt tag](https://github.com/sulliv35/ECE387FinalLightSaberMod/blob/master/Images/accelerometerWired.jpg)
(Accelerometer Wiring)

The sounds themselves were created through help of the pitches file provided through arduino. I created four different sound effects as shown here:
`int melodyUp[] = {NOTE_C5, NOTE_D5, NOTE_E5, NOTE_F5, NOTE_G5};
int melodyDown[] = {NOTE_G5, NOTE_F5, NOTE_E5, NOTE_D5, NOTE_C5};
int melodyRight[] = {NOTE_C6, NOTE_C6, NOTE_C6, NOTE_C6, NOTE_C6};
int melodyLeft[] = {NOTE_C4, NOTE_C4, NOTE_C4, NOTE_C4, NOTE_C4}; `
These sound effect consisted of a tone the increased, a tone that decreased, a high pitch tone, and a low pitch tone. I chose to make the sounds as distinct as possible to make it clear that the light saber was playing the correct tone for the direction it was swung. Through use of the tone function I was able to specify the pitch and duration of the note. In order to play the full sound effect a loop was created to loop through and play each note. Each note was played the same duration of an 8th note. Finally, it was important to put stop the device from playing briefly between each note so that each note stood out.

The smaller modification made was to the brightness of the lights. The lights were allowed to be dimmed through use of a potentiometer. A potentiometer is a variable  resistor that has a knob in order to allow for easy adjustment. By hooking this up in series with the lights and the ground I was able to quickly give the device the dimming functionality. In order to attached the potentiometer the wire in the device had to be cut and the ends of that wire stripped and sottered. The wire comming from the lights was sottered the center pin of the potentiometer and the wire connected to ground was connected to the left pin.

Below shows everything wired and uncovered so you can see how each component is connected.

![alt tag](https://github.com/sulliv35/ECE387FinalLightSaberMod/blob/master/Images/allComponentWired.jpg)
 


##Added Value

##Issues

##Conclusion

<a href="https://www.youtube.com/watch?v=FcAHiB_m230&feature=youtu.be
" target="_blank"><img src="http://img.youtube.com/vi/FcAHiB_m230/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
