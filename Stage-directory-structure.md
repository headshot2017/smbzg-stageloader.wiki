***
A stage's directory structure:

```
└── SMBZ-G_Data
    └── StreamingAssets
        └── Stages
            └── Stage Name
                ├── thumbnail.png
                ├── loop.ogg
                ├── start.ogg
                ├── backgrounds
                │   └── default
                │       ├── background.json
                │       ├── background_0.png
                │       ├── background_1.png
                │       └── background_blurred.png
                │       ├── backgroundback_0.png
                │       ├── backgroundback_1.png
                │       └── backgroundback_blurred.png
                │       ├── crater.png
                │       └── ground_0.png
                │       └── ground_1.png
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
* `thumbnail.png`: Image file used as the thumbnail in the stage selection screen.
  * To take a thumbnail of your custom stage, press F4 to hide the GUI, press F12 to open StageLoader Editor and click 'Toggle character sprites'. Then go fullscreen with Alt+Enter and take a screenshot. Resize the screenshot to 640x360 and save as thumbnail.png
* `start.ogg`: The startup music track for the stage. This file is optional - it can be left out.
* `loop.ogg`: The looping music track for the stage.
* `backgrounds`: Folder containing all the backgrounds in the stage. 
* `sky`: Folder containing all the sky backgrounds in the stage, used in Air Movement Rushes.

## Background directory
The background of a stage. You can have more than one background in a single stage, and they're randomly chosen after an Air Movement Rush ends.
* `start.ogg`: Startup music track for this background. This file is optional - it can be left out.
* `loop.ogg`: Looping music track for this background. This file is optional - it can be left out.
* `backgroundback_x.png`: Animated "background back" sequence. Starts with `backgroundback_0.png` and cycles through `backgroundback_1.png`, `backgroundback_2.png` and so on, looping back to backgroundback_0. This is drawn behind every other asset. Typically used for a sky or horizon. To make a static background back, only `backgroundback_0.png` is needed.
* `backgroundback_blurred.png`: Blurred background-back image used for the 'treadmill' ground effect, during certain events like Ground Movement Rushes, clashes, or a character's Cinematic Rush. This file is optional - it can be left out.
* `background_x.png`: Animated background sequence. Starts with `background_0.png` and cycles through `background_1.png`, `background_2.png` and so on, looping back to background_0. Can be used for a waterfall animation, for example. To make a static background, only `background_0.png` is needed.
* `background_blurred.png`: Blurred background image used for the 'treadmill' ground effect, during certain events like Ground Movement Rushes, clashes, or a character's Cinematic Rush. This file is optional - it can be left out.
* `crater.png`: Crater sprite used after a Movement Rush ends. This file is optional - it can be left out.
* `ground_x.png`: Animated ground sprite sequence. Starts with `ground_0.png` and cycles through `ground_1.png`, `ground_2.png` and so on, looping back to ground_0. To make a static ground, only `ground_0.png` is needed.
* `ground_blurred.png`: Blurred ground image used for the 'treadmill' ground effect, during certain events like Ground Movement Rushes, clashes, or a character's Cinematic Rush. This file is optional - it can be left out.
* `background.json`: The JSON file for the background, containing parameters such as the sky color, background position offset, parallax scrolling values, etc. See the [background.json documentation](https://github.com/headshot2017/smbzg-stageloader/wiki/background.json-documentation) wiki page for more information

## Sky directory
The stage's sky, used in Air Movement Rushes.
* `cloud_x.png`: Collection of cloud particle sprites, `cloud_0.png`, `cloud_1.png`, `cloud_2.png` and so on. These are picked and spawned randomly during an Air Movement Rush. If there are no cloud_x.png images, the stage will use the default cloud sprites for the chosen sky prefab.
* `sky.json`: The JSON file for the sky, containing parameters such as the sky color, and the cloud particle prefab setting. See the [sky.json documentation](https://github.com/headshot2017/smbzg-stageloader/wiki/sky.json-documentation) wiki page for more information