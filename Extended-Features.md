# Reference of Extended (Non-Standard) Features

[⮜ Usage](Features) | [⮨ Back to the Index](Home) | [➤ Extensibility](Extensibility)

This article provides a general overview of features of the AutoIt-Interpreter which are not part of the official AutoIt standard. These features include:

- [Syntax Additions](#syntax-additions)
- [File Resolving](#file-resolving)
- [Telemetry](#telemetry)
- [Interactive mode](#interactive-mode)
- [View-only mode](#view-only-mode)
- [Functions and APIs](#functions-and-apis)
- [Macros](#macros)

[TODO : add anchor links to items above]



## Syntax Additions

[TODO]

## File Resolving

## Telemetry

## Interactive mode

<video src="images/interactive-shell.mp4"></video>

## View-only mode

## Functions and APIs

The Interpreter has a set of non-standard functions and APIs, which can be accessed using simple function calls.
Refer to [this article for an overview of all functions and their usage.](Functions-Overview)

## Macros

The following table contains an overview of all non-standard macros 

| Macro name   | Description / Value                                          |
| ------------ | ------------------------------------------------------------ |
| `@ESC`       | A string consisting only of the control character `0x1b` (`ESC`) |
| `@VTAB`      | A string consisting only of the control character `0x0b` (`VT`) |
| `@NUL`       | A string consisting only of the control character `0x00` (`NUL`) |
| `@DATE`      | The current localized date formatted as `YYYY-MM-DD`         |
| `@DATE_TIME` | The current localized date and time formatted as `YYYY-MM-DD HH:MM:SS.FFFFFF` |
| `@E`         | The constant value `e = 2.7182818284590451`.                 |
| `@NL`        | A platform-dependent string consisting of the either the characters `0x0d,0x0a` (`CR`,`LF`) on Windows-like operating systems, or `0x0a` (`LF`) on Unix-like systems. |
| `@PHI`       | The constant value `φ = 1.618033988749894848204586834`.      |
| `@PI`        | The constant value `π = 3.1415926535897931`.                 |
| `@TAU`       | The constant value `τ = 6.28318530717959`.                   |



## [TODO]

[TODO]