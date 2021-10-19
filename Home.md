# Project Overview

This project is supported by the University of Kentucky Department of Electrical and Computer Engineering in collaboration with the school of Dentistry and the UK Faculty Clinic.

## Abstract

The dentist’s operatory light is the ubiquitous swing arm mounted spot-light with annual US sales exceeding 10,000 units that is positioned by hand to look over the operator’s shoulder into the patient’s mouth. This positioning stops the procedure as the dentist turns their head away from the playing field like a driver taking their eyes off the road.  Manual positioning also creates possibilities for fluids from the patient’s mouth to be transferred to subsequent patients — requiring the non-sustainable practice of single-use plastic bags being placed over the light and creating an unnecessary liability for dentists as things can be forgotten on busy days while the costs for replacement bags add up. It also tires the dentist and adds to their eye strain that can very much impact a patient’s health and wellness. Sadly, no comprehensive study has been performed to measure the time and frequency at which dentists touch the existing operatory light so that its true risk can be scrutinized.  As such, we propose the use of ultralow power IMU devices to record the time and frequency of touches with the following steps:

1) program an off-the-shelf IMU device to detect and record light touches
2) encase the IMU in a 3d printed enclosure and mount on a dental operatory light in the UK faculty clinic to record touches in an existing dental practice
3) analyze the touch data to extract the number of touches per hour

## Selection of The IMU

This project requires mounting a device to a dentist's operatory light for multiple weeks to collect data for this study. In order to prevent the need to frequently replace batteries or provide charging methods, we require the device to last at least 3 weeks on a single battery. We additionally require the ability to extract data from the device through some type of wireless connection.

Two options considered were:
1. ESP32 platform with MPU-6050 IMU Unit + Raspberry PI
2. RSL10-SENSE-GEVK Evaluation board.

The ESP32 has BLE, WIFI, and built in drivers to communicate with an IMU. However, there were a few issues with this possible implementation. Firstly, the ESP32 is a power hungry device, requiring over 100mA of current in the active state, and several milliamps in the sleep state. It is possible to get the ESP32 platform to sit dormant with around 3mA average current in using the 'modem sleep' feature, but this requires a modification of the off-the-shelf eval boards to include a 32 kiloHertz oscillator. Further, this implementation was to be combined with a Raspberry PI to receive the data and post it to the internet. However, there were WIFI restrictions in the Clinic so a better solution was to log the data locally.

The RSL10-SENSE-GEVK platform is designed for a low power environment. It does not include WIFI, but does include BLE and an onboard measurement system using a Bosch sensor-fusion chip: https://www.mouser.com/datasheet/2/783/BST-BHI160B-DS000-01-Datasheet-1220916.pdf. The average operating current, even with the device continuously advertising ble packets, is less than 1mA. It also includes an ambient light sensor that can be used to tell if the dentist light is on or off. Further, the device includes external EEPROM such that the collected data can be backup up to non-volatile memory.

The RSL10_SENSE_GEVK board was selected for use in this project 

## Firmware Design

The firmware is designed such that accelerometer motion can be detected and logged to EEPROM, light on/off events can be detected and logged to EEPROM, and all of this information can be downloaded over a ble connection.

The sample firmware provided by On Semiconductor "Custom Service Protocol Firmware - Low Power Variant" is used as a starting point for this application.

### Accelerometer Algorithm

We are not interested in the intensity of motion, but simply need to be able to detect if the lamp has been touched, to the accelerometer is continuously enabled and sampled at a rate of 5 Hz.   If any of the 3 axes (x, y , or z) is above a threshold g-force, AND the last touch event was at least 1 second prior, then a touch event is generated. The Bosch sensor fusion chip includes a linear acceleration reading that subtracts out the effects of gravity such that you only get significant g force readings when the device is in motion.  600/32768 Gs was selected as the threshold because it is sensitive enough to register every touch but is not so sensitive that normal room vibrations trigger the sensor.

### Ambient Light Sensor Algorithm

The Ambient Light Sensor is measured every 5 seconds.  The firmware keeps track of what state it thinks the light is in (off or on).  If the light is off and the lux reading is above a threshold, an event is recorded that the light has been turned on.  If the light is on and the lux recording is below a threshold, an event is recorded that the light has been turned off.  The on and off thresholds are slightly different to provide hysteresis. The default threshold is 650 lux, but this can be set over the ble connection.

### EEPROM Event Log

There is only 8k of EEPROM in the device, so care must be taken to determine if the maximum number of log entries will fit in the course of the study.

Each log entry is 5 bytes: 1 byte is an 'event code' to distinguish between 'lights on' 'lights off' and 'motion detected' events. The remaining 4 bytes are a timestamp with units of seconds since the device was powered up.

(Maximum number of entries) = 8192 bytes / (entry size) = 1638..... this was rounded down to 1600.
(Maximum touches per day) = (1600) / (duration of study in days) = 1600 / 21 = 76 touches per day , or approx 10 touches per hour of an 8 hour day.

More than 10 touches per hour may be required, so this shall be compensated by reading and clearing the log once per week so that over 30 touches per hour can be made.

### BLE Advertising

The device is set up such that it is always advertising as a BLE Peripheral under the name "HB_BLE_TERMINAL". It advertises as connectible.

### Battery Life

The Device needs to last 1 months on a single battery. Average current is 1mA. Requirement is given below:

(Battery minimum milliamp-hour requirement) = (average current) * (number of hours in a month) = 1 * 744 = 744mAh.

A CR123A Lithium metal battery is chosen because it has a capacity of 2000mAh, which is over the minimum requirement with a 2x safety factor.

### BLE Communication Specification

Shall be given in a separate wiki page

## Mechanical Design

a CAD model was made of an enclosure that encloses the RSL10 PCB and a CR123A battery holder. The lid of the enclosure is made of transparent PLA plastic to allow the ambient light sensor to operate even when inside the enclosure. The enclosures were 3D printed using PLA plastic on a Desktop FDM 3D Printer.

## Study Proposal

 Install devices on the back of 4 overhead lamps. The procedure would be as follows:

1) Install the sensor on the back of the lamp with a non-destructive adhesive (ie, a command strip)
2) Calibrate the sensor's light level threshold so it is able to detect room lights on vs room lights off. This procedure should take 5 minutes and can be performed using a phone. If you are more interested in knowing if the lamp light is on instead of the room light, we may need to adhere the device to the bottom of a lamp where it can detect light from the lamp directly.
3) record the device timestamp so that it can later be synchronized with the current time
4) return 21 days later to download data (over bluetooth with a phone). Devices can be removed at this time.
5) process the data and report the results.

EDIT: Should return every 7 days to download the data. Devices can be removed after 21 days

# Results

Results appear in a separate wiki page




