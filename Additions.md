### Equipment

In this project, an LED will either light up or turn off due to the command given from the remote control. For this project, one will need:

2 Arduino UNO boards  
2 NRF24L01 Transceivers with attachment wires  
3 LEDS (Red, Yellow, Green)  
2 10uF Tantalum Capacitor  
2 0.1uF Capacitor  
3 10kOhm Resistor  
3 button/switch  
1 MOSFET Transistor  
1 9-Volt battery  
1 DC Motor  
1 Diode  

Soldering iron and solder

### Resources

When creating the code for this project, I found a website that help guide me through the process of creating a transmitter/receiver using Arduino Unos (see link below). Even though the website did prove useful, I had to make major enhancements to accomplish my project's criteria. The initial code had the transmitter transmit a signal only when the button/switch had been activated. Otherwise, the transmitter would send no command. The receiver would turn on the LED if the button/switch was activated, and indicate "No radio available" if it wasn't. Although it seemed that the majority of what I had wanted for my project appeared to be given, it couldn't work as a quad copter kill-switch. The initial code failed to mention how to make sure that the transmitter was still detected by the receiver. In order to do that, I had to add a new signal to the transmitter. As for giving commands to the copter, I implemented a boolean value that changed whenever the button/switch of the transmitter was activated. Now the transmitter would always be transmitting a signal to the receiver. When creating the receiver code, I had to create new conditions to detect 4 possible signals: "All Clear", "Activate Emergency Protocol", "Activate Landing Procedure", and "No Signal Detected". Once all of that was completed, I had to add delays to the transmitter code, and then experiment with the values of the delay values, so that the signal wasn't changing as the switch was activated. Finally, after countless experiments, I had created a system that maintained a steady signal, while being able to change signals, and presenting the proper message for them.

Thank you for trying out this program. If there are any issues/concerns, please contact me, and I will respond as quickly as I can. Have fun using/enhancing this code!

Special thanks to Mr. Peterson of Miami University, for assisting me with acquiring the capacitors I needed to complete this project, to Dr. Rajasekhar of Miami University for guiding me and helping me come up with this project, and to www.instructables.com for helping me set-up my circuits, and guiding me through the basic coding process to create the final product, and to Dr. Leonard, for assisting me in critiquing my design from time to time, making the final product a fully functional system. 

** Note : [Link ](https://github.com/irizaram/original-code)to the original code from instructables.com