# AdvantageKit Swerve Drive: Student Lessons

## Overview

This lesson series introduces the implementation, configuration, operation, and maintenance of an FRC swerve drivetrain using **WPILib, CTRE Phoenix 6, and AdvantageKit**.

The goal is to understand how a modern swerve drivetrain works, how its software is organized, and how we use AdvantageKit to monitor, diagnose, and improve robot performance.

We will begin with the official AdvantageKit TalonFX(S) Swerve Template. Rather than writing a complete drivetrain from scratch, you will study an existing working implementation and learn how its individual components interact.

Throughout these lessons, you will explore:

- Swerve drivetrain fundamentals.
- AdvantageKit architecture.
- Hardware abstraction using IO interfaces.
- Swerve module control.
- Swerve kinematics.
- Gyroscope integration.
- Odometry and pose estimation.
- AdvantageKit logging and telemetry.
- Simulation and deterministic replay.
- Drivetrain calibration and characterization.
- Autonomous integration.

You will also complete practical assignments that require you to navigate the source code, interpret telemetry, and explain how the drivetrain operates.

## Learning Objectives

By completing this lesson series, you should be able to:

1. Explain how a swerve drivetrain operates.
2. Identify the hardware components of an individual swerve module.
3. Explain the architecture of the AdvantageKit swerve template.
4. Understand the responsibilities of the `Drive`, `Module`, and IO classes.
5. Explain how hardware inputs and outputs are separated from mechanism logic.
6. Understand how swerve kinematics converts chassis movement into individual wheel commands.
7. Explain the purpose of a gyroscope and absolute encoders.
8. Understand how odometry estimates the robot's position on the field.
9. Use AdvantageScope to inspect drivetrain telemetry.
10. Understand simulation and deterministic replay.
11. Explain the purpose of drivetrain characterization and tuning.
12. Identify how vision measurements can improve robot localization.

---

# Lesson 1: Getting Started with AdvantageKit Swerve

## Objective

Set up the official AdvantageKit swerve project and become familiar with its configuration process.

Before studying the implementation, you need to understand how the template is generated, configured, and deployed.

## 1.1 What is AdvantageKit?

AdvantageKit is a logging and replay framework designed for FRC robot software.

It provides a structured way to:

- Record sensor measurements.
- Record robot outputs.
- Monitor robot behavior.
- Replay recorded robot inputs.
- Simulate robot behavior.
- Diagnose problems after a practice session or competition.

AdvantageKit is particularly useful for complex mechanisms such as swerve drivetrains because there are many independently controlled devices that must work together.

For example, a four-module swerve drivetrain may contain:

- Four drive motors.
- Four steering motors.
- Four absolute encoders.
- One gyroscope.

That is thirteen devices providing information or receiving commands. AdvantageKit allows us to organize and inspect the data from all of them.

## 1.2 Required Reading: Official AdvantageKit Documentation

Before proceeding, read the official setup documentation.

**Required resource:**

