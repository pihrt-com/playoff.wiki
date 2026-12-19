# Installation, languages and main interface

## Installer and portable version

The [Releases](https://github.com/pihrt-com/playoff/releases/latest) page contains two files. `PlayoffSetup_<version>.exe` installs the application and updater, while `PlayoffPortable_<version>.exe` can be started directly. An update does not rewrite an existing desktop shortcut, so Windows retains its position; a complete uninstall removes the shortcut.

## User settings

Playoff stores user preferences in `%USERPROFILE%\.playoff_settings.json`. This includes the language, timers, USB ports, display content, speeds, sounds and other defaults. A competition project can be saved separately as a `.setup` file or portable ZIP. When diagnosing a problem, back up this file instead of deleting it immediately; use Debug and a settings export first.

## Languages

The interface supports Czech, Slovak, English and German. A choice in `Settings → Language` is saved and the application restarts so that every menu and window is rebuilt. Since version 1.0.45, the new frozen instance starts with its own temporary Tcl/Tk data, preventing a missing `init.tcl` error after a language change.

## Top bar

The top bar contains the edit state, `GATE` and `ID1` through `ID4` indicators, PLAYOFF/LAPS switches, PROMO, date and time, lane A/B timers, sound stop and START. Red means an unavailable device or error, yellow means recovery is in progress and green means confirmed readiness. GATE belongs to the timing gate; ID1–ID4 belong to the independent display panels.

## Settings menu

The gear button opens competition setup, language, team count and generation, team naming, pre-round, third place, LAPS, ROBO, background and appearance, edit lock, loading and saving, countdown, timing, PROMO, USB, sounds, PDF exports, full screen, help, Debug and update checking. The lock protects direct bracket and result editing but does not block USB, LAPS, saving or exports.

## Competition setup

The guide walks through bracket creation, team naming, device verification, a confirmed test START and configuration saving. It is the recommended path before a new competition because it combines application setup, hardware checks and persistence in one controlled workflow.
