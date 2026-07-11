***
This file contains all the settings for a sky.

NOTE: For an easy way to edit these values, go to your custom stage in-game and press F12 to open the StageLoader Editor.

The structure of a typical `sky.json` is as follows:
```
{
	"SkyColor": [88, 136, 192],
	"CloudSprite_Filter": true,
	"AirMovementRush_Prefab": 1
}
```
***

* `SkyColor`: RGB color of the sky. Numbers between 0-255.

* `CloudSprite_Filter`: Whether to use bilinear filtering (true) or no filtering (false). Only applies to cloud_x.png sprites.

* `AirMovementRush_Prefab`: Specifies the "prefab" to use for the cloud particles behavior. The following values are accepted:
  * `0`: Use the Super Mario World prefab. Many clouds are spawned close together. Can be used for smaller cloud sprites.
  * `1`: Use the Yoshi Island prefab. Less clouds are spawned, far from each other. Can be used for big cloud sprites.

To check your JSON syntax, you can use a website like [JSON Lint](https://jsonlint.com/)