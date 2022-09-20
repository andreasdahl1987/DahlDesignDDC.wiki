### DDC

## Introduction

Dahl Design Controller (DDC) is an arduino sketch that serves as a framework for creating a joystick controller. It uses [MHeironimus's joystick library](https://github.com/MHeironimus/ArduinoJoystickLibrary) to communicate with the computer, so DDC is responsible for all the algorithms and calculations between your button press and sending info to your computer. 

As a dedicated user of [SimHub](https://github.com/SHWotever/SimHub), I've earlier used SimHubs arduino platform to code my controllers. In many ways, it works the same way as DDC - allowing the user to choose which kind of buttons are connected to the arduino, and then providing a set of algorithms that in the end uses the joystick library to communicate to computer. SimHub has a great variety of supported switches, however, there has to be a compromise due to the limited memory on these microcontrollers and all the other stuff that has to be included in the SimHub arduino sketch. DDC is 100% dedicated to switch algorithms, and can offer alot more complex solutions. 

**The main benefits of using DDC:**
 - Supports all kinds of switches in matrix wiring (including funky-switches and 2/4-bit encoders), making it possible to wire a rediculous amount of switches to a single MCU.
 - Superb software debouncing for all switch/button presses.
 - Complex switch functions and ability to change how switches work on the fly.
 - Great dual clutch support with different modes for different preferences.
 - Presets 
 - Communication with SimHub, so you'll get all relevant info from your controller avaliable as properties in the dashboard editor.
 - Full control over your own firmware.