# TeleOp Code
## Types of OpModes
### Linear OpModes
Linear OpModes are written in a linear sequence and are oftentimes more simple and easier for beginners to learn. Our example of a Linear OpMode is called "Linear_Driver_State" and can be found in the TeleOp folder.
### Standard (Iterative) OpModes
Iterative OpModes are more complicated than Linear OpModes, but are more similar to autonomous programs. Iterative OpModes are written using "init()" "start()" and "loop()" voids, which define what happens at each state of the code. init() runs upon pressing the initialize button on the driver hub, but before pressing the start button; start() runs after the start button is pressed; and loop() runs while the program is running and contains the bulk of the OpMode's code. Our primary Driver_State program ("Pedro_Driver_State") is written using this method and will be used for the rest of this page.
### Imported Libraries
Imported Libraries allow us to use functions from outside libraries. In our primary OpMode, we import the following libraries:
`package org.firstinspires.ftc.teamcode.teleop;

import com.pedropathing.follower.Follower;
import com.pedropathing.follower.ManualDrive;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorEx;

import com.pedropathing.follower.Follower;

import org.firstinspires.ftc.teamcode.pedro.Constants;
@TeleOp(name = "Pedro TeleOp")`