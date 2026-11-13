# TeleOp Code
## Types of OpModes
### Linear OpModes
Linear OpModes are written in a linear sequence and are oftentimes more simple and easier for beginners to learn. Our example of a Linear OpMode is called "Linear_Driver_State" and can be found in the TeleOp folder.
### Standard (Iterative) OpModes
Iterative OpModes are more complicated than Linear OpModes, but are more similar to autonomous programs. Iterative OpModes are written using "init()" "start()" and "loop()" voids, which define what happens at each state of the code. init() runs upon pressing the initialize button on the driver hub, but before pressing the start button; start() runs after the start button is pressed; and loop() runs while the program is running and contains the bulk of the OpMode's code. Our primary Driver_State program ("Pedro_Driver_State") is written using this method and will be used for the rest of this page.
### Imported Libraries
Imported Libraries allow us to use functions from outside libraries. In our primary OpMode, we import the following libraries: \
`package org.firstinspires.ftc.teamcode.teleop;` \
`import com.pedropathing.follower.Follower;` \
`import com.pedropathing.follower.ManualDrive;` \
`import com.qualcomm.robotcore.eventloop.opmode.TeleOp;` \
`import com.qualcomm.robotcore.eventloop.opmode.OpMode;` \
`import com.qualcomm.robotcore.hardware.DcMotor;` \
`import com.qualcomm.robotcore.hardware.DcMotorEx;` \
`import com.pedropathing.follower.Follower;` \
`import org.firstinspires.ftc.teamcode.pedro.Constants;`

`@TeleOp(name = "Pedro TeleOp") // declares our teleop program's name and that its teleop, not auto`

### Motor Declarations, Hardware Mappings, Constants, and Telemetry
In order for our bot to recognize the motors that we use to move, shoot, and intake game elements, we have first declare them as private variables. This can be done like so: \
`public class Pedro_Driver_State extends OpMode {` \
`    // Declares motors` \
`    private DcMotor bottomRight; //Right Rear Actual , port0` \
`    private DcMotor topRight; //Right Front Actual, port1` \
`    private DcMotor topLeft; //Left Front Actual, port2` \
`    private DcMotor bottomLeft; //Left Rear Actual, port3` \
`    private DcMotorEx motor5; // intake` \
`    private Follower follower; // declares our pedropathing follower` \
*Note: in our code, you will see that we often type `//[message]`. This is how you use comments in Java and are useful for explaining what different lines do.*

Next, we will declare our hardware maps. Hardware mappings are what tell our code what we have named the motor inside the driver hub, and how we will refer to it within our program. The anatomy of a hardware map is as follows: \
`motor = hardwareMap.get(DcMotor.class, "motor_new_name");` \
The `motor` at the beginning of the code needs to match what the motor is named in your driver hub. The name at the end in parenthesis can be whatever you want, however we recommend keeping it the exact same as the original name to keep your code readable.

Here're the motors we declare in our OpMode:\
`   @Override` \
`    public void init() { // Runs when bot is initialized` \
`        // Hardware maps` \
`        bottomRight = hardwareMap.get(DcMotor.class, "bottomRight");` \
`        topRight = hardwareMap.get(DcMotor.class, "topRight");` \
`        topLeft = hardwareMap.get(DcMotor.class, "topLeft");` \
`        bottomLeft = hardwareMap.get(DcMotor.class, "bottomLeft");` \
`        motor5 = hardwareMap.get(DcMotorEx.class, "motor5");` \
`        follower = Constants.create(hardwareMap);`

Next, we declare our motor directions, which are self-explanatory: \
`        // set wheel directions` \
`        bottomRight.setDirection(DcMotor.Direction.REVERSE); //Right Rear Actual` \
`        topRight.setDirection(DcMotor.Direction.REVERSE); //Right Front Actual //reverse to forward` \
`        topLeft.setDirection(DcMotor.Direction.FORWARD); //Left Front Actual` \
`        bottomLeft.setDirection(DcMotor.Direction.FORWARD); //Left Rear Actual //was forward before motor change`

Then, we add our telemetry: \
`        // Wait for the DS start button to be touched.` \
`        telemetry.addData("DS preview on/off", "3 dots, Camera Stream");` \
`        telemetry.addData(">", "Touch START to start OpMode");` \
`        telemetry.update();` \
`                           ` \
`        telemetry.addData("Status", "Initialized");` \
`        telemetry.update();` \
`    }`

### start() code
This is what runs upon pressing the start button. The code will move on from this to the loop() void after running. \
`    @Override` \
`    public void start() { // Runs when start button is pressed` \
`        follower.startTeleop();` \
`    }`

### loop() code
This is the bulk of our OpMode. First, we declare the double `speed`, which allows the driver to slow the when the left bumper is pressed. The `driveOrHold` program directly afterwards is borrowed from PedroPathing's wiki and allows the robot to stay put even when shoved by other bots. \
`    @Override` \
`    public void loop() { // Runs for the majority of program` \
`        boolean rb = gamepad1.left_bumper;` \
`        double speed = rb ? 0.6 : 1.0;` \
`        // will make robot hold its place when joysticks are let off of. useful when shooting` \
`        ManualDrive.driveOrHold(` \
`                follower,` \
`                -gamepad1.left_stick_y * speed,` \
`                gamepad1.left_stick_x * speed,` \
`                gamepad1.right_stick_x * speed` \
`        );`

Next, we add our intake code. Right now, the power is at 100 as a test. **You will need to tune this value based on your specific bot.** Alternatively, velocity can be used instead of power. However, we have not found velocity to be as useful for intakes as it is for shooters. Velocity is beyond the scope of this tutorial, but you can easily find material on it online. \
`        if (gamepad1.right_trigger > .1) {` \
`            motor5.setPower(100);` \
`        } else {` \
`            motor5.setPower(0);` \
`        }` 

Finally, we add our last telemetry and our very basic TeleOp program is finished: \
`        telemetry.addData("X", follower.getPose().getX());` \
`        telemetry.addData("Y", follower.getPose().getY());` \
`        telemetry.addData("Heading", follower.getPose().getHeading());` \
`        telemetry.addData("Status", "Running");` \
`        telemetry.update();` \
`                          ` \
`        follower.update();` \
`    }` \
`}`
