# AutoIt Interpreter - An Overview

[⮨ Back to the Index](wiki/Home.md) | [➤ Installation Guide](wiki/2-installation.md)

The main goals of this repository are:

1. Provide an platform-independent AutoIt Interpreter.
2. Be as closely-compatible with the original AutoIt3 Standard as possible.
3. Provide as much flexibility and extensibility as possible.

[TODO : elaborate]

## 1. Platform Independence

The AutoIt Interpreter is developed in C# and F# and is based on the [.NETCore Framework](https://dot.net). This means that the AutoIt Interpreter can target any Platform, which .NET also supports. These are namely Microsoft Windows, Linux, Apple MacOS, and Android.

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

| Execution Environment       | Screenshot                          |
| --------------------------- | ----------------------------------- |
| SciTE Editor (Ground Truth) | ![](images/hello-world-scite.png)   |
| Windows CMD                 | ![](images/hello-world-windows.png) |
| Linux Mint 18 Sarah         | ![](images/hello-world-linux.png)   |
| Linux WSL (Ubuntu)          | ![](images/hello-world-wsl.png)     |
| MacOS X Mojave              | ![](images/hello-world-macos.png)   |

At this point, one might rightfully wonder why it takes **three to eight seconds** to run a simple 'Hello World'-script!?

This is answered quite easily:

1. Most of these screenshots haven been taken from Virtual Machines with limited processing power and resources.

2. By using the [command line option `-t`  (or `--telemetry`)](wiki/3-usage.md) we can inspect why the interpreter takes this much time:

    ![](images/hello-world-telemetry.png)

    The relevant line is the following:

    ![](images/hello-world-telemetry-crop.png)

    In which we can see that the parser takes over 80% of the time with the **initialization**. This includes (but is not limited to) constructing the abstract syntax tree and building the Type-2 LR-Parser used to analyze and parse expressions.
    Once the parser has been constructed, the performance drastically improves.



## 2. Compatibility with the AutoIt3-Standard

This project tries to follow the official [AutoIt3 Language Specification](https://www.autoitscript.com/autoit3/docs/) as closely as possible, while trying to provide the maximum functionality to all target platforms.

Most core functions have been implemented for Windows, Linux and MacOS ([see this tracking issue](/unknown6656/AutoIt-Interpreter/issues/9)). Some functions like COM-, or GUI-functions will most likely only be implemented for Windows-based platforms due to the required access to Win32-API functions.

However, one future goal is to move away from Windows APIs towards cross-platform solutions - even if this might result in a loss of backwards compatibility.

The [Features page](wiki/4-features.md) contains a more detailed enumeration of all currently implemented AutoIt3 constructs and features. You can also check out the current [implementation status](/unknown6656/AutoIt-Interpreter/projects/1) of the AutoIt Interpreter.

## 3. Extensibility of the AutoIt3 Interpreter

The Interpreter has been re-designed from the ground up with an early focus on extensibility. It therefore comes with a modular plugin system, allowing developers to create plugins which can provide the AutoIt Interpreter with custom macros, variables, native/built-in functions, directives, and custom syntax constructs.

The AutoIt Interpreter comes already shipped with some custom syntactic and functional extensions, the documentation of which can be found on the [extended features page](wiki/5-features-extended.md).

Check out the [Extensibility page](wiki/6-extensibility.md) for an explanation of the plugin system. If you want to create, we highly recommend you to read through the [tutorial for creating your own plugin](7-tutorial-create-plugin.md).


<!--

### Built-in extensions

[TODO]
### Custom extensions/plugins
[TODO]

The AutoIt3 Interpreter is designed to be modular and can be extended in multiple ways:

#### 1) Language packs
If you wish to add a new language pack to the interpreter, create a new JSON file and name it `lang-xx.json`, where `xx` is the two-digit country/language code.
The JSON file must contain the `"meta"`- and `"strings"`-sections as follows:
```json
{
    "meta": {
        "code": "xx",
        "name": "my_language",
        "beta": true
    },
    "strings": {
        /* ... */
    }
}
```
Save the JSON language pack file to the folder `lang/` in order for them to be used by the Interpreter.
The language pack can be used as follows:
```bash
$ autoit3 -l xx [....]
```

A list of all required strings for a complete JSON language pack can be found inside existing language packs.

#### 2) Parser extensions
[TODO]

#### 3) Include resovlers
[TODO]

-->
