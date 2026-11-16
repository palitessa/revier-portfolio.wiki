Task:
Automate the collector's routine game cycle in SAMP (Arizona RP) with integration into the CEF interface and the creation of a clean dashboard management.

What is implemented:
• Reverse engineering of CEF packages (ID 220) with Huffman decompression for instant skipping of the mini-game of bill layout.
• Autonomous character cycle: exiting the car, picking up a bag in the trunk, refilling the ATM, and getting behind the wheel without animation jerks.
• Automatic placement of a GPS marker on the next ATM via direct interaction with the GTA SA radar memory.
• Interactive dashboard on mimgui: live earnings statistics, anti‑cheat delay settings, and 1‑click quick action buttons.

Stack: Lua, SAMP / MoonLoader / mimgui / RakNet / FFI.
<img width="528" height="464" alt="image" src="https://github.com/user-attachments/assets/9df9caee-79b9-4754-95c2-87ae8d87c55b" />
