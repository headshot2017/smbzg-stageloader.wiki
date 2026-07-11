***
This file contains all the settings for a background.

NOTE: For an easy way to edit these values, go to your custom stage in-game and press F12 to open the StageLoader Editor.

The structure of a typical `background.json` is as follows:
```
{
	"SkyColor": [32, 64, 32],

	"BackgroundBack_AnimationSpeed": 0.1,
	"BackgroundBack_Position": [0, 0],
	"BackgroundBack_ParralaxSpeedX": 1,
	"BackgroundBack_ParralaxSpeedY": 1,
	"BackgroundBack_TextureFilter": false,
	"BackgroundBack_PixelsPerUnit": 100,

	"Background_AnimationSpeed": 0.12,
	"Background_Position": [0, 0.79],
	"Background_Spacing": 0,
	"Background_ParralaxSpeedX": 0.8,
	"Background_ParralaxSpeedY": 0,
	"Background_TextureFilter": false,
	"Background_PixelsPerUnit": 33,

	"Ground_AnimationSpeed": 0.1,
	"Ground_Position": [0, -5.4],
	"Ground_TextureFilter": false,
	"Ground_PixelsPerUnit": 31,

	"Crater_Mode": 1,
	"CustomCrater_Filter": false,

	"Disable_AirMovementRush": false
}
```
***

* `SkyColor`: RGB color of the sky. Numbers between 0-255.

* `BackgroundBack_AnimationSpeed`: Animation delay for the "background back" in seconds. Can be a decimal value, e.g. 0.12
* `BackgroundBack_Position`: Position offset for the "background back".
* `BackgroundBack_ParralaxSpeedX` / `BackgroundBack_ParralaxSpeedY`: Parallax scrolling effect values for the "background back". Typically, a decimal value between 0 and 1, although there is nothing stopping you from going past that range. A value of 1 makes the background not move at all, while a value of 0 makes it move at the same speed as the ground.
* `BackgroundBack_TextureFilter`: Whether to use bilinear filtering (true) or no filtering (false).
* `BackgroundBack_PixelsPerUnit`: A parameter in Unity, in this case used to set the image size scale. 100 pixels per unit is the default value. Smaller values make the image bigger. Must be above 0.

* `Background_AnimationSpeed`: Animation delay for the background in seconds. Can be a decimal value, e.g. 0.12
* `Background_Position`: Position offset for the background.
* `Background_Spacing`: X spacing between the looping background sprites. Defaults to 0. Can be a decimal value.
* `Background_ParralaxSpeedX` / `Background_ParralaxSpeedY`: Parallax scrolling effect values for the background.
* `Background_TextureFilter`: Whether to use bilinear filtering (true) or no filtering (false).
* `Background_PixelsPerUnit`: A parameter in Unity, in this case used to set the image size scale. 100 pixels per unit is the default value. Smaller values make the image bigger. Must be above 0.

* `Ground_AnimationSpeed`: Animation delay for the ground sprite in seconds. Can be a decimal value, e.g. 0.12
* `Ground_Position`: Position offset for the ground.
* `Ground_TextureFilter`: Whether to use bilinear filtering (true) or no filtering (false).
* `Ground_PixelsPerUnit`: A parameter in Unity, in this case used to set the image size scale. 100 pixels per unit is the default value. Smaller values make the image bigger. Must be above 0.

* `Crater_Mode`: How to display a crater after a Movement Rush ends. The accepted values are:
  * `0`: Do not display a crater.
  * `1`: Display a crater. If crater.png is available, it will be used instead of the default.
* `CustomCrater_Filter`: Whether to use bilinear filtering (true) or no filtering (false). Only used for the custom crater texture (crater.png).

* `Disable_AirMovementRush`: Whether to not allow an Air Movement Rush to be started in this background. Can be true / false

To check your JSON syntax, you can use a website like [JSON Lint](https://jsonlint.com/)