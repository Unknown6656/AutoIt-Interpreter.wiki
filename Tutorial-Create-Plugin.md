# Tutorial - Creating a Plugin/Extension

[⮜ Extensibility](Extensibility) | [⮨ Back to the Index](Home) | [➤ Contributing](Contributing)

_Note: If you want to create a language pack for the Interpreter, check out the [previous article about the Interpreter's extensibility](Extensibility)._

This page explains how the AutoIt Interpreter may be extended using custom plugins.
[TODO]

## Plugin Providers

Plugin providers are assembly files (`.dll` or `.exe`) which define a set of classes which implement a standardized interface. When starting the AutoIt Interpreter, the internal plugin loader module searches for all `.dll`s in the `plugin/`-directory and instantiates the defined classes.
The following steps describe how a plugin provider is created:

1. Download the newest version of the AutoIt Interpreter from [the release page](https://github.com/Unknown6656/AutoIt-Interpreter/releases) or build the Interpreter from the source cloned code. The following tutorials assume that the Interpreter has been downloaded to `C:/Programs/AutoIt3/`.

2. Start Visual Studio and click **Create a new .NET Core project**. Select a **class library** as the project type. The language can be C#, F#, VB.NET or any .NET Core-compatible language. The following steps assume the C# language.
    <img src="images/tutorial-plugins-1.png" height="400"/>

3. Click on **Next** and give the plugin a (recognizable) name.
    <img src="images/tutorial-plugins-2.png" height="400"/>

4. Click again on **Next** and select **.NET Core 5.0** (or above) as the target framework. Click on **Finish** to create the project.

5. Inside the **Solution Explorer**, go to your project file (e.g. `MyAutoIt3Plugin`) and open the XML representation of the project file using a double click.
    ![](images/tutorial-plugins-3.png)

6. Replace the existing XML code with the following:
    ```xml
    <Project Sdk="Microsoft.NET.Sdk">
        <PropertyGroup>
            <TargetFramework>net5.0</TargetFramework>
            <Nullable>enable</Nullable>
            <OutDir><!--
                Replace this comment with the path to the "plugin/"-directory of the AutoIt Interpeter
                downloaded from https://github.com/Unknown6656/AutoIt-Interpreter/releases.
                This tutorial assumes the path to be "C:/Programs/AutoIt3/plugin/".
            --></OutDir>
            <LangVersion>preview</LangVersion>
            <Deterministic>true</Deterministic>
            <PublishTrimmed>true</PublishTrimmed>
            <AutoGenerateBindingRedirects>false</AutoGenerateBindingRedirects>
            <ProduceReferenceAssembly>false</ProduceReferenceAssembly>
            <GenerateSerializationAssemblies>Auto</GenerateSerializationAssemblies>
            <DisableWinExeOutputInference>true</DisableWinExeOutputInference>
            <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
            <AppendRuntimeIdentifierToOutputPath>false</AppendRuntimeIdentifierToOutputPath>
            <SatelliteResourceLanguages>en</SatelliteResourceLanguages>
        </PropertyGroup>
        <ItemGroup>
          <Reference Include="autoit3">
            <HintPath><!--
                Replace this comment with the path to the "autoit3.dll"-file of the AutoIt Interpeter
                downloaded from https://github.com/Unknown6656/AutoIt-Interpreter/releases.
                This tutorial assumes the path to be "C:/Programs/AutoIt3/autoit3.dll".
            --></HintPath>
          </Reference>
        </ItemGroup>
    </Project>
    ```

7. Open the existing `Class1.cs` file or a new class file using **Add > New Item > Class**. You may rename the code file e.g. to `Plugin.cs`. Replace the existing C# code with the following lines:
    ```csharp
    using Unknown6656.AutoIt3.Extensibility;
    
    [assembly: AutoIt3Plugin]
    ```
    These lines indicate that the plugin loader shall inspect the generated `.dll` plugin file and search for compatible plugin providers.

8. Click on **Compile Project**.

You now have an empty `.dll`, which will be accepted by the AutoIt Interpreter as a valid plugin provider. Please refer to the following sections for the creation of custom functions, macros, and syntaxes.



## Custom Functions

## Custom Macros

## Custom Include Resolvers

## Custom `#pragma` Preprocessors

## Custom Directives

## Custom Syntaxes

[TODO]

