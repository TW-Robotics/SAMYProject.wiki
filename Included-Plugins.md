# UR5-Plugin
The UR5-Plugin supports following CRCL commands:
- Message
- MoveTo
- Dwell
- GetStatus (writes the current pose to an information source)
- SetEndeffector
- SetTransSpeed
- SetTransAccel
- StopMotion

## Rotations
The UR robots use axis with angle magnitude to represent rotations. To use the rotations from the UR5 controller they need to be converted into rotation matrices. This can be done with the help of this website: https://www.andre-gaschler.com/rotationconverter/ \
When reading a pose from the UR5 controller make sure that the `Feature` `Base` is selected.

![image](https://user-images.githubusercontent.com/77610858/180974709-4f8c7f8a-7864-4a22-94e8-b39236e60bfc.png)
