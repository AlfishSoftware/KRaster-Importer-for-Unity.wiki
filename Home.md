KRaster Importer
===

Any [Krita] (.kra, .krz) and [OpenRaster] (.ora) files in your project will be recognized as **Source Image** assets.  
You can see their preview in the Project window:

![Imported Source Image Assets in Unity Project Views](img/Project-Thumbnails.src.webp)

> 🔒 On **KRaster Previewer** (the [free demo]), only the [preview] and [extract PNG] features are available. You can [upgrade] to unlock the importer and all other features.

With the [auto-importer][upgrade] plugin, whenever you edit any of those files externally, it will be reimported automatically.

This importer works in two modes that can be used interchangeably. The appropriate mode will be chosen automatically to maximize performance on [importation].

1. **Internal PNG Mode**: Supports only simple images without HDR or animation. Can generate only in PNG format. Fast and doesn't require installing a separate program.
2. **External Program Mode** (disabled by default): Calls a command from an image editor to convert files. Required when dealing with HDR or animated files, or when converting to formats other than PNG. Recommended for advanced images (e.g., when the color space of the source image is not sRGB).

If you have [Krita] installed, **enable the external mode in the [User Preferences]** for this plugin.


Support
---

If you find a bug, you can report it in the [Issue Tracker] (requires login).  
For questions or private conversations, use [Unity Discussions].

If you like this, please consider posting a [review].

You may want to also check these other assets: [Unity Asset Store]


---
## [Source Image Import Settings]
## [Manual Image Conversion]
## [User Preferences]
## [How to Uninstall]
## [Upgrade Guide]


[importation]: ./KRasterImporter.md
[Source Image Import Settings]: ./KRasterImporter.md
[Manual Image Conversion]: ./ImageConverterTool.md
[User Preferences]: ./KRasterSettings.md
[How to Uninstall]: ./Uninstalling.md
[Upgrade Guide]: ./Upgrading.md

[Krita]: https://krita.org/
[OpenRaster]: https://en.wikipedia.org/wiki/OpenRaster
[free demo]: https://assetstore.unity.com/packages/slug/338348
[preview]: ./KRasterImporter.md#markdown-header-preview-area
[extract PNG]: ./ImageConverterTool.md#markdown-header-quick-conversion
[upgrade]: https://assetstore.unity.com/packages/slug/227895
[Issue Tracker]: https://bitbucket.org/alfish/kraster-importer-for-unity/issues
[Unity Discussions]: https://discussions.unity.com/u/alfish
[review]: https://assetstore.unity.com/packages/slug/227895#reviews
[Unity Asset Store]: https://assetstore.unity.com/publishers/30331
