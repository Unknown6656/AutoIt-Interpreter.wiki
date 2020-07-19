# AutoIt Interpreter - An Overview

[⮨ Back to the Index](Home) | [➤ Installation Guide](Installation)

The main goals of this repository are:

1. Provide an platform-independent AutoIt Interpreter.
2. Be as closely-compatible with the original AutoIt3 Standard as possible.
3. Provide as much flexibility and extensibility as possible.

[TODO : elaborate]

## 1. Platform Independence

The AutoIt Interpreter is developed in C# and F# and is based on the [.NET Core Framework](https://dot.net). This means that the AutoIt Interpreter can target any Platform which also supports .NET. These are namely Microsoft Windows, Linux, MacOS, and Android.

Most of the actual development has been taking place on a Windows-Platform, however, it has also been briefly tested on Linux and MacOS X.

#### "Hello World!" Demonstration

Let the following be our AutoIt3 code:
```au3
ConsoleWrite("Hello World!" & @CRLF)
PrintOS()

Func PrintOS()
   ConsoleWrite(@OSTYPE & " (Version " & @OSBUILD & ")" & @CRLF)
EndFunc
```
This table lists the execution results:





# TODO : there is a weird bug on non-windows systems with the `Stopwatch`-class. All timings below are fucked.



| Execution Environment                     | Screenshot                          |
| ----------------------------------------- | ----------------------------------- |
| SciTE Editor (Ground Truth)               | ![](images/hello-world-scite.png)   |
| Windows CMD                               | ![](images/hello-world-windows.png) |
| Linux Mint 18 Sarah<br/>(Virtual Machine) | ![](images/hello-world-linux.png)   |
| Linux WSL (Ubuntu)                        | ![](images/hello-world-wsl.png)     |
| MacOS X Mojave<br/>(Virtual Machine)      | ![](images/hello-world-macos.png)   |

At this point, one might rightfully wonder why it takes **three to eight seconds** to run a simple 'Hello World'-script!?

This is answered quite easily:

1. Most of these screenshots haven been taken from Virtual Machines with limited processing power and resources.

2. By using the [command line option `-t`  (or `--telemetry`)](Usage) we can inspect why the interpreter takes this much time:

    ![](images/hello-world-telemetry.png)

    The relevant line is the following:

    ![](images/hello-world-telemetry-crop.png)

    In which we can see that the parser takes over 80% of the time with the **initialization**. This includes (but is not limited to) constructing the abstract syntax tree and building the Type-2 LR-Parser used to analyze and parse expressions.
    Once the parser has been constructed, the performance drastically improves.



## 2. Compatibility with the AutoIt3-Standard

This project tries to follow the official [AutoIt3 Language Specification](https://www.autoitscript.com/autoit3/docs/) as closely as possible, while trying to provide the maximum functionality to all target platforms.

Most core functions have been implemented for Windows, Linux and MacOS ([see this tracking issue](/unknown6656/AutoIt-Interpreter/issues/9)). Some functions like COM-, or GUI-functions will most likely only be implemented for Windows-based platforms due to the required access to Win32-API functions.

However, one future goal is to move away from Windows APIs towards cross-platform solutions - even if this might result in a loss of backwards compatibility.

The [Features page](Features) contains a more detailed enumeration of all currently implemented AutoIt3 constructs and features. You can also check out the current [implementation status](/unknown6656/AutoIt-Interpreter/projects/1) of the AutoIt Interpreter.

## 3. Extensibility of the AutoIt3 Interpreter

The Interpreter has been re-designed from the ground up with an early focus on extensibility. It therefore comes with a modular plugin system, allowing developers to create plugins which can provide the AutoIt Interpreter with custom macros, variables, native/built-in functions, directives, and custom syntax constructs.

The AutoIt Interpreter comes already shipped with some custom syntactic and functional extensions, the documentation of which can be found on the [extended features page](Extendended-Features).

Check out the [Extensibility page](Extensibility.md) for an explanation of the plugin system. If you want to create, we highly recommend you to read through the [tutorial for creating your own plugin](Tutorial-Create-Plugin).

