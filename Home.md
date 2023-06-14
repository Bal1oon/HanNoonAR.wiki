# HanNOON Wiki

## Introduction
HanNOON is an android application that helps users find out what stores sell
In the past, in order to choose a restaurant in a food alley when many restaurants are gathered, we had to walk around or search through web search and read the text.
But, if we use what we are trying to make, we can identify the restaurant’s representative menu and rating at a glance through the 3D model.
And we can be guided in front of the restaurant by following the 3D model.

## Diagram
<img width="400" alt="스크린샷 2023-06-14 오후 11 57 16" src="https://github.com/Bal1oon/HanNoonAR/assets/74820505/017ce242-c346-44be-8239-58a13cad5908">

## Pipeline of Implementation
<img width="400" alt="스크린샷 2023-06-15 오전 12 15 46" src="https://github.com/Bal1oon/HanNoonAR/assets/74820505/0a53a4fa-7fd8-461c-b6ef-841681294edf">

* Key Feature
  * 3D model of Food
  * AR Navigation
 

* Description
  * If we go to the food alley, there are many restaurants in a line. We can’t figure out where and what kind of food is at a glance. Even if we come to the front of the restaurant, we can’t know representative menu or evaluation of the restaurant by looking at the exterior.

    We want to grasp the representative of the store at a glance without searching.

    This application shows the signature menu of each restaurant in a 3D model when you put several signs on the camera screen from a long distance.

**Expected result** \
<img width="412" alt="그림1" src="https://github.com/Bal1oon/HanNoonAR/assets/74820505/edc5e096-a9b4-4c67-9185-d7c5efdbe56f">

* Implementation Tools
  * Metashape
  * Blender
  * Vuforia 10.15.4
  * Unity 2021.3.9f1

<img width="400" alt="스크린샷 2023-06-14 오후 11 57 16" src="https://github.com/Bal1oon/HanNoonAR/assets/74820505/846c799a-507e-4c68-8bc6-e649c682b8a7">

## Installation
**1. Download APK**
* Download the APK file, HanNoon.apk from the [HanNoonAR](https://github.com/Bal1oon/HanNoonAR)

**2. Unity**
* Download Unity.
* Download Unity.
* Download the files from the GitHub repository at [HanNoonAR](https://github.com/Bal1oon/HanNoonAR)
* Launch Unity and execute the Unity packages among the downloaded files.
* In Unity, go to File > Build Settings > Select Android (Platform) > Switch Platform.
* Configure Player Settings:
    * Select 'Android' under the Player Settings.
    * Other Settings > Rendering > Texture compression format > select ETC
    * Other Settings > Rendering > Normal Map Encoding > select XYZ
    * Other Settings > Identification > Minimum API Level > select 26
    * Other Settings > Configuration > Scripting Backend > select IL2CPP
    * Other Settings > Configuration > Target Architectures > unselect ARMv7 and select ARM64
* File > Build And Run

> Requirement<br>
> - Android Device<br>
>     - Minimum API Level: Over Android 8.0 'Oreo' (API level 26)<br>
>     - RAM: Recommended at least 3GB<br>
>     - Storage: Recommended at least 1GB free storage

* Demo \
[Youtube Link](https://youtu.be/T9HdDWO9Pvk)

