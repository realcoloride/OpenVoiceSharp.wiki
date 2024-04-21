|Game Engine|Native* recording format|Native* recording sample rate|Playback format|Source|Wiki link|
|-|-|-|-|-|-|
|**Godot Engine**|Stereo float32 PCM as Vector2[] array (for the left and right channels)|Depends on the project's driver settings, which can impact the audio quality|Stereo float32 PCM as Vector2 (for the left and right channels)|[`AudioEffectCapture` class](https://docs.godotengine.org/en/latest/classes/class_audioeffectcapture.html#description)|[Using with Godot Engine](https://github.com/realcoloride/OpenVoiceSharp/wiki/Using-with-Godot-Engine)|
|**Unity**|Stereo float32 PCM as float[] array|Variable\*\*|Stereo float32 PCM as float[] array at any rate|[`AudioClip.SetData()` function](https://docs.unity3d.com/ScriptReference/AudioClip.SetData.html)|[Using with Unity](https://github.com/realcoloride/OpenVoiceSharp/wiki/Using-with-Unity)
|**MonoGame**|16 bit PCM byte array but with a minimum buffer of 100ms|Variable depending on the microphone|16 bit PCM byte array|[`Microphone` class](https://docs.monogame.net/api/Microsoft.Xna.Framework.Audio.Microphone.html#Microsoft_Xna_Framework_Audio_Microphone_GetSampleDuration_System_Int32_) & [`DynamicSoundEffectInstance` class](https://docs.monogame.net/api/Microsoft.Xna.Framework.Audio.DynamicSoundEffectInstance.html#Microsoft_Xna_Framework_Audio_DynamicSoundEffectInstance_SubmitBuffer_System_Byte___System_Int32_System_Int32_)|[Using with MonoGame](https://github.com/realcoloride/OpenVoiceSharp/wiki/Using-with-MonoGame)
|**FNA**|16 bit PCM byte array with a minimum buffer of 100ms|Forced 44100Hz, no fall back or native resampling|16 bit PCM byte array or float32 array|[`Microphone` class](https://github.com/FNA-XNA/FNA/blob/master/src/Audio/Microphone.cs) & [`DynamicSoundEffectInstance` class](https://github.com/FNA-XNA/FNA/blob/master/src/Audio/DynamicSoundEffectInstance.cs)|[Using with FNA](https://github.com/realcoloride/OpenVoiceSharp/wiki/Using-with-FNA)
|**Other**|Variable\*\*|Variable\*\*|Variable\*\*|Variable\*\*, check the wiki page|[Using anywhere else](https://github.com/realcoloride/OpenVoiceSharp/wiki/Using-anywhere-else)

---
*_Native meaning the native way of recording the microphone data from the game engine, so not using the `BasicMicrophoneRecorder` class._

\*\*_Variable depending on the target engine/app, but **using `BasicMicrophoneRecorder` to record is recommended and will always match [the correct format](https://github.com/realcoloride/OpenVoiceSharp/wiki/Getting%20Started#format), which is based on NAudio.**_

? _means that I have not worked on it/found out yet._