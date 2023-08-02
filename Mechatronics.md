## CAD and Fabrication

This section provides a comprehensive overview of TRACEPaw's mechanical components, detailing the assembly process and maintenance guidelines to recreate the paw easily. TRACEPaw's paw comprises three primary components: the Electronic housing, Aluminum frames(s), and the soft silicone sole. In order to attach the paw to the legged robot, a shank and shank adapter are also included. Please find the CAD files for each of the individual components [here](https://github.com/ntnu-arl/trace_paw/tree/main/CAD/TRACEPaw_components). For securing the two aluminum parts, M2X5mm screws are utilized, while M5X20mm screws are employed to fasten the aluminum frame, electronic housing, and shank adapter together. Lastly, the shank adapter, along with the assembled paw, is fastened to the shank using M4X10mm screws, as shown in the [assembly file](https://github.com/ntnu-arl/trace_paw/tree/main/CAD/assembly).

The silicone sole is created through a vacuum casting process using [Smooth On's Dragon Silicone of shore hardness 10A](https://www.smooth-on.com/products/dragon-skin-10-medium/?wtime=%7Bseek_to_second_number%7D). The necessary molds for the molding process are provided in the repository [here](https://github.com/ntnu-arl/trace_paw/tree/main/CAD/end-effector_molds). As an alternative to 3D printing the molds with PLA, they can also be manufactured with POM for a superior finish. Inside the silicone sole, the patterned holes made by the molds are filled with silicone-based ink to create contrast. Alternatively, a dark-colored silicone sealant can serve the same purpose effectively. 

It's worth noting that all parts, except for the silicone sole, are precision-manufactured using 4-axis CNC with aluminum. Additionally, for calibration purposes, an [aruco adapter](https://github.com/ntnu-arl/trace_paw/blob/main/CAD/TRACEPaw_components/aruco_adapter.STL) is incorporated, enabling the attachment of an aruco marker to estimate the paw's orientation. This 3D-printed adapter is positioned between the shank adapter and electronic housing to serve its purpose effectively.

## Electronics
At the heart of the electronics is the [Arduino Nicla Vision](https://store.arduino.cc/products/nicla-vision), a powerful board that seamlessly integrates the STM microcontroller, camera sensor, and microphone onto a single compact unit. The electronics housing conveniently accommodates this board, along with two 5mm LEDs positioned at opposite corners and connected in parallel to a power supply.



