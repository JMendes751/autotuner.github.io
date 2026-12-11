# Automatic Electric Guitar Tuner

## Project Overview

This project consists of developing an automatic electric guitar tuner capable of detecting the pitch of each guitar string and adjusting its tension to achieve the correct tuning.

The system uses electronic components and programming to analyse the frequency of each string and determine whether it is too high or too low. Based on this information, a motorised mechanism automatically adjusts the tuning pegs until the desired note is reached.

## Objectives

- Develop an automatic guitar tuning system.
- Detect the frequency of each guitar string.
- Identify whether a string is sharp or flat.
- Automatically adjust string tension.
- Improve tuning accuracy and simplify the tuning process.

## How It Works

1. **Sound Detection:** A sensor or microphone detects the vibration of the guitar string.
2. **Frequency Analysis:** The system analyses the detected signal and calculates its frequency.
3. **Note Identification:** The measured frequency is compared with the standard tuning frequencies.
4. **Tuning Adjustment:** A motor controls the tuning peg, increasing or decreasing string tension.
5. **Verification:** The system measures the frequency again to check whether the string is correctly tuned.

## Standard Guitar Tuning

The standard tuning for a six-string electric guitar is:

| String | Note | Frequency |
|---|---|---|
| 6th | E2 | 82.41 Hz |
| 5th | A2 | 110.00 Hz |
| 4th | D3 | 146.83 Hz |
| 3rd | G3 | 196.00 Hz |
| 2nd | B3 | 246.94 Hz |
| 1st | E4 | 329.63 Hz |

## Components and Technologies

The project may use the following components:

- **Raspberry Pi:** Main processing unit.
- **Microphone or vibration sensor:** Detects string vibrations.
- **Electric motors:** Adjust the guitar tuning pegs.
- **Motor drivers:** Control motor movement and direction.
- **Python:** Processes frequency measurements and controls the system.
- **Electronic connections:** Connect the sensors, motors and processing unit.

## Installation and Setup

1. Connect the
