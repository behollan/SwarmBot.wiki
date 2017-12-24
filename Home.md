Welcome to the SwarmBot wiki! Everything documentation-wise related to this project will be here. 

![Bee Man](https://wingsoverscotland.com/wp-content/uploads/2013/07/wasps-460x307.jpg)

***

# Important Pages
[Build Instructions](Build-Instructions)

[Usage Instructioins](Usage)

# About this project
This project was completed as part of an independent study at the [Colorado School of Mines](https://www.mines.edu) by Josh McNeely and Ben Holland. In this project, we demonstrate data transmission using solar panels, a projector, and small mobile robots. An overhead camera monitors robot position and projects a white or black square on the solar panel location to indicate a binary 1 or 0. The robot then computes a checksum and illuminates an RGB LED indicating the received message. More information about message structure can be seen below. 

# Message Structure

Each packet is comprised of 2 header start bits, 8 data bits, 1 parity bit, and a final ACK pit. In the idle state, the square being projected onto the bot's panel is dark, indicating a 0.  To begin communication, the projector writes a light square followed by a dark square, indicating a "10".  The bot detects the initial 1 and waits 1 period to ensure the following reading is 0.  

Upon reception of a "10", the bot then reads an additional 9 data bits.  The first 8 comprise the data and the final bit is the parity bit. The bot then computes the parity of the first 8 bits received.  This computed parity is compared with the received parity bit to check message integrity. The parity bit can fail in the case of burst errors,  so even if the parity check is successful an additional layer of error checking in the form of the "color checksum" described above is used to minimize corrupt transmissions.

Once the color checksum is written, the bot begins waiting for an ACK bit while the overhead camera on the base station reads the updated value of the LED.  The base station performs the same color mapping on the transmitted message and compares this to the color detected on the bot's LED.  If the colors match, the computer sends a single ACK bit indicating the robot is clear to perform its action.  This ensures that if a corrupted message is received and a parity check is successful it will fail to cause erratic behavior in the bot because it will not pass the color checksum.  
