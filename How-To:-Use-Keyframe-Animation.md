# Introduction
The Fusee Keyframe Animation, is a basic animation system that uses keyframes and interpolates the values betwenn 2 of them. We provide a linear interpolation, but it's possible to add other "Lerp functions"(interpolation functions). In this guide you'll see how to use this Animatiion System. We will use "KeyframeAnimationTest" to demonstrate the functionality.

## Using the KeyframeAnimation

### 1.
First of all make sure to say that you want to use the KyframeAnimation. This is simply done typing it on the top of your file. The correct Namespace is shown in the picture below.

![](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/using_Keyframe.jpg)

### 2.
The secon thing to do is: Create the channels that are are capable of containing several keyframes, and create an animation that is capable of containing one or several channels. The order you do this isn't important.

![NOTICE: The 0 in the constructor is the Animation mode!](https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/Animation_anlegen.jpg)

## Hints
* This animation system provides the basics!
* Theres no bone animation.
* For complex animations the SceneManagment is a handy tool it provides a hierarchy system (e.g. bending of an arm with).