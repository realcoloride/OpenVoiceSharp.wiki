> [!TIP]
> Even though you can interact with the Godot part using GDScript (such as the multiplayer), I highly recommend you use C# to do all the voice chat manipulation for performance sake.

Before we begin, make sure you've got the C# (Mono) version of Godot. Once that's done, you can proceed to installing the package.

## Installation

### Installing the NuGet package

To install **OpenVoiceSharp**, you need to first of open a terminal in the folder containing your project and type:
```bash
dotnet add package openvoicesharp
```

Once that's done, you will notice that you can now use **OpenVoiceSharp**. However, you will also notice upon running that your game/app will crash due to the fact the libraries are not in the folder.

### Linking DLL files

For that, you need to make sure you have the library files in the same folder as your project, but first, build your .NET project. It can be done through Visual Studio (or Code) or the CLI.

The following files are (replace with Release if needed):
|DLL file name|Path|
|-|-|
|`OpusDotNet.dll`|/.godot/mono/temp/bin/Debug/OpusDotNet.dll|
|`RNNoise.NET.dll`|/.godot/mono/temp/bin/Debug/RNNoise.NET.dll|
|`WebRtcVadSharp.dll`|/.godot/mono/temp/bin/Debug/WebRtcVadSharp.dll|
|`opus.dll`|/.godot/mono/temp/bin/Debug/runtimes/windows-x64/opus.dll|
|`rnnoise.dll`|/.godot/mono/temp/bin/Debug/runtimes/windows-x64/rnnoise.dll|
|`WebRtcVad.dll`|/Users/[user]/.nuget/packages/webrtcvadsharp/[version]/lib/netstandard2.0/WebRtcVadSharp.dll|

> [!WARNING]  
> You need to also make sure those files are present where your game is built & ran. If you need, you can use a batch file to automate the process.

Once this out of the way, edit your `.csproj` file and add the following line to the `<PropertyGroup>`:
```xml
<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies> 
```

***This is pretty annoying, I know. But I have not found an alternative so far.***

## Usage

Now that you've done the first annoying part, lets take a break from the annoying stuff and start programming!

To begin, make sure to create a C# file containing a node or singleton able to manage the voice aspect of things. **A barebone and example project can be found [here](https://github.com/realcoloride/OpenVoiceSharpGodot)**.

### Recording

