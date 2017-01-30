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

Pi:
It can only boot properly when the camera is unplug. Find a solution where it can do a hard reboot (a cycle of power and not a reboot from console). (Try temporarily removing the startup.sh script. If that doesn't work and no other solutions can be found, decide if rebuilding the OS is necessary.)

Find how to copy the Pi's microSD card and paste it to the second microSD card. Check to see if the second one boots properly.

Get out the laptop that runs Ubuntu and install opencv, Python, and v4l2-ctl.

See if the camera calibrated to the laptop gets same outputs as the Pi.