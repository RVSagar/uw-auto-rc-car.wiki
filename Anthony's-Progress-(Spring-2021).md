I worked mainly on the NVIDIA Jetson Nano Developer kit. 
* Managed to install ROS on the Nano using a set of tutorials 
* Arduino was able to communicate messages to Jetson Nano via Chatter

Tutorials can be found here: 
This person shows a comprehensive guide on how to setup ROS serial and melodic to communicate between a Jetson Nano and Arduino servo motor
Starting at Lesson 17 to Lesson 21, he shows how to setup the Jetson Nano
https://www.youtube.com/watch?v=P0bzjgTlehY&list=PL3E6XmqhhLBG_6JPp-tASnEgYH2VhuDAS&index=18

Although, there were some issues along the way because the Arduino IDE was installed differently for me. 
When following the above set of tutorials, the Arduino command in the Terminal doesn't work meaning that it is not installed properly. 
To fix this simply follow this tutorial and install the Arduino IDE in correct folder:
https://www.youtube.com/watch?v=sOpPAraBmPk

After doing this, go back to the set of tutorials above and continue following along. If done correctly you will be able to install the ROS library in the Arduino IDE and can use Chatter. 
