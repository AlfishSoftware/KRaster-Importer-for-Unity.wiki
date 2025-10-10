KRaster Importer
===

With [this plugin], any [Krita] (.kra, .krz) and [OpenRaster] (.ora) files in your project will be recognized as **Source Image** assets.  
Whenever you edit any of those files externally, it will be reimported automatically.

You can see their preview in the Project window:

![Imported Source Image Assets in Unity Project Views](img/Project-Thumbnails.src.webp)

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

[this plugin]: https://assetstore.unity.com/packages/slug/227895
[Krita]: https://krita.org/
[OpenRaster]: https://en.wikipedia.org/wiki/OpenRaster
[Issue Tracker]: https://bitbucket.org/alfish/kraster-importer-for-unity/issues
[Unity Discussions]: https://discussions.unity.com/u/alfish
[review]: https://assetstore.unity.com/packages/slug/227895#reviews
[Unity Asset Store]: https://assetstore.unity.com/publishers/30331
