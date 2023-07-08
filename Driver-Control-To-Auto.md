Driver Control To Auto
Developed By Blaziumm in Python
Most people use PID Controllers and Measurements to Construct their Autonomous this can be tedious and annoying, however, with the edition of console added by the VEXIQ Gen 2 Brains, we can now store inputs for later use.

Steps

Removed
Set a forever loop with these commands,
print Y to console

print brain timer in MSEC to console

print "," to console

print right motor velocity to console

print "," to console

print left motor velocity to console

Complete a 1 minute driver run WHILE CONTROLLER IS CONNECTED TO PROGRAMMING DEVICE AND CONSOLE IS UP, make sure to turn it off at one minute, or set it to a 1 minute run, or you could use the built in "Run for One Minute"

Save the Console data by copying it and pasting it into a txt file named data.txt In the same directory as the python script

Create a file named code.txt

Run the script

Copy our code converter for a cleaner code - https://github.com/Blaziumm/VexIQSlapshotAuto/blob/main/Code%20to%20download/Converter.py

Paste the function in your Python Auto

Copy and paste code from code.txt into your main function

Enjoy!

Made by Blaziumm from Team 21037A. All rights reserved