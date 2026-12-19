# Hardware and firmware

## Overview

Hardware is optional. Playoff works without devices, with any independent panel, or with a complete gate and four-panel setup. Wiring, models and firmware are stored under [Arduino](https://github.com/pihrt-com/playoff/tree/main/Arduino), [3D](https://github.com/pihrt-com/playoff/tree/main/3D) and other directories in the main repository.

## Timing gate

The gate uses an Arduino Mega and sends `ok`, `finish_a`, `finish_b`, `start_a`, `start_b`, `stop_a`, `stop_b` and `race_finished`. Firmware 1.9 generates a 1 kHz amplifier signal on OC5A, pin 46, whenever either combined buzzer is active; pin 26 remains the active-buzzer switch. Do not connect a speaker directly to a GPIO pin, and preserve semaphore PWM on pins 9 and 10.

## Seven-segment panels

ID1 and ID2 normally communicate at 115200 baud and accept commands such as `TXT:00.000`. They reply `OK` to each command. At an actual start, Playoff immediately sends zero; at finish it sends the exact final value. A completed lane retains its result while the other lane can continue.

## MAX7219 matrix panels

ID3 and ID4 use Arduino UNO/Nano firmware and normally twelve 8×8 modules. Current firmware supports four, eight or twelve modules, safely decodes UTF-8 for the European characters used by the competition and replaces unsupported characters with `?`. Version 1.2 adds `Ć/ć`, `Ľ/ľ` and accent rendering in the fixed part of `FIX:`.

## Serial protocol

Stable identifiers and commands are never translated: `PLAYOFF`, `LAPS`, `PROMO`, `GATE`, `ID1`–`ID4`, `PING`, `TXT:`, `FIX:`, `SCR`, `SPD:` and `CLS`. Assign panels by COM port in the application; identical CH340 or Nano descriptions do not identify lane A or B by themselves.

## Safe verification

Connect power and USB according to the documentation for the exact revision, then configure the COM port and use PING. Run a test START only after confirmed GATE synchronization and with a safe area around the semaphore and laser inputs. Automated software tests do not replace physical checks of wiring, power, polarity, amplifier and mechanics.
