---
layout: default
title: Autonomous Romi Robot
---

# Autonomous Romi Robot

**ME 4305 Final Project**

[View the project code on GitHub](YOUR-REPOSITORY-URL)

## Project Overview

[Explain the game track objective and what your Romi was designed to do.]
This project is designed to complete a game track in the least amount of time possible. The maneuvers to do complete the track includes line following, dead reckoning, and lane changing. 

## Our Strategy

[Describe the major maneuvers in order. Explain which sensors or events tell Romi when to move to the next maneuver.]
Romi starts by line following until it reaches a lineTime of 10 counts. After this, it switches lanes using dead reckoning to determine where the change in yaw should be as well as where the lane switching task should stop. After this, Romi line follows until it reads white. Then, Romi goes forward 10 cm, turns 90 degrees clockwise using the IMU, and continues to go forward again. When Romi hits the wall, it rotates 90 degrees counterclockwise and continues to go forward until it picks up a line. When the IMU sensors read all black, Romi turns 90 degrees counterclockwise and line follows until it reads white. When white is read, Romi dead reckons and pushes a cup forward into the desired circle. It then turns around and heads back toward the line. Romi takes note of its heading after it straightens and line follows around the loop. When it read the same IMU as previous, line follow stops and Romi goes forward until it reads the line. Romi then line follows around the slalom and continues to line follow until it reads white. When white is read, Romi turns _ degrees clockwise and heads backwards until it returns to its starting position using dead reckoning. When the target distance is hit, Romi makes a final turn and points towards the original line.

## Hardware and Sensors

[Describe the main hardware and the role of each sensor.]
Romi uses multiple pieces of hardware working synchronously in order to complete this track. 

### STM32 Nucleo-L476RG Microcontroller
Romi uses the Nucleo to program using micropython and power the robot. 

### IMU
The IMU reads heading direction and acceleration in three axes. This is used when maneuvering outside of line following.

### Pololu Bump Sensors
These connect to the microcontroller to signal when Romi has hit an object. This is helpful in the garage to find when it needs to turn to exit the garage. 

### Pololu Reflectance Sensor (QTR)
The QTR is used to follow the line. 13 sensors read the amount of IR light reflected from the course. The centroid is calculated and then interpreted in the line following task to create an output to the controller. 


## Software and Control

[Explain how the tasks, states, and algorithms work together.]

### Steering and Motor Control

[Explain how a steering decision becomes wheel-speed requests and how
the wheel controllers respond.]

## System Diagrams

[Add task, state-transition, or feedback diagrams. Explain what each
diagram shows and make sure it matches the final code.]

## Testing and Results

[Describe what happened during testing, including evidence from plots
or scheduler snapshots if useful.]

The first step of testing was to get all of the distance and angles of Romi's dead reckoning dialed. Once that was done, the main goal was to do it consistently. This took multiple slow trials but after a while the run was consistent. The next goal was to make the run as fast as possible. This meant speeding up each section to the maximum viable velocity so it would consistently run as well. Overall, no major issues, all of the previous work leading up to this final track worked together to 

## Demonstration Videos

### Official Run

[Link or embed the official run. Explain what the viewer should watch for.]

### Additional Trials

[Link additional runs and explain what they show about repeatability.]

## Challenges and Improvements

[Explain challenges that influenced the final design and any limitations
that remained.]

The reason Romi cannot reach its speed limit is because of the resolution of the other sensors. Since the data collection is discrete, Romi needs to move at a reasonable speed so the sensor readings remain accurate. A challenge for us was finding Romi's highest speed while it remaining accurate with the IMU, QTR, and Bump Sensors. 

## Team and Contributions
Koen Graue - Code, Wiring, Theory
Ethan Tekawa-Pon - Code, Wiring, Theory

