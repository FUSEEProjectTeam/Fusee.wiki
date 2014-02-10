# Introduction
The Fusee Keyframe Animation, is a basic animation system that uses keyframes and interpolates the values betwenn 2 of them. We provide a linear interpolation, but it's possible to add other "Lerp functions"(interpolation functions). In this guide you'll see how to use this Animatiion System. We will use "KeyframeAnimationTest" to demonstrate the functionality.

## Using the KeyframeAnimation

### 1.
First of all make sure to say that you want to use the KyframeAnimation. This is simply done typing it on the top of your file. The correct Namespace is shown in the picture below.

![](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/using_Keyframe.jpg)

### 2.
The secon thing to do is: Create the channels that are are capable of containing several keyframes, and create an animation that is capable of containing one or several channels. The order you do this isn't important.

![](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/Animation_anlegen.jpg)

The 0 in the constructor is the Animation mode. There are 2 of them: **loop = 1 and repeat = 0**.

![](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/Channel Anlegen.jpg)

If youre Creating a channel it is important to say what kind of keyframe the channel can contain. Here it's float3 for _channel2 and float4 for _channel1.

### 3.
For a channel it's essentialy to know how he has to interpolate. This information is needed in the constructor. There exists a static Lerp Class that provides a basic set of linear interpolations. You can choose one of these or make a new one. If you want to make a new interpolation just look for the lerp Class in Components.Keyframeanimation. Be careful the method signature has to be the same as for the linear interpolation.

![](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/Channel_initialisieren.jpg)

The second value in the constructor generates a new keyframe in the channel with the time 0 and the given value.

### 4.
## Hints
* This animation system provides the basics!
* Theres no bone animation.
* For complex animations the SceneManagment is a handy tool it provides a hierarchy system (e.g. bending of an arm).