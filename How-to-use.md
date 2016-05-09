There are 3 possible commands to give to the copter:

1. All Clear Command - This command causes the copter to continue flying in the air to complete it's objective. It is represented with a green LED on the receiving Arduino board. The DC motor would be spinning at top velocity.

2. Land Command - This command causes the copter to initiate landing procedure. The copter would run the "land" code, landing the copter as safely as possible. This command is represented by a yellow LED on the receiving board, and the DC motor would be spinning at a slower speed.

3. Killswitch Command - This command causes the quad copter to turn off completely, causing it to crash immediately to the ground. This command is represented by a blinking red LED, and the DC motor turns completely off.