[AdvantageKit - TalonFX(S) Swerve Template](https://docs.advantagekit.org/getting-started/template-projects/talonfx-swerve-template/)

Read the entire documentation page, including:

1. Setup
2. Tuning
3. Customization

Do not skip the customization section. It explains how the template can be modified to support different hardware configurations.

The official documentation is the authority for template installation, configuration, and characterization procedures. This lesson supplements that documentation by explaining the concepts behind the implementation.

## 1.3 Understand the Hardware Requirements

The default TalonFX(S) implementation supports the following hardware:

| Component | Quantity | Purpose |
|---|---:|---|
| TalonFX drive motor | 4 | Controls wheel speed |
| TalonFX steering motor | 4 | Controls wheel angle |
| CANcoder | 4 | Measures absolute steering position |
| Pigeon 2 or NavX | 1 | Measures robot orientation |

An alternative implementation is available for TalonFXS controllers and CANdi-connected PWM encoders.

The template also supports alternative hardware implementations through its IO architecture.

### Assignment 1.1: Hardware Research

Answer the following questions:

1. What is the purpose of a drive motor?
2. What is the purpose of a steering motor?
3. Why does each module need an absolute encoder?
4. What is the purpose of the gyroscope?
5. Why does a swerve drivetrain require four independently controlled modules?
6. What is the difference between a relative encoder and an absolute encoder?

## 1.4 Set Up the Project

Follow the Setup section of the official AdvantageKit documentation.

You should become familiar with:

- Downloading the template.
- Opening the project in Visual Studio Code.
- Setting the team number.
- Installing Git.
- Generating `TunerConstants.java`.
- Configuring the drivetrain.
- Deploying the project.

There are two setup approaches described in the documentation:

**Swerve Project Generator**

Uses CTRE Tuner X to generate the drivetrain configuration. The generator is intended for swerve robots using exclusively CTRE hardware, including a Pigeon 2.

**Manual Configuration**

Allows you to configure the drivetrain constants directly in `TunerConstants.java`.

The method you use depends on the hardware installed on the robot.

## 1.5 Understand TunerConstants.java

Open:

`src/main/java/frc/robot/generated/TunerConstants.java`

This file contains important configuration values for the drivetrain.

You should identify the following:

| Constant | Description |
|---|---|
| `kDriveGearRatio` | Reduction between the drive motor and wheel |
| `kSteerGearRatio` | Reduction between the steering motor and module |
| `kWheelRadius` | Effective wheel radius |
| `kSpeedAt12Volts` | Estimated maximum robot speed |
| `kCANBus` | CAN bus used by drivetrain devices |
| `kPigeonId` | Gyroscope CAN ID |
| `k...DriveMotorId` | Drive motor CAN IDs |
| `k...SteerMotorId` | Steering motor CAN IDs |
| `k...EncoderId` | Absolute encoder CAN IDs |
| `k...XPos` | Module X position relative to robot center |
| `k...YPos` | Module Y position relative to robot center |
| `k...EncoderOffset` | Absolute encoder alignment offset |

These values are essential to correct drivetrain operation.

For example, an incorrect gear ratio can cause the software to calculate the wrong wheel speed or position. An incorrect encoder offset can cause the steering controller to believe the wheel is pointing in a different direction than it actually is.

### Assignment 1.2: Configuration Exploration

Open `TunerConstants.java` and identify:

1. The drive gear ratio.
2. The steering gear ratio.
3. The wheel radius.
4. The CAN bus configuration.
5. The four drive motor IDs.
6. The four steering motor IDs.
7. The four encoder IDs.
8. The four module locations.
9. The four encoder offsets.

Create a table documenting the values used by your robot.

**Deliverable:** Submit your configuration table and explain why each category of configuration is important.

## 1.6 Initial Hardware Verification

After configuring the project, follow the official documentation to deploy the robot code and connect AdvantageScope.

Before attempting to drive the robot, verify:

- All devices are communicating.
- No unexpected dashboard alerts are present.
- The Driver Station console has no configuration errors.
- Steering position measurements change in the correct direction.
- Drive position measurements change in the correct direction.
- Encoder offsets are correctly calibrated.

The official template uses specific procedures for verifying steering direction, drive direction, and encoder offsets.

Do not skip these procedures.

An incorrectly configured module can cause unpredictable robot movement.

### Assignment 1.3: Initial Verification

Explain how you would identify each of the following problems:

1. A steering motor is inverted.
2. A drive motor is inverted.
3. An encoder offset is incorrect.
4. A motor controller is not communicating.
5. The drive gear ratio is incorrect.

---

# Lesson 2: Understanding Swerve Drive

## Objective

Understand how a swerve drivetrain controls the direction and speed of each wheel to move the robot in any direction.

## 2.1 What Is Swerve Drive?

A swerve drivetrain is a type of holonomic drivetrain.

Unlike a traditional tank drivetrain, where the wheels primarily point in one direction, each swerve module can independently rotate and drive.

This allows the robot to:

- Drive forward.
- Drive backward.
- Strafe left.
- Strafe right.
- Rotate in place.
- Move diagonally.
- Combine translation and rotation simultaneously.


The drivetrain typically has four modules positioned at the corners of the robot.

Each module has two independent control functions:

1. Drive: Controls how fast the wheel rotates.
2. Steering: Controls which direction the wheel faces.

The drivetrain coordinates all four modules to produce the requested robot movement.

## 2.2 Understanding a Swerve Module

A swerve module consists of several mechanical and electrical components.


### Drive Motor

The drive motor rotates the wheel.

The motor is controlled using a velocity or other appropriate control request.

The drive motor determines how quickly the robot moves.

### Steering Motor

The steering motor rotates the module assembly.

This changes the direction in which the wheel applies force to the carpet.

The steering motor is generally controlled using a position request.

### Absolute Encoder

The absolute encoder measures the steering angle.

Unlike a relative encoder, an absolute encoder can report its position without requiring the mechanism to rotate through a homing procedure after every power cycle.

The absolute encoder is particularly important because the software needs to know the actual direction each wheel is facing.

### Drive Encoder

The drive motor's sensor measures wheel rotation and velocity.

This information is used for velocity control and odometry.

## 2.3 Understanding Module Placement

Each module has a position relative to the robot's center.

The template represents these positions using X and Y coordinates.

The standard robot coordinate convention is:

- Positive X: Forward.
- Positive Y: Left.
- Positive rotation: Counterclockwise.

For a typical rectangular robot:

| Module | X Position | Y Position |
|---|---|---|
| Front Left | Positive | Positive |
| Front Right | Positive | Negative |
| Back Left | Negative | Positive |
| Back Right | Negative | Negative |

The actual distances must be measured from the robot's center.

These measurements are important because the drivetrain uses them to calculate the correct wheel speeds and angles during rotation.

### Assignment 2.1: Module Understanding

Draw a swerve module and label:

- Drive motor.
- Steering motor.
- Drive encoder.
- Absolute encoder.
- Wheel.
- Steering direction.
- Drive direction.

Answer:

1. What happens if the drive motor runs but the steering motor does not?
2. What happens if the steering motor runs but the drive motor does not?
3. Why does each module need its own encoder?
4. Why must the module locations be measured accurately?
5. What happens if the front-left and front-right module locations are reversed?

## 2.4 Understanding Swerve Movement

Consider these examples:

**Forward movement**

All four wheels point forward and rotate at approximately the same speed.

**Strafing**

All four wheels point sideways and rotate at approximately the same speed.

**Rotation**

The wheels point tangentially around the robot's center, allowing the robot to rotate in place.

**Combined movement**

Each wheel receives a different speed and angle to produce simultaneous forward, sideways, and rotational movement.

### Assignment 2.2: Draw the Wheel Directions

Draw the four wheel directions for the following robot movements:

1. Drive forward.
2. Drive backward.
3. Strafe left.
4. Strafe right.
5. Rotate clockwise.
6. Rotate counterclockwise.

For each drawing, explain why the wheels need to point in those directions.

---

# Lesson 3: Understanding the AdvantageKit Software Architecture

## Objective

Understand how the template separates hardware access, module behavior, and drivetrain behavior.

This is one of the most important lessons in the series.

Our robot code should not directly mix motor controller configuration, sensor readings, drivetrain calculations, and driver controls into one large class.

Instead, we use a layered architecture.

## 3.1 Exploring the Project Structure

Open the AdvantageKit swerve project.

Explore the following source files:

| Class | Responsibility |
|---|---|
| `Drive.java` | Coordinates the complete drivetrain |
| `Module.java` | Represents an individual swerve module |
| `ModuleIO.java` | Defines the module hardware interface |
| `ModuleIOTalonFX.java` | Implements module hardware using TalonFX controllers |
| `ModuleIOTalonFXS.java` | Implements module hardware using TalonFXS controllers |
| `ModuleIOSim.java` | Simulates an individual module |
| `GyroIO.java` | Defines the gyro hardware interface |
| `GyroIOPigeon2.java` | Implements the gyro using a Pigeon 2 |
| `GyroIONavX.java` | Implements the gyro using a NavX |
| `RobotContainer.java` | Creates and connects robot components |
| `TunerConstants.java` | Stores generated drivetrain configuration |

Class names and file locations may vary slightly between template releases.

## 3.2 Understanding the Drive Class

`Drive.java` represents the complete swerve drivetrain.

It is responsible for coordinating the individual modules.

Its responsibilities generally include:

- Managing the four swerve modules.
- Receiving chassis movement requests.
- Converting chassis speeds into module states.
- Updating odometry.
- Maintaining the estimated robot pose.
- Integrating gyro measurements.
- Providing drivetrain telemetry.
- Supporting autonomous movement.

Think of the Drive class as the coordinator.

It should not need to know the details of how a particular motor controller communicates with the hardware.

That responsibility belongs in the IO implementation.

### Assignment 3.1

Open `Drive.java`.

Find the code responsible for:

1. Creating the four modules.
2. Updating module inputs.
3. Updating odometry.
4. Receiving chassis movement requests.
5. Converting chassis speeds into module states.
6. Sending desired states to the modules.
7. Logging drivetrain information.

For each item, record the method name and explain what it does.

## 3.3 Understanding the Module Class

`Module.java` represents one swerve module.

The Drive class contains four Module objects.

Each Module object is responsible for managing its own desired state and communicating with its IO implementation.

Its responsibilities generally include:

- Updating module sensor inputs.
- Managing the desired wheel speed.
- Managing the desired steering angle.
- Optimizing the module state.
- Controlling the drive and steering motors.
- Recording module telemetry.

The Module class should not need to know whether the physical hardware uses a TalonFX, TalonFXS, or simulated motor.

That distinction is handled by the IO interface.

### Assignment 3.2

Open `Module.java`.

Identify:

1. How the module receives its IO implementation.
2. How sensor inputs are updated.
3. How the desired steering angle is calculated or applied.
4. How the desired drive velocity is calculated or applied.
5. How the module records telemetry.

Explain how the Module class differs from the Drive class.

## 3.4 Understanding IO Interfaces

AdvantageKit uses IO interfaces to separate hardware-specific code from the rest of the robot program.

The module interface is called `ModuleIO`.

It defines the operations that a module implementation must support.

For example, a module IO interface may provide methods for:

- Updating sensor inputs.
- Setting drive motor voltage.
- Setting steering motor voltage.
- Setting drive velocity.
- Setting steering position.

The exact method signatures should be inspected in the template.

The important concept is that the Module class interacts with the interface rather than directly interacting with the motor controllers.

### Why Is This Important?

Imagine that we change our drive motor controller from a TalonFX to a Spark Flex.

Without an IO interface, we might need to change the drivetrain control logic throughout the project.

With an IO interface, we can create a new hardware implementation while keeping most of the drivetrain logic unchanged.

The architecture looks like this:

```text
             Drive.java
                 |
                 v
              Module
                 |
                 v
              ModuleIO
                 |
          +------+------+
          |             |
          v             v
    ModuleIOTalonFX  ModuleIOSim
          |
          v
     CTRE Hardware
```

The same concept applies to the gyroscope.

```text
             Drive.java
                 |
                 v
              GyroIO
                 |
          +------+------+
          |             |
          v             v
     GyroIOPigeon2   GyroIONavX
          |             |
          v             v
       Pigeon 2        NavX
```

## 3.5 Understanding Real and Simulated IO

The template provides different IO implementations.

### Real Hardware

The real IO implementation communicates with physical devices.

For example, `ModuleIOTalonFX`:

- Creates TalonFX objects.
- Configures motor controllers.
- Reads sensor signals.
- Sends control requests.
- Reports motor measurements.

### Simulation

The simulated implementation does not require physical motor controllers.

For example, `ModuleIOSim`:

- Simulates motor movement.
- Calculates simulated sensor measurements.
- Updates simulated module position.
- Provides inputs to the rest of the drivetrain code.

The rest of the drivetrain should interact with both implementations through the same interface.

This is the main benefit of the IO architecture.

### Assignment 3.3: IO Exploration

Open:

- `ModuleIO.java`
- `ModuleIOTalonFX.java`
- `ModuleIOSim.java`

Answer:

1. What methods are defined in the IO interface?
2. Which methods read sensor information?
3. Which methods control the motors?
4. How does the real implementation obtain sensor measurements?
5. How does the simulation implementation generate sensor measurements?
6. Why can the same Module class work with both implementations?

**Challenge:** Explain what would need to change if we wanted to add a new `ModuleIO` implementation for a different motor controller.

---

# Lesson 4: Understanding Swerve Kinematics

## Objective

Understand how the drivetrain converts a desired robot movement into four individual wheel commands.

## 4.1 What Is Kinematics?

Kinematics is the study of motion without considering the forces that cause it.

For a swerve drivetrain, kinematics allows us to calculate the required wheel speeds and steering angles based on the desired movement of the robot.

The driver does not need to calculate four independent wheel speeds.

Instead, the driver requests how the robot should move.

The drivetrain performs the necessary calculations.

## 4.2 Understanding ChassisSpeeds

`ChassisSpeeds` represents the desired velocity of the complete robot.

It describes three types of movement:

| Variable | Description | Unit |
|---|---|---|
| `vx` | Forward/backward velocity | Meters per second |
| `vy` | Left/right velocity | Meters per second |
| `omega` | Rotational velocity | Radians per second |

For example, a robot moving forward has:

- Positive `vx`.
- Zero `vy`.
- Zero `omega`.

A robot strafing left has:

- Zero `vx`.
- Positive `vy`.
- Zero `omega`.

A robot rotating counterclockwise has:

- Zero `vx`.
- Zero `vy`.
- Positive `omega`.

These values describe the robot's requested movement, not the movement of an individual wheel.

## 4.3 Understanding SwerveModuleState

Each module receives its own desired state.

A swerve module state contains:

- Wheel velocity.
- Wheel steering angle.

For example, when the robot drives forward, all four modules may receive approximately the same steering angle and wheel speed.

When the robot rotates, each module receives a different steering angle and velocity.

## 4.4 Understanding Swerve Kinematics

The drivetrain uses a swerve kinematics object to perform these calculations.

The kinematics object needs to know the location of each module relative to the robot's center.

Conceptually, the process looks like this:

```text
Driver Input
     |
     v
ChassisSpeeds
     |
     v
Swerve Kinematics
     |
     +----------------------+
     |          |           |
     v          v           v
  Module 0   Module 1    Module 2 ... Module 3
     |          |           |
     v          v           v
 Drive +     Drive +      Drive +
 Steering    Steering     Steering
```

The kinematics calculations determine the appropriate speed and angle for each module.

The drivetrain then sends those desired states to the individual modules.

## 4.5 Understanding State Optimization

A swerve module can often reach the same wheel direction using two different combinations of steering angle and drive direction.

For example:

- Rotate the wheel to 90 degrees and drive forward.
- Rotate the wheel to -90 degrees and drive backward.

These can produce equivalent wheel motion.

Rather than rotating the steering mechanism through a large angle, the module can reverse its drive direction and take the shorter steering path.

This process is called state optimization.

The AdvantageKit template includes module state optimization to reduce unnecessary steering movement.

### Assignment 4.1: Kinematics Exploration

Open `Drive.java` and `Module.java`.

Find:

1. Where the kinematics object is created.
2. Where module locations are defined.
3. Where chassis speeds are converted into module states.
4. Where module states are optimized.
5. Where the desired states are sent to each module.

Answer:

1. Why does the drivetrain need all four module locations?
2. Why are the wheel speeds different when rotating in place?
3. What is the benefit of state optimization?
4. What happens if the module locations are incorrect?
5. What is the difference between a chassis speed and a module state?

## 4.6 Robot-Relative and Field-Relative Driving

There are two common ways to interpret driver movement requests.

**Robot-relative driving**

Movement is calculated relative to the robot's current orientation.

For example, forward always means the front of the robot, regardless of where the robot is facing.

**Field-relative driving**

Movement is calculated relative to the field.

For example, pushing the controller forward makes the robot move toward the field's forward direction, even if the robot is facing sideways.

Field-relative driving requires an accurate robot heading.

This is why the gyroscope is important.

### Assignment 4.2

Explain the difference between robot-relative and field-relative driving.

Describe what would happen if the gyro reported an incorrect heading while using field-relative control.

---

# Lesson 5: Gyroscopes and Odometry

## Objective

Understand how the robot measures its movement and estimates its position on the field.

## 5.1 Understanding the Gyroscope

A gyroscope measures angular motion.

On an FRC robot, we commonly use a Pigeon or NavX.

For a swerve drivetrain, the gyro provides the robot's heading.

This is important for:

- Field-relative driving.
- Robot rotation control.
- Odometry.
- Autonomous navigation.
- Vision-based localization.

The gyro generally provides measurements such as:

- Yaw.
- Angular velocity.
- Other orientation measurements depending on the device.

For most standard drivetrain field-relative calculations, the yaw measurement is the most important.

## 5.2 Understanding Odometry

Odometry is the process of estimating the robot's movement using sensor measurements.

A swerve drivetrain uses:

- Drive wheel positions.
- Steering angles.
- Gyroscope measurements.
- Module locations.

By combining these measurements, the robot can estimate how far it has traveled and how its orientation has changed.

The result is an estimated robot pose.

## 5.3 Understanding Robot Pose

A robot pose describes its position and orientation on the field.

It contains three primary values:

| Value | Description |
|---|---|
| X | Position along the field's X axis |
| Y | Position along the field's Y axis |
| Rotation | Robot heading |

For example, a robot pose may indicate:

- X = 3.0 meters.
- Y = 2.0 meters.
- Rotation = 90 degrees.

This means the robot is estimated to be three meters along the X axis, two meters along the Y axis, and facing 90 degrees relative to the field coordinate system.

## 5.4 Understanding Pose Estimation

Odometry is useful, but it is not perfect.

Errors can accumulate because of:

- Wheel slipping.
- Incorrect wheel radius.
- Incorrect encoder offsets.
- Mechanical differences between modules.
- Incorrect gyro measurements.

Pose estimation can improve localization by incorporating additional measurements.

For example, a vision system can estimate the robot's position using AprilTags.

The drivetrain can combine those vision measurements with odometry to improve the estimated robot pose.

The AdvantageKit template uses WPILib's pose estimation infrastructure and provides an interface for adding vision measurements.

## 5.5 High-Frequency Odometry

The AdvantageKit template supports high-frequency odometry.

Instead of relying only on sensor measurements taken during the normal robot loop, the template can collect timestamped sensor samples at a higher frequency.

This helps improve odometry accuracy, particularly during rapid movement.

The template uses `PhoenixOdometryThread` to collect measurements from supported hardware signals.

The default documented frequencies are:

- 100 Hz on the roboRIO CAN bus.
- 250 Hz on CAN FD buses.

The actual configuration depends on the robot's hardware and CAN setup.

### Assignment 5.1: Odometry Exploration

Open `Drive.java`.

Find the code responsible for updating the robot pose.

Identify:

1. Where the gyro measurements are collected.
2. Where the module positions are collected.
3. Where odometry is updated.
4. Where the estimated pose is stored.
5. Where the pose is logged.

Answer:

1. Why does odometry need wheel position rather than just wheel velocity?
2. Why does the drivetrain need a gyro?
3. What happens if one wheel slips?
4. What happens if an encoder offset is incorrect?
5. Why can odometry drift over time?
6. How can AprilTags help correct odometry?

## 5.6 Vision Integration

Vision systems such as Limelight and PhotonVision can provide field-relative robot pose measurements.

The drivetrain can accept these measurements through its vision measurement interface.

A vision measurement generally includes:

- Estimated robot pose.
- Measurement timestamp.
- Measurement uncertainty.

The pose estimator uses these values to determine how much confidence to place in the vision measurement.

This is important because vision measurements are not always perfect.

For example, a robot may have a poor vision measurement because:

- An AprilTag is partially obscured.
- The camera has motion blur.
- The robot is too far from the target.
- The camera sees an ambiguous tag arrangement.

### Assignment 5.2: Vision Research

Answer:

1. What is an AprilTag?
2. How does a Limelight estimate robot position?
3. Why does a vision measurement need a timestamp?
4. Why does a pose estimator need measurement uncertainty?
5. Why should we not blindly trust every vision measurement?

---

# Lesson 6: AdvantageKit Logging and AdvantageScope

## Objective

Learn how to inspect drivetrain measurements and use logs to troubleshoot problems.

One of the most important skills for an FRC programmer is being able to understand what the robot was doing when something went wrong.

AdvantageKit records information that can be inspected after a robot run.

## 6.1 Understanding Inputs and Outputs

AdvantageKit separates logged information into inputs and outputs.

**Inputs** are measurements received from hardware or simulation.

Examples:

- Motor position.
- Motor velocity.
- Applied voltage.
- Current.
- Temperature.
- Gyroscope angle.
- Encoder position.

**Outputs** are commands sent by the robot code.

Examples:

- Desired drive velocity.
- Desired steering angle.
- Motor voltage.
- Desired chassis speeds.
- Desired module states.

Comparing inputs and outputs helps identify problems.

For example:

If a motor is commanded to move at 5 meters per second but the measured velocity is zero, something may be wrong with the motor, controller, wiring, configuration, or mechanical system.

## 6.2 Understanding AdvantageScope

AdvantageScope is a data visualization and analysis tool.

It allows programmers to inspect logged information using:

- Line graphs.
- Tables.
- Field visualization.
- 3D visualization.
- Mechanism visualization.

The AdvantageKit swerve template includes a predefined AdvantageScope layout for drivetrain setup and tuning.

To load it:

1. Open AdvantageScope.
2. Select `File`.
3. Select `Import Layout...`.
4. Locate `AdvantageScope Swerve Calibration.json` in the project directory.
5. Open the layout.

This provides predefined views for the template's calibration and tuning procedures.

## 6.3 Important Swerve Telemetry

The exact logging paths may vary between template versions, but the following measurements are particularly useful.

| Measurement | Purpose |
|---|---|
| Drive position | Measures wheel movement |
| Drive velocity | Measures wheel speed |
| Drive current | Measures motor current |
| Turn position | Measures steering angle |
| Turn velocity | Measures steering movement |
| Gyro yaw | Measures robot heading |
| Measured module states | Shows actual module behavior |
| Desired module states | Shows requested module behavior |
| Measured chassis speeds | Shows actual robot movement |
| Estimated robot pose | Shows estimated field position |

The official template includes signals such as:

```text
/Drive/Module.../TurnPosition
/Drive/Module.../DrivePositionRad
/Drive/Module.../DriveCurrentAmps
/Drive/Module.../DriveVelocityRadPerSec
/RealOutputs/SwerveStates/Measured
/RealOutputs/SwerveStates/SetpointsOptimized
/RealOutputs/SwerveChassisSpeeds/Measured
```

Use the actual keys available in your log because paths can change between template versions.

## 6.4 Comparing Desired and Measured Values

This is one of the most useful ways to troubleshoot a swerve drivetrain.

Consider steering control.

The robot requests a steering angle of 90 degrees.

The measured angle only reaches 60 degrees.

This indicates that the steering mechanism is not reaching its requested position.

Possible causes include:

- Incorrect PID gains.
- Incorrect motor configuration.
- Mechanical resistance.
- Incorrect encoder configuration.
- Insufficient motor output.

The same idea applies to drive velocity.

Comparing requested and measured values helps identify whether the problem is in the control request, motor response, or mechanical system.

### Assignment 6.1: AdvantageScope Exploration

Open a robot log in AdvantageScope.

Find the following information:

- [ ] Drive motor positions.
- [ ] Drive motor velocities.
- [ ] Drive motor currents.
- [ ] Steering positions.
- [ ] Steering velocities.
- [ ] Gyroscope heading.
- [ ] Desired module states.
- [ ] Measured module states.
- [ ] Measured chassis speeds.
- [ ] Estimated robot pose.

Take screenshots of at least five measurements.

For each screenshot, explain what the measurement tells you about the robot.

## 6.5 Troubleshooting Exercises

For each situation, identify the telemetry you would inspect first.

**Scenario 1: A wheel does not move.**

The driver requests forward movement, but one wheel remains stationary.

Questions:

- Is the drive motor receiving a command?
- Is the measured velocity changing?
- Is motor current increasing?
- Is the motor controller reporting an error?

**Scenario 2: A module turns in the wrong direction.**

The steering angle moves away from the requested angle.

Questions:

- What is the desired steering position?
- What is the measured steering position?
- Is the steering motor inverted?
- Is the encoder configured correctly?

**Scenario 3: The robot drives straight, but its estimated pose moves sideways.**

Questions:

- Are all module positions correct?
- Are steering angles correct?
- Is the gyro reporting the correct heading?
- Are the module locations configured correctly?

**Scenario 4: The robot's heading is incorrect.**

Questions:

- Is the gyro connected?
- Is the gyro zeroed correctly?
- Is the gyro direction correct?
- Is the robot heading being interpreted correctly?

**Scenario 5: The robot moves slower than expected.**

Questions:

- Are the requested and measured module velocities different?
- Is the maximum speed configured correctly?
- Is the drive gear ratio correct?
- Are there current or voltage limitations?

### Assignment 6.2

Choose two scenarios and write a troubleshooting procedure.

Your procedure must explain:

1. What you would inspect.
2. What telemetry you would use.
3. What the expected measurement should look like.
4. What could cause the problem.
5. How you would verify the repair.

---

# Lesson 7: Simulation and Deterministic Replay

## Objective

Understand how AdvantageKit allows drivetrain code to be tested without requiring the physical robot.

## 7.1 Why Simulation Matters

Simulation allows us to test robot software without using physical hardware.

This is especially useful for a drivetrain because it allows students to experiment with control behavior without risking mechanical damage.

The AdvantageKit template provides simulated module and gyro implementations.

The simulated implementation should provide the same general inputs and outputs as the real implementation.

This allows the drivetrain code to operate without knowing whether it is communicating with physical devices or simulated devices.

## 7.2 Understanding ModuleIOSim

Open:

`ModuleIOSim.java`

Examine how the simulation represents:

- Drive motor movement.
- Steering motor movement.
- Wheel position.
- Wheel velocity.
- Applied voltage.
- Simulated sensor measurements.

Pay attention to how the simulation updates its state over time.

A simulation is only useful when its measurements are representative enough for the behavior being tested.

It is not a replacement for real-world mechanical testing.

## 7.3 Understanding Simulation Data Flow

The basic architecture is:

```text
             Drive.java
                 |
                 v
              Module
                 |
                 v
              ModuleIO
                 |
          +------+------+
          |             |
          v             v
     Real Hardware   Simulation
          |             |
          v             v
      TalonFX       Simulated Motor
          |             |
          +------+------+
                 |
                 v
          Module Inputs
                 |
                 v
          AdvantageKit
```

The important part is that the Module class does not need to change when switching between real and simulated IO.

## 7.4 Understanding Deterministic Replay

AdvantageKit can record the robot's sensor inputs and replay them later.

During replay, the recorded inputs are supplied to the robot program again.

This makes it possible to investigate problems without needing to reproduce the exact physical conditions.

For example:

During a competition, the robot suddenly reports an incorrect heading.

The programmers save the log and later replay it.

They can inspect the same recorded inputs and examine how the drivetrain code responded.

This is especially useful when diagnosing:

- Unexpected robot movement.
- Autonomous path problems.
- Incorrect odometry.
- Sensor errors.
- Control loop problems.

### Assignment 7.1: Simulation Exploration

1. Locate `ModuleIOSim.java`.
2. Find where the simulated drive motor is updated.
3. Find where the simulated steering motor is updated.
4. Identify the measurements returned to the Module class.
5. Explain how the simulated implementation differs from the real hardware implementation.

### Assignment 7.2: Replay Research

Answer:

1. What is deterministic replay?
2. Why are sensor inputs recorded?
3. How does replay help diagnose competition problems?
4. What is the difference between simulation and replay?
5. Why is replay useful when testing changes to control algorithms?

---

# Lesson 8: Drivetrain Characterization and Tuning

## Objective

Understand how drivetrain configuration and tuning affect the performance of a swerve robot.

A drivetrain can be mechanically assembled and successfully deployed without being properly tuned.

Tuning is necessary to improve:

- Movement accuracy.
- Steering response.
- Velocity control.
- Odometry accuracy.
- Maximum speed.
- Wheel traction.

The official AdvantageKit documentation provides several characterization procedures.

Students must read the official instructions before attempting any characterization routine.

**Required resource:**

[AdvantageKit Swerve Template - Tuning](https://docs.advantagekit.org/getting-started/template-projects/talonfx-swerve-template/)

## 8.1 Feedforward Characterization

Feedforward helps the drivetrain predict how much motor output is needed to achieve a requested velocity.

Rather than relying entirely on feedback from a PID controller, feedforward provides an initial motor command based on the desired movement.

The common feedforward constants include:

| Constant | Purpose |
|---|---|
| `kS` | Overcomes static friction |
| `kV` | Accounts for velocity |
| `kA` | Accounts for acceleration |

The template provides a simple drive feedforward characterization routine.

It can measure the drive `kS` and `kV` values.

These values should be characterized for each robot.

The official documentation also explains how to use SysId for additional characterization.

### Assignment 8.1

Answer:

1. What is feedforward?
2. What is the difference between feedforward and PID feedback?
3. What does `kS` represent?
4. What does `kV` represent?
5. What does `kA` represent?
6. Why should feedforward values be measured on the actual robot?

## 8.2 Wheel Radius Characterization

The configured wheel radius affects how the drivetrain converts wheel rotation into linear movement.

For example, if the configured wheel radius is too large, the software may believe the robot has traveled farther than it actually has.

This affects odometry.

Wheel radius can change because of:

- Wheel wear.
- Wheel replacement.
- Carpet compression.
- Mechanical differences.

The AdvantageKit template provides an automated wheel radius characterization routine.

The official procedure uses robot rotation to determine the effective wheel radius.

The measured value is then used to update `kWheelRadius`.

### Assignment 8.2

Answer:

1. Why is wheel radius important?
2. Why can the effective radius differ from the theoretical radius?
3. How does an incorrect wheel radius affect odometry?
4. Why should wheel radius be checked after replacing worn wheels?

## 8.3 Drive and Steering PID Tuning

PID controllers help the motors achieve their desired positions and velocities.

The drive motors generally use velocity control.

The steering motors generally use position control.

The template provides default gains, but they should be evaluated and tuned for the actual robot.

AdvantageScope can be used to plot desired and measured module states.

A properly tuned controller should respond to a request without excessive oscillation or prolonged error.

### Assignment 8.3

Answer:

1. What is a PID controller?
2. What does proportional gain control?
3. What does integral gain control?
4. What does derivative gain control?
5. Why might excessive proportional gain cause oscillation?
6. Why should steering and drive gains be tuned separately?

## 8.4 Maximum Speed Measurement

The maximum speed configuration determines the expected maximum robot speed.

The theoretical maximum speed can be calculated using motor free speed and drivetrain gearing.

However, the actual maximum speed is usually lower because of real-world mechanical and electrical limitations.

The template provides a procedure for measuring actual maximum speed.

This measured value can then be used to update `kSpeedAt12Volts`.

### Assignment 8.4

Answer:

1. What determines the theoretical maximum speed?
2. Why can actual maximum speed be lower?
3. How can AdvantageScope measure actual robot velocity?
4. Why is it important to configure the correct maximum speed?

## 8.5 Slip Current Measurement

Wheel slip occurs when the wheel spins faster than the robot can physically move across the carpet.

This reduces traction and can make odometry less accurate.

The template includes a slip current configuration.

The goal is to limit the amount of current that can be applied to the drive motors when the wheels begin slipping.

The official documentation explains how to measure this value.

Any physical slip characterization must be performed only with instructor approval and an appropriate controlled test setup.

### Assignment 8.5

Answer:

1. What is wheel slip?
2. Why is wheel slip undesirable?
3. How can wheel slip affect odometry?
4. What is the purpose of `kSlipCurrent`?
5. How can motor current and velocity telemetry help identify wheel slip?

## 8.6 PathPlanner Configuration

The AdvantageKit template includes PathPlanner integration.

PathPlanner allows programmers to create autonomous paths and routines.

The drivetrain provides the movement interface needed by the autonomous system.

The PathPlanner configuration includes values such as:

- Robot mass.
- Moment of inertia.
- Wheel coefficient.
- Drive PID constants.
- Steering PID constants.

These values influence autonomous movement.

### Assignment 8.6

Answer:

1. What is PathPlanner?
2. What is an autonomous path?
3. Why does PathPlanner need to know the robot's mass?
4. What is moment of inertia?
5. Why must the drivetrain be properly calibrated before autonomous testing?

---

# Lesson 9: Customizing the Swerve Drivetrain

## Objective

Understand how the AdvantageKit template can be adapted to different hardware configurations and robot requirements.

The AdvantageKit template is not intended to be a black box.

Its source code can be modified to support different hardware configurations.

## 9.1 Changing the Gyroscope

The default template uses a Pigeon 2.

However, the project also includes an example NavX implementation.

The gyro IO interface allows the drivetrain to use a different gyroscope without changing the overall drivetrain architecture.

Explore:

- `GyroIO.java`
- `GyroIOPigeon2.java`
- `GyroIONavX.java`

Find where the gyro implementation is selected in `RobotContainer.java`.

### Assignment 9.1

Answer:

1. What methods are defined by `GyroIO`?
2. How does the Pigeon implementation obtain yaw?
3. How does the NavX implementation obtain yaw?
4. Why does the Drive class not need to know which gyro is being used?
5. What would be required to add a different gyro?

## 9.2 Changing the Module Hardware

The template includes different module IO implementations.

For example:

- `ModuleIOTalonFX`
- `ModuleIOTalonFXS`

The IO architecture allows alternative motor controllers and encoders to be integrated.

When adding different hardware, the important requirement is to maintain the expected interface.

### Assignment 9.2

Imagine that the team changes the steering motor controller.

Explain:

1. Which classes would need to change?
2. Which classes should remain unchanged?
3. Why is the IO interface useful?
4. What measurements must the new implementation provide?
5. What outputs must the new implementation support?

## 9.3 Understanding Odometry Frequency

The template uses high-frequency sensor sampling to improve odometry.

The default documented configuration uses:

- 100 Hz on the roboRIO CAN bus.
- 250 Hz on CAN FD buses.

Increasing odometry frequency can improve measurement resolution, but it also increases the demand on the CAN infrastructure.

Students should understand the importance of:

- CAN bus utilization.
- Sensor update frequency.
- Timestamp synchronization.
- Consistent measurement sampling.

Do not change odometry frequencies without understanding the effect on CAN utilization and robot performance.

### Assignment 9.3

Answer:

1. What does 100 Hz mean?
2. What does 250 Hz mean?
3. Why is high-frequency odometry useful?
4. What is CAN bus utilization?
5. Why should CAN utilization be monitored when increasing update frequencies?

---

# Lesson 10: Putting Everything Together

## Objective

Demonstrate a complete understanding of the AdvantageKit swerve architecture.

At this point, you should understand how the driver controls the robot, how the drivetrain calculates module states, how the modules control their motors, and how AdvantageKit records the resulting measurements.

Let's follow a complete movement request.

## 10.1 From Controller to Motors

Consider a driver pushing the joystick forward.

The process is:

**Step 1: Controller Input**

The driver moves the joystick forward.

The robot code reads the controller axes.

**Step 2: ChassisSpeeds**

The controller input is converted into a desired chassis velocity.

The drivetrain now knows how fast the robot should move forward, sideways, and rotationally.

**Step 3: Field-Relative Conversion**

If field-relative driving is enabled, the drivetrain uses the gyro heading to interpret the driver request relative to the field.

**Step 4: Swerve Kinematics**

The drivetrain converts the requested chassis velocity into individual module states.

Each module receives a desired wheel speed and steering angle.

**Step 5: Module Control**

Each Module object receives its desired state.

The module optimizes the state and sends appropriate control requests through its IO implementation.

**Step 6: Hardware Control**

The IO implementation sends the commands to the drive and steering motor controllers.

The wheels move.

**Step 7: Sensor Feedback**

The motors, encoders, and gyro report updated measurements.

These measurements are returned through the IO interfaces.

**Step 8: Odometry**

The drivetrain combines the sensor measurements to estimate robot movement and position.

**Step 9: AdvantageKit Logging**

AdvantageKit records the relevant inputs, outputs, and estimated robot state.

The data can then be inspected in AdvantageScope.

## 10.2 Complete Architecture Diagram

```text
                Driver Controller
                       |
                       v
                Controller Input
                       |
                       v
                  Drive.java
                       |
              +--------+--------+
              |                 |
              v                 v
        ChassisSpeeds       Gyroscope
              |                 |
              v                 |
       Swerve Kinematics         |
              |                 |
       +------+------+          |
       |      |      |          |
       v      v      v          |
    Module Module Module ...    |
       |      |      |          |
       v      v      v          |
    ModuleIO ModuleIO ModuleIO  |
       |      |      |          |
       v      v      v          |
    Motors  Motors  Motors      |
       |      |      |          |
       +------+------+----------+
              |
              v
         Sensor Feedback
              |
              v
            Odometry
              |
              v
         Robot Pose
              |
              v
        AdvantageKit
              |
              v
         AdvantageScope
```

### Assignment 10.1: Explain the Complete Data Flow

Write a detailed explanation of how a joystick movement becomes physical robot movement.

Your explanation must include:

1. Controller input.
2. Chassis speeds.
3. Field-relative conversion.
4. Swerve kinematics.
5. Module states.
6. IO interfaces.
7. Motor controllers.
8. Sensor feedback.
9. Odometry.
10. AdvantageKit logging.

You should be able to explain this process without referring to the diagram.

---

# Final Project: Build an Understanding of Our Swerve Drivetrain

## Objective

Demonstrate that you understand how our swerve drivetrain is implemented and how to troubleshoot it.

This project requires you to explore the actual robot source code and use AdvantageScope to examine drivetrain behavior.

You are not expected to rewrite the entire drivetrain.

You are expected to understand it well enough to safely modify and maintain it.

## Part 1: Hardware Documentation

Document the hardware configuration of the robot.

Include:

- Drive motor type.
- Steering motor type.
- Encoder type.
- Gyroscope type.
- CAN IDs.
- CAN bus configuration.
- Drive gear ratio.
- Steering gear ratio.
- Wheel radius.
- Module locations.
- Encoder offsets.

**Deliverable:** A hardware configuration document.

## Part 2: Software Architecture

Identify and explain the purpose of:

- `Drive.java`
- `Module.java`
- `ModuleIO.java`
- The real module IO implementation.
- The simulated module IO implementation.
- `GyroIO.java`
- The real gyro implementation.
- `RobotContainer.java`
- `TunerConstants.java`

**Deliverable:** A diagram showing how these classes interact.

## Part 3: Swerve Kinematics

Explain:

- What `ChassisSpeeds` represents.
- What `SwerveModuleState` represents.
- How module locations affect kinematics.
- How the drivetrain converts chassis movement into module states.
- Why state optimization is useful.
- The difference between field-relative and robot-relative driving.

**Deliverable:** A written explanation with diagrams of at least three robot movements.

## Part 4: Odometry and Localization

Explain:

- How the gyro is used.
- How drive encoders are used.
- How steering angles are used.
- How module positions affect odometry.
- How vision measurements can improve localization.

**Deliverable:** A diagram showing how the robot calculates its field position.

## Part 5: AdvantageKit Logging

Open an actual drivetrain log.

Capture screenshots of:

- Desired module states.
- Measured module states.
- Drive motor velocities.
- Steering positions.
- Gyroscope heading.
- Estimated robot pose.

For each screenshot, explain what the data represents.

**Deliverable:** An AdvantageScope telemetry report.

## Part 6: Simulation and Testing

Demonstrate that you understand:

- How the simulated IO implementation works.
- How simulation differs from physical robot operation.
- What deterministic replay does.
- Why recording inputs is important.
- How logs can be used to troubleshoot problems.

**Deliverable:** A short report describing the testing process.

## Part 7: Troubleshooting

Choose three drivetrain problems and explain how you would diagnose them.

Examples:

- A module does not move.
- A module turns in the wrong direction.
- The robot drives in the wrong field-relative direction.
- Odometry drifts.
- The robot does not achieve the requested speed.
- The robot oscillates while steering.

For each problem, document:

1. Symptoms.
2. Likely causes.
3. Relevant AdvantageKit measurements.
4. Troubleshooting procedure.
5. How to verify the repair.

**Deliverable:** A drivetrain troubleshooting guide.

---

# Student Completion Checklist

Use this checklist to track your progress through the lesson series.

## Lesson 1: Setup

- [ ] Read the official AdvantageKit swerve documentation.
- [ ] Understand the hardware requirements.
- [ ] Explore `TunerConstants.java`.
- [ ] Understand the drivetrain configuration.
- [ ] Understand initial hardware verification.

## Lesson 2: Swerve Fundamentals

- [ ] Understand the purpose of each module component.
- [ ] Understand drive and steering control.
- [ ] Understand module placement.
- [ ] Understand basic swerve movement.

## Lesson 3: Software Architecture

- [ ] Understand the Drive class.
- [ ] Understand the Module class.
- [ ] Understand IO interfaces.
- [ ] Compare real and simulated IO.
- [ ] Understand the data flow.

## Lesson 4: Kinematics

- [ ] Understand ChassisSpeeds.
- [ ] Understand SwerveModuleState.
- [ ] Understand swerve kinematics.
- [ ] Understand state optimization.
- [ ] Understand field-relative driving.

## Lesson 5: Odometry

- [ ] Understand gyroscope measurements.
- [ ] Understand wheel position measurements.
- [ ] Understand robot pose.
- [ ] Understand pose estimation.
- [ ] Understand vision integration.

## Lesson 6: AdvantageKit Logging

- [ ] Understand logged inputs and outputs.
- [ ] Open AdvantageScope.
- [ ] Load the swerve calibration layout.
- [ ] Inspect module measurements.
- [ ] Compare desired and measured states.
- [ ] Complete troubleshooting exercises.

## Lesson 7: Simulation and Replay

- [ ] Explore ModuleIOSim.
- [ ] Understand simulated sensor inputs.
- [ ] Understand deterministic replay.
- [ ] Explain the difference between simulation and replay.

## Lesson 8: Tuning

- [ ] Understand feedforward characterization.
- [ ] Understand wheel radius characterization.
- [ ] Understand PID tuning.
- [ ] Understand maximum speed measurement.
- [ ] Understand slip current.
- [ ] Understand PathPlanner configuration.

## Lesson 9: Customization

- [ ] Understand alternative gyro implementations.
- [ ] Understand alternative module implementations.
- [ ] Understand odometry frequency.
- [ ] Understand CAN utilization.

## Lesson 10: Final Project

- [ ] Complete the hardware documentation.
- [ ] Complete the software architecture diagram.
- [ ] Explain swerve kinematics.
- [ ] Explain odometry.
- [ ] Submit AdvantageScope screenshots.
- [ ] Complete the troubleshooting guide.

---

# Additional Resources

The following documentation should be used as reference material throughout the lesson.

### AdvantageKit

- [AdvantageKit Documentation](https://docs.advantagekit.org/)
- [TalonFX(S) Swerve Template](https://docs.advantagekit.org/getting-started/template-projects/talonfx-swerve-template/)
- [Recording Inputs](https://docs.advantagekit.org/data-flow/recording-inputs/)
- [Recording Outputs](https://docs.advantagekit.org/data-flow/recording-outputs/)
- [High-Frequency Odometry](https://docs.advantagekit.org/theory/high-frequency-odometry/)

### Tools and Hardware

- [AdvantageScope Documentation](https://docs.advantagescope.org/)
- [WPILib Documentation](https://docs.wpilib.org/)
- [CTRE Phoenix 6 Documentation](https://v6.docs.ctr-electronics.com/)
- [PathPlanner Documentation](https://pathplanner.dev/)

---

# Important Notes for Students

1. Always understand what a configuration value does before changing it.
2. Never assume that a working simulation guarantees working hardware.
3. Never run drivetrain characterization routines without instructor approval.
4. Verify motor directions and encoder offsets before driving.
5. Use AdvantageScope to investigate problems rather than guessing.
6. Record and preserve robot logs from practice sessions and competitions.
7. Follow the existing IO architecture when adding or modifying hardware.
8. Keep hardware-specific code separate from drivetrain behavior.

**WPILib Version Compatibility:** The official AdvantageKit TalonFX(S) Swerve Template documentation describes the 2026 template. Our team may be using a newer WPILib release, including 2027 Alpha versions. Students should use the official template to understand the architecture and setup process, but must use the team's current project and compatible dependencies when implementing changes.

## Final Goal

The purpose of this lesson is not simply to get four wheels moving.

The goal is to understand how the entire drivetrain works together.

A successful programmer should be able to follow a movement request from the controller, through the drivetrain calculations, into the individual motor controllers, and back through sensor feedback and odometry.

You should also understand how AdvantageKit records that process and how those recordings can be used to improve robot performance.

When you can explain, inspect, troubleshoot, and safely modify each part of this system, you are ready to contribute to the team's swerve drivetrain development.