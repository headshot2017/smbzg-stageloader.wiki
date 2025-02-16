***
A stage's directory structure:

```
└── SMBZ-G_Data
    └── StreamingAssets
        └── Stages
            └── Stage Name
                ├── loop.ogg
                ├── start.ogg
                ├── backgrounds
                │   └── default
                │       ├── background.json
                │       ├── background_0.png
                │       ├── backgroundback.png
                │       ├── crater.png
                │       └── ground.png
                │       └── ground_blurred.png
                └── sky
                    └── default
                        ├── cloud_0.png
                        ├── cloud_1.png
                        ├── cloud_2.png
                        └── sky.json
```
***

## Root stage directory
* `start.ogg`: The startup music track for the stage. This file is optional - it can be left out.
* `loop.ogg`: The looping music track for the stage.
* `backgrounds`: Folder containing all the backgrounds in the stage. 
* `sky`: Folder containing all the sky backgrounds in the stage, used in Air Movement Rushes.

## Background directory
The background of a stage. You can have more than one background in a single stage, and they're randomly chosen after an Air Movement Rush ends.
* `start.ogg`: Startup music track for this background. This file is optional - it can be left out.
* `loop.ogg`: Looping music track for this background. This file is optional - it can be left out.
* `backgroundback.png`: Background "back". This image is drawn behind every other asset. Typically used for a sky or horizon.
* `background_x.png`: Animated background sequence. Starts with `background_0.png` and cycles through `background_1.png`, `background_2.png` and so on, looping back to background_0. Can be used for a waterfall animation, for example. To make a static background, only `background_0.png` is needed.
* `crater.png`: Crater sprite used after a Movement Rush ends. This file is optional - it can be left out. (currently unused)
* `ground.png`: The default ground image.
* `ground_blurred.png`: Blurred ground image used for the 'treadmill' ground effect, during certain events like Ground Movement Rushes, clashes, or a character's Full Stun Strike cinematic. This file is optional - it can be left out.
* `background.json`: The JSON file for the background, containing parameters such as the sky color, background position offset, parallax scrolling values, etc. See the [background.json documentation](https://github.com/headshot2017/smbzg-stageloader/wiki/background.json-documentation) wiki page for more information

## Sky directory
The stage's sky, used in Air Movement Rushes.
* `cloud_x.png`: Collection of cloud particle sprites, `cloud_0.png`, `cloud_1.png`, `cloud_2.png` and so on. These are picked and spawned randomly during an Air Movement Rush. If there are no cloud_x.png images, the stage will use the default cloud sprites for the chosen sky prefab.
* `sky.json`: The JSON file for the sky, containing parameters such as the sky color, and the cloud particle prefab setting. See the [sky.json documentation](https://github.com/headshot2017/smbzg-stageloader/wiki/sky.json-documentation) wiki page for more information