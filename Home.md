KRaster Importer
===

With this plugin, any .kra/.krz and .ora files in your project will be recognized as assets.  
You can see their preview in the Project window.  
Whenever you edit any of those files externally, it will be reimported automatically.

Note that this importer works in two modes that can be used interchangeably.

1. **Internal PNG Mode**: Supports only simple sRGB images without animation. Doesn't require installing a separate program.
2. **External Program Mode** (disabled by default): Calls a command from an image editor (such as [Krita]) to convert files. Required when dealing with HDR, linear or animated files.

If you have Krita installed, you can enable the external mode in the User Preferences for this plugin. The appropriate mode will be chosen automatically to maximize performance on importation.


Source Image Import Settings
---

This window defines how to import source images from your project's `Assets` folder into the Unity Editor.  
Select one or more image files in the Project window so that the import settings appear in the Inspector.  
Enable the desired import method, then click **Apply**.

No import method is enabled by default. If you want, you can select one of the included *KRasterImporter* presets (or create your own [preset]) and use the button on the Inspector to set it as the default for the project.

You can hover the mouse on any field's label to show a tooltip explaining what it does.


### Generate File

This is the recommended method, since that allows to use all features of Unity's built-in texture importer.  
This will generate each image file on the specific path/name pattern you set.  
You can then select these new texture asset files and import them as normal.

The default pattern generates the image file on the same folder as the source image.  
Variables (e.g. `<name>`) are used to specify the path pattern generically. This allows you to import many files at once.  
Simply hover the mouse on **Generate To** for a tooltip explanation of each variable.

For example, if you want to change just the top folder under Assets to "Textures", you could use:

- `<root>/Textures/<subpath>/<name>.<ext>.<simple?png:exr>`
- `<root>/Textures/_auto/<guid>.<simple?png:exr>`

Note that none of the settings below will be applied to the generated file's import settings. If you want to change the default texture import settings, you can create a custom *TextureImporter* [preset] pattern for a specific folder, according to your use case.

This method can use the External Program Mode when necessary - for example, when generating a file in any format other than PNG. Install [Krita] and enable the preference to use this mode.


### Import Image

You might prefer to import textures and sprites directly as sub-assets. Only single sprite mode is supported at the moment. This method has less options than the native importer, but, on the other hand, it may be more convenient to use.

This direct importation method uses the Internal PNG Mode, which reads the PNG data for the flattened layers (merged image) as it was rendered by the image editor. It doesn't require installing a separate program.

Most options here correspond to the same option in Unity's built-in [Texture Importer] or [Sprite Editor], so only differences will be explained below.


#### Texture Name, Sprite Name

Name of the sub-asset. These fields allow the same variables as in the path patterns explained before. The default is `<name>`, which is the filename of the source image without the extension.


#### sRGB (Color Texture)

You probably want this enabled. If you're dealing with linear files, where you would need to disable this field, you have to be careful because the PNG data used in importation may still be in sRGB space even when the source file is linear. You'll see a warning if the plugin thinks this setting has the wrong value. When in doubt, it's simpler to use external mode to generate a separate EXR file for linear files and use the native importer instead of this.


#### Alpha Is Transparency

Leave it enabled unless you're using the alpha channel for something other than opacity. Note that no color dilation filter is applied; result can be slightly different from the native texture importer. If you choose an opaque format (no alpha channel), then this flag controls whether it should put the image on a black background or just discard the alpha channel.


#### Wrap Mode

Like in Unity's built-in *TextureImporter*, you can set it per-axis for the U and V coordinates individually.  
To set both to the same value, you can use the convenient small dropdown at the right.


#### Texture Format

Similar to Unity's built-in *TextureImporter*, but only the options below are available.

- **DXT1 (Compressed RGB)**: Opaque colors, compressed. 64 bits per 4x4 block of pixels.
- **DXT5 (Compressed ARGB)**: Colors with alpha transparency, compressed. 128 bits per 4x4 block of pixels.
- **RGB8 (Uncompressed)**: Opaque colors, uncompressed. 8 bits per channel.
- **ARGB8 (Uncompressed)**: Colors with alpha transparency, uncompressed. 8 bits per channel.

DXT compression is lossy, but effect is minimized when higher resolutions are downscaled.  
If you need a different format, quality/platform-specific overrides, or any other feature unavailable here (including HDR), use Unity's built-in importer instead of this direct importation method. To do so, you can use the external mode to generate a separate EXR file.


#### World Unit

What size in the sprite corresponds to 1 unit in the world. This is the sprite's **Pixels Per Unit** setting when the unit is set to **px**. Otherwise, this value will be set relatively to the image size or pixel density (ppi or px/cm) as set in the image editor.

- **% container**: % of width or height, whichever is larger, per world unit.  
  E.g., when it's 100% containing, then an unscaled image will fit inside a 1x1 world unit square without stretching.
- **% coverage**: % of width or height, whichever is smaller, per world unit.  
  E.g., when it's 100% covering, then: if an unscaled image has "portrait" aspect, its width will cover 1 world unit; if it has "landscape" aspect, height will cover 1 unit.
- **% width|height**: Value is **Pixels Per Unit** relative to % of either width or height.  
  E.g., 25% width means unscaled sprite width is 4 world units.
- **px**: Value is the exact amount of **Pixels Per Unit**.
- **in|cm**: Value is the amount of inches or centimeters per world unit, measured using the image's pixel density value. This allows you to design sprites using these physical units in the image editor.  
  E.g., 100cm means 1 meter in the unscaled sprite is 1 world unit.


#### Pivot

Corresponds to the normalized **Custom Pivot** setting, where (0, 0) is bottom left and (1, 1) is top right.  
Use the small dropdown to conveniently set the most common values.


Support
---

If you find a bug, you can report it in the [issues] section.

For questions or private conversations, use [Unity Forum].

You may want to also check these other assets: [Unity Asset Store]


[preset]: https://docs.unity3d.com/2020.3/Documentation/Manual/Presets.html
[Krita]: https://krita.org/
[Texture Importer]: https://docs.unity3d.com/2020.3/Documentation/Manual/class-TextureImporter.html
[Sprite Editor]: https://docs.unity3d.com/2020.3/Documentation/Manual/SpriteEditor.html
[issues]: https://bitbucket.org/alfish/kraster-importer-for-unity/issues
[Unity Forum]: https://forum.unity.com/members/alfish.1343736/
[Unity Asset Store]: https://assetstore.unity.com/publishers/30331
