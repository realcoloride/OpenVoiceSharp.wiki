# Introduction

Creating a dependency linker project can be useful to get all the required DLL files to compile and use your project. In this short tutorial, I will proceed to make a sample project that will contain our DLLs according to our needs.

## On NET 6.0

### Setting up

First of, start by creating a console project and install the **OpenVoiceSharp** NuGet package ([instructions here](https://github.com/realcoloride/OpenVoiceSharp/wiki/Getting%20Started#how-do-i-install-openvoicesharp)).

>[!TIP]
>You will only need this project in order to **install & update the package**. Nothing else should be required.

Next, in the `Program.cs` file, write barebone code that looks like this:

![image](https://github.com/realcoloride/OpenVoiceSharp/assets/108619637/406d58f0-1b16-4bd1-87e8-c0156cfa2af7)

And proceed to run the program.

![image](https://github.com/realcoloride/OpenVoiceSharp/assets/108619637/dd173a42-b55a-4c7e-9fba-9f7242a59d64)

### Linking the extra DLLs

Here you will get the following DLL import error:
![image](https://github.com/realcoloride/OpenVoiceSharp/assets/108619637/6cc5a20c-3441-4632-a610-b5f2295659da)

**This means you do not have the required DLLs.** 

>[!WARNING]
>You need to find the DLLs individually in the linker project, then you can use them in your game engine or app **where your game or app is running.**
>If these DLLs files are not already present, make sure to copy them in your the linker's project folder **AND in your game engine or app**.

The following files are:
|DLL file name|Path|
|-|-|
|`All NAudio DLLs`|/bin/Debug/net6.0/NAudio.*.dll|
|`OpenVoiceSharp.dll`|/bin/Debug/net6.0/OpenVoiceSharp.dll|
|`RNNoise.NET.dll`|/bin/Debug/net6.0/RNNoise.NET.dll|
|`OpusDotNet.dll`|/bin/Debug/net6.0/OpusDotNet.dll|
|`opus.dll`|/bin/Debug/net6.0/runtimes/win-x64/opus.dll|
|`rnnoise.dll`|/bin/Debug/net6.0/runtimes/win-x64/rnnoise.dll|
|`WebRtcVad.dll`|X:/Users/[user]/.nuget/packages/webrtcvadsharp/[version]/build/win-x64/WebRtcVad.dll|
|`WebRtcVadSharp.NET.dll`|/bin/Debug/net6.0/WebRtcVadSharp.dll|

If the following DLL is already present, you do not need to copy it.

The target folder **where your game or app is running** should look like this (if `opus.dll` and `rnnoise.dll` is located in `/runtimes/win-x64/native`):

![image](https://github.com/realcoloride/OpenVoiceSharp/assets/108619637/8e3c2639-794c-4203-995c-34b1dc6709bc)

or this:

![image](https://github.com/realcoloride/OpenVoiceSharp/assets/108619637/81c09cf7-5221-43c1-9b4d-dd405b52151f)

(For the Godot Engine example, the rest being located in `.godot\mono\temp\bin\Debug`)

>[!TIP]
>Some game engines like the Godot Engine do not have the runtime DLLs located in a specific folder, instead they should be directly bundled in the project files and where the game is ran.

## On NET Standard 2.1

soon