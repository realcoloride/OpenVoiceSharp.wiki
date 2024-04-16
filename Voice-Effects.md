# Introduction

_You've finally set up OpenVoiceSharp for your project, and now you want to add all kinds of cool effects to voices, but you have no idea where to start..._

Depending on the game engine or app you use, you can apply audio effects to the voice data you're getting. _In most examples, I try to show how you can do a simple reverb effect._

But come to realize, most effects you'll want to do require you at least a little bit of audio manipulation knowledge. In this article, I'll try to show some basic examples on how you can implement some common effects to your game or app. ***And no, I wont bore you with the annoying audio theory stuff.***

>[!TIP]
> **Voice effects can be crucial for the immersion of your game! So go crazy and test stuff out, audio manipulation is fun!**

## Walkie-Talkie effect

**Ever felt inspired by Phasmophobia's scary ambience and how cool it would be if your game had walkie-talkies? _I mean, you already have the voice._**

Here is a great tutorial by Sky Yurt on YouTube that shows how to do it in Unity in 30 seconds:
https://youtu.be/OB1tX52p_Eo

Of course, the effects are kind of same on engines like Godot. It basically boils down to:

- A high & low pass filter:
- * **High pass filter**: it will allow for high-frequency signals to pass through while attenuating low-frequency signals. This makes voices sound "clearer".
- * **Low pass filter**: it will allow for low-frequency signals to pass through while attenuating high-frequency signals. This makes voices sound muffled and distant.
- Some background noise:
- * Add a little bit of background noise to give it the _"radio feel"_. You can find these type of noises online or make your own using Audacity or any audio editing software.
- A few radio sound effects:
- * Up to you to decide which sound effects to choose, but you can use begin/end of communication or other sound effects online/make your own.

Combined, you should get a basic cool sounding walkie-talkie like effect.

## Voice Depth and "distance"

soon

# Conclusion

soon