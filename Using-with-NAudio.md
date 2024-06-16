# Introduction

The following page will show you how to handle a simple voice playback feed for **OpenVoiceSharp** using **[NAudio](https://github.com/naudio/NAudio)**; a popular free .NET audio playback and workstation library completely written in C#. 

>[!WARNING]
>**This part will not cover recording microphone data or effects, but simply how to buffer the PCM samples (voice data) to play back.**

# How to Playback samples

To play back PCM samples, NAudio takes in `byte[]` PCM adjustable bit depth & sample rate data. 

The following examples are going to come out of the [`AudioManager.cs`](https://github.com/realcoloride/OpenVoiceSharpSteamworks/blob/master/AudioManager.cs) file of the [agnostic console example](https://github.com/realcoloride/OpenVoiceSharpSteamworks/).

## Creating the source and playback

First of, we create the audio source for our player and then we store it in a dictionary:

```cs
private static NAudio.Wave.WaveFormat NAudioWaveFormat = new(VoiceChatInterface.SampleRate, 16, 2); // stereo 16 bit 48kHz

...

private static void CreateWaveOut(SteamId steamId)
{
	if (WaveOuts.ContainsKey(steamId)) return;

	BufferedWaveProvider bufferedWaveProvider = new(NAudioWaveFormat);
	DirectSoundOut waveOut = new();

	bufferedWaveProvider.DiscardOnBufferOverflow = true;
	bufferedWaveProvider.ReadFully = true;

	waveOut.Init(bufferedWaveProvider);
	waveOut.Play();

	WaveOuts.TryAdd(steamId, new(bufferedWaveProvider, waveOut));
}
```

As shown, the `BufferedWaveProvider` class here will handle the work for the PCM buffering and will act as a source for our `DirectSoundOut` playback.

## Supplying the data

```cs
case PlaybackBackend.NAudio:
	// get playback and queue samples
	var (bufferedWaveProvider, _) = GetAudioPlayback(steamId);

	// add samples
	bufferedWaveProvider.AddSamples(data, 0, length);
	break;
```

In the following sample of code, I grab the audioSource (`BufferedWaveProvider`) and I write the incoming data along with its decoded length.