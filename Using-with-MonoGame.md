## Installation

### Installation the NuGet package

To install **OpenVoiceSharp** via NuGet, [check here](https://github.com/realcoloride/OpenVoiceSharp/wiki/Getting%20Started#how-do-i-install-openvoicesharp).

Once that's done, you will notice that you can now use **OpenVoiceSharp**. However, you will also notice upon running that your game/app will crash due to the fact the libraries are not in the folder.

### Linking DLL files

Soon

## Usage

Now that you've linked the DLL files, lets start programming!

To begin, [create a MonoGame project if you havent](https://docs.monogame.net/articles/getting_started/index.html). Once that's done, we can now head into recording and sending.

### Recording & Sending

Here you have two choices. Either using the native [MonoGame Microphone's `GetData()` functions](https://docs.monogame.net/api/Microsoft.Xna.Framework.Audio.Microphone.html#Microsoft_Xna_Framework_Audio_Microphone_GetData_System_Byte___). 

No format conversion is needed (as its 16-bit PCM) but it forces you to record **atleast 100 ms of buffers**, which could introduce latency or other constraints. Which is why I recommend you use the `BasicMicrophoneRecorder` class to do the job.

The following samples are going to come from [`Game1.cs`](https://github.com/realcoloride/OpenVoiceSharpMonoGame/blob/main/Game1.cs).

> [!NOTE]  
> For simplicity's sake and for the Unity example aswell, I used [Steamworks SDK](https://partner.steamgames.com/doc/sdk) for the networking via the [`Facepunch.Steamworks`](https://wiki.facepunch.com/steamworks/). That behavior can of course be customized according to your needs.

```cs
// microphone rec
MicrophoneRecorder.DataAvailable += (pcmData, length) => {
    // if not connected or not talking, ignore
    if (!Connected) return;
    if (!VoiceChatInterface.IsSpeaking(pcmData)) return;

    // encode the audio data and apply noise suppression.
    (byte[] encodedData, int encodedLength) = VoiceChatInterface.SubmitAudioData(pcmData, length);

    // send packet to everyone (P2P)
    foreach (SteamId steamId in Profiles.Keys)
        SteamNetworking.SendP2PPacket(steamId, encodedData, encodedLength, 0, P2PSend.Reliable);
};
MicrophoneRecorder.StartRecording();
```

### Playing back

> [!TIP]
> Like I say for any other engine or app, I highly advise you use another thread than the main thread to do this for performance. But because this is meant to be a barebones boilerplate for you to implement, thus I have not considered crucial performance in mind, but the following example should be fast and efficient enough for most CPUs on the main thread.

The workflow should look a little bit like this:
```
Profile class containg Steam user
|_ Friend for the Steam user instance
|_ DynamicSoundEffectInstance per user
|_ Texture2D for the avatar
```
![image](https://github.com/realcoloride/OpenVoiceSharp/assets/108619637/c726fc35-3f1b-45e8-8b54-d64e1ce10826)

The `Profile` class contains those basic properties but they can be customized by your own class or workflow. The [`Profile.cs`](https://github.com/realcoloride/OpenVoiceSharpMonoGame/blob/master/Profile.cs) sample contains also a basic asynchronous way of loading the steam avatar into a `Texture2D` instance.

**Lets cover this via bullet points:**

#### Creating the audio playbacks

**To play back the audio we receive, we have 3 major questions to answer:**

1. How do I stream audio in MonoGame?
2. How do I supply PCM samples (voice data)?
3. How do I play back the samples?

soon

## Demo & conclusion

https://github.com/realcoloride/OpenVoiceSharpMonoGame/assets/108619637/fe38fcce-7f6f-451f-be2b-5b784ed650e2

Demo using a soundboard, but voice can be used aswell.

There you go! You should now be able to have fully integrated **OpenVoiceSharp** in no time. Remember to check the **barebone and example project in case you're lost [here](https://github.com/realcoloride/OpenVoiceSharpMonoGame)**.

