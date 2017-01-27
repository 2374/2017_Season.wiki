ALL NUMBERS HERE ARE PLACEHOLDERS

####Auto Commands (for left/right approaches)    
    DriveToPoint(p)  
    TurnToDegree(d)  
    Execute following loop until we are within i inches of target:  
        CorrectForAngle() [to be written]  
        DriveToPoint(drive forwards x inches)  
    CenterBelt() [this command will need to be changed if camera is off-center]  
    DriveStraightWithVision()  
    If(!pressurePlateIsActive()) [to be written]  
        DriveToPoint(drive backwards a couple inches)  
        MoveBeltToPoint(an inch or so)  
        DriveToPoint(driveforwards a couple inches)  
        If(!pressurePlateIsActive()) repeat above 3 lines  
        Else  
             OpenGrabber() [this command may need to changed due to mechanical issues]  
    DriveToPoint(p2) [drive backwards a couple feet]  
    TurnToDegree(0) [turn back to our initial angle]  
    DriveToPoint(p3) [drive to end of the field]  
    CloseGrabber()  
    MoveBeltToPoint(0) [recenter the belt]  


####Center Position  
    Use camera to determine angle to target  
    If right area is larger than left area  
        Use PID loop to activate right drivetrain until the right and left areas are equal  
    If left area is larger than right area  
        Use PID loop to activate left drivetrain until the right and left areas are equal  
    When left and right areas are equal  
        Use camera to determine horizontal distance from gear (the center of the image) to peg (the target center)  
            If gear is to the left of the peg (distance is negative)  
                Set belt motor to quarter power until distance is 0  
            If gear is to the right of the peg (distance is positive)
                Set belt motor to -quarter power until distance is 0
            When horizontal distance between gear and peg is 0  
                Use camera to determine distance from robot to target  
                Use PID loop to activate left and right drivetrain until the distance is 0
                    If pressure plate is activated    
                        Use open grabber command to release gear
                    If pressure plate is inactive  
                        Set left and right drivetrain to -0.5 for 2 inches  
                        Set belt motor to quarter power for 1 inch  
                        Set left and right drivetrain to 0.5 for 2 inches  
                        If pressure plate inactive repeat above 3 lines else move on to next line
                Center belt  
                Set right and left drivetrain to -1 for 2 feet (use encoder counts to measure distance)  
                Use PID loop to activate left drivetrain until robot has turned 90 degrees (-90 degrees for red team)  
                Set right and left drivetrain to 1 for 6 feet  
                Use PID loop to activate right drivetrain until robot has turned -90 degrees (90 degrees for red team)  
                Set right and left drivetrain to 1 (drive to the end of the field).

####Right
    Drive forwards x feet.
    Turn -60 degrees.
    If right area is larger than left area
        Use PID loop to activate right drivetrain until the right and left areas are equal
    If left area is larger than right area
        Use PID loop to activate left drivetrain until the right and left areas are equal
    When left and right areas are equal
        Use camera to determine horizontal distance from gear (the center of the image) to peg (the target center)
            If gear is to the left of the peg (distance is negative)  
                Set belt motor to quarter power until distance is 0  
            If gear is to the right of the peg (distance is positive)
                Set belt motor to -quarter power until distance is 0
            When horizontal distance between gear and peg is 0  
                Use camera to determine distance from robot to target  
                    Check angle and make the left and right areas equal
                    Drive forwards six inches
                        Repeat above two lines until the distance from robot to target is 0
                    If pressure plate is activated    
                        Use open grabber command to release gear
                    If pressure plate is inactive  
                        Set left and right drivetrain to -0.5 for 2 inches  
                        Set belt motor to quarter power for 1 inch  
                        Set left and right drivetrain to 0.5 for 2 inches  
                        If pressure plate inactive repeat above 3 lines else move on to next line
        Center belt  
        Set left and right drivetrain to -1 for 3 feet
        Move back to zero degrees
        Set left and right drivetrain to 1 (drive to the end of the field).


####Left
    Drive forwards x feet.
    Turn 60 degrees.
    If right area is larger than left area
        Use PID loop to activate right drivetrain until the right and left areas are equal
    If left area is larger than right area
        Use PID loop to activate left drivetrain until the right and left areas are equal
    When left and right areas are equal
        Use camera to determine horizontal distance from gear (the center of the image) to peg (the target center)
            If gear is to the left of the peg (distance is negative)  
                Set belt motor to quarter power until distance is 0  
            If gear is to the right of the peg (distance is positive)
                Set belt motor to -quarter power until distance is 0
            When horizontal distance between gear and peg is 0  
                Use camera to determine distance from robot to target  
                    Check angle and make the left and right areas equal
                    Drive forwards six inches
                        Repeat above two lines until the distance from robot to target is 0
                    If pressure plate is activated    
                        Use open grabber command to release gear
                    If pressure plate is inactive  
                        Set left and right drivetrain to -0.5 for 2 inches  
                        Set belt motor to quarter power for 1 inch  
                        Set left and right drivetrain to 0.5 for 2 inches  
                        If pressure plate inactive repeat above 3 lines else move on to next line
        Center belt  
        Set left and right drivetrain to -1 for 3 feet
        Move back to zero degrees
        Set left and right drivetrain to 1 (drive to the end of the field).