Here you have two choices. Either using the capture and recorder classes and deal with the annoying stuff (just remember to make sure to convert in the [right format later](https://github.com/realcoloride/OpenVoiceSharpGodot)), or use the `BasicMicrophoneRecorder` class that does the job for ya.

For simplicity's sake, I've preferred to use `BasicMicrophoneRecorder`, but using the built in Godot stuff is a viable option. I recommend you check out how [another package does it (OLD but works)](https://github.com/ikbencasdoei/godot-voip/blob/master/addons/godot-voip/gdnative/src/voice_instance/mic.rs); it should not be that hard to use. 

**Again, remember to use [the right format](https://github.com/ikbencasdoei/godot-voip/blob/master/addons/godot-voip/gdnative/src/voice_instance/mic.rs) and to convert to 16 bit PCM to encode, and to store a float[] or byte[] array that will contain your buffer for memory efficiency depending on what you're doing.**

The following samples are going to come from [`VoiceChatManager.cs`](https://github.com/realcoloride/OpenVoiceSharpGodot/blob/main/VoiceChatManager.cs).

> [!NOTE]  
> For simplicity's sake, I used the default Godot basic ENet high level multiplayer to handle this job. But as shown, this event callback is not called in the main thread meaning that it must be queued for the main thread to process and send. That behavior can of course be customized according to your needs.

```cs

// microphone rec
MicrophoneRecorder.DataAvailable += (pcmData, length) => {
	// if not connected or not talking, ignore
	if (!Connected) return;
	if (!VoiceChatInterface.IsSpeaking(pcmData)) return;

	// encode the audio data and apply noise suppression.
	// you cannot call RPC if its not the main thread, so we queue it.
	QueuedData.Add(VoiceChatInterface.SubmitAudioData(pcmData, length));
};

MicrophoneRecorder.StartRecording();
```


### Playing back

> [!TIP]
> I highly advise you use another thread than the main thread to do this for performance. But because this is meant to be a barebones boilerplate for you to implement, thus I have not considered crucial performance in mind, but the following example should be fast and efficient enough for most CPUs. 
> Though, the memory efficiency could be better as the float samples buffer per player/peer could be pre-allocated and stored somewhere else like in a dictionary.

The workflow should look a little bit like this:
```
VoiceChatManager node
|_ AudioStreamPlayer for each peer with as stream the continuous playback
```

**Lets cover this via bullet points:**

#### Creating the audio playbacks

Without going too much into detail (check the docs if you need), I am creating an audio stream player that gets assigned an AudioStreamGenerator at the 48000Hz with a buffer length of 6 total frames (of 20 ms). _You can increase this depending on the CPU usage/performance you're getting._


I also assign it to the Bus VC, that I will get into later, that will allow us to apply real time effects. 
**Also make sure set autoplay to true to constantly play back the samples you're getting.**

```cs

	public void CreateStreamPlayer(long id) {
		AudioStreamPlayer streamPlayer = new() {
			Name = id.ToString(),
			Stream = new AudioStreamGenerator() { 
				MixRate = 48000, 
				BufferLength = 0.02f * 60.0f // increase if needed
			},
			Autoplay = true,
			Bus = "VC" // you can change it to what you want
		};

		AddChild(streamPlayer);
		streamPlayer.Play();
	}

```

Here I (along with in other places), when someone connects or for when you connect, to create both new and old players (including yourself) streams to receive audio.
```cs

		Multiplayer.PeerConnected += (id) => {
			CreateStreamPlayer(id);
		};

		Multiplayer.PeerDisconnected += (id) => {
			if (!HasNode(id.ToString())) return;

			RemoveChild(GetNode(id.ToString()));
		};

		Multiplayer.ConnectedToServer += () => {
			Connected = true;

			int[] previousPeers = Multiplayer.GetPeers();
			for (int i = 0; i < previousPeers.Length; i++) {
				CreateStreamPlayer(previousPeers[i]);
			}

			SetStatus("Connected");
		};
```

#### Decode the data and playback

For this example, since I record in stereo as Godot takes in float32 PCM only, here is a basic loopback example that converts the 16 bit PCM data into float32 then gets pushed into Vector2 in the stream's playback.

```cs

		// decode data
		(byte[] decodedData, int decodedLength) = VoiceChatInterface.WhenDataReceived(encodedData, encodedLength);

		AudioStreamPlayer streamPlayer = GetNode(senderId.ToString()) as AudioStreamPlayer;
		var playback = streamPlayer.GetStreamPlayback() as AudioStreamGeneratorPlayback;

		if (playback.GetFramesAvailable() < 0) return;

		// step 1, convert to float32
		float[] samples = new float[decodedLength / 2]; // half it
		VoiceUtilities.Convert16BitToFloat(decodedData, samples);

		// step 2, convert to vector2
		Vector2 sample;

		for (int i = 0; i < samples.Length; i += 2) {
			sample.X = samples[i];
			sample.Y = samples[i + 1];

			playback.PushFrame(sample);
		}
```

#### Toggling noise suppression and bus effects

```cs

		// create reverb effect 
		int reverbBusIdx = AudioServer.BusCount;
		AudioServer.AddBus(reverbBusIdx);
		AudioServer.AddBusEffect(reverbBusIdx, new AudioEffectReverb(), 0);
		AudioServer.SetBusName(reverbBusIdx, "VC");
		AudioServer.SetBusEffectEnabled(reverbBusIdx, 0, false);

		ReverbBox.Toggled += (toggled) => {
			AudioServer.SetBusEffectEnabled(reverbBusIdx, 0, toggled);
		};
```

Here it is pretty straightforward, I make a new Bus that adds the reverb effect (this of course can be premade in the editor or made with code like in here) along with toggling it when the box is toggled.

The sample logic can be applied for any kind of effects you wish to make, for instance, if you make proximity chat and your players are in an echoey room, you can implement the Reverb effect shown here, ***or for example, if you make something like a walkie-talkie for a horror game, you could pretty much do the same, however I did not try to figure out the effects to use and their settings to reach such effect.***

## Demo & Conclusion 

https://github.com/realcoloride/OpenVoiceSharpGodot/assets/108619637/6d7da954-fd32-4d26-85e2-d5fff8e9e540

There you go! You should now be able to have fully integrated **OpenVoiceSharp** in no time. Remember to check the **barebone and example project in case you're lost [here](https://github.com/realcoloride/OpenVoiceSharpGodot)**.