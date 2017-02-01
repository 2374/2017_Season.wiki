CenterBelt - account for camera offset

Test PID and adjust method accordingly

See if magnetic encoders can be connected w/o CAN

See if the 4 corner of the target is really necessary because the height stays a constant

Drivetrain:
Make sure mechanicalSee if the magnetic encoders can be connected without CAN

See if the four corner of the target is really necessary because the height always stays a constant.

Drivetrain:
Make sure mechanical is getting the peg with vision targets built.

Find the constant to convert encoder counts to inches.

Test to see if the gyro works properly. If it doesn't, do a hard calibration.

Calibrate the turn and drive PID loops.

Find out where the camera is gonna be mounted and change code accordingly (see if the peg is blocking the targets)

Test the center belt method.

Test the turn to parallel method. If the peg is somewhat blocking a target, see if we can use half of the blocked target.

Prevent wheel slipping. Try a method to control acceleration. Can we use the talon ramp rate?

Code:
Make sure code using vision knows what to do when a not desired input is given (-1 or max integer is returned when the vision doesn't see both targets).

See if we can adjust vision code to work if peg is breaking a target in half.

Pi:Get out the laptop that runs Ubuntu and install opencv, Python, and v4l2-ctl.

See if the camera calibrated to the laptop gets same outputs as the Pi.