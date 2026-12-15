The first issue was that only one set of the LEDs turned on in the final project.

Turns out the issue was because we connected all of the variable resistor pins to the board.
Last time we connected the two back pins together
<img width="197" height="237" alt="image" src="https://github.com/user-attachments/assets/550a7f24-bc20-42c1-9ca0-6f244982d805" />

Because the two back pins provided different resistance and they work to form different resistors with the front pin, when you connect both of the pins it cancels it out resulting in a resistance of 0.
<img width="960" height="1280" alt="WhatsApp Image 2026-12-15 at 11 45 50" src="https://github.com/user-attachments/assets/9655be41-8e42-4867-b277-fa093179bbb8" />

