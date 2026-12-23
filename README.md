<div align="center">

<!-- Spacing tips (comments like this one never show on GitHub):
     a "<br/>&nbsp;" at the end of a line adds roughly one blank line below it,
     a "<br/>" on its own line (with empty lines around it) adds a larger gap,
     and deleting them tightens things up again. -->

<img src="assets/IcarosIcon_128.png" alt="Icaros" width="100" />

# Icaros Shell Extensions

Created and Developed by Xanashi<br/>&nbsp;

[![Latest release](https://img.shields.io/github/v/release/Xanashi/Icaros?label=LATEST&labelColor=363A4F&color=096D82&style=for-the-badge)](https://github.com/Xanashi/Icaros/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xanashi/Icaros/total?label=DOWNLOADS&labelColor=363A4F&color=096D82&style=for-the-badge)](https://github.com/Xanashi/Icaros/releases)
[![Stars](https://img.shields.io/github/stars/Xanashi/Icaros?label=STARS&labelColor=363A4F&color=096D82&style=for-the-badge)](https://github.com/Xanashi/Icaros/stargazers)
[![Windows](https://img.shields.io/badge/WINDOWS-VISTA%20%E2%80%93%2011-096D82?labelColor=363A4F&style=for-the-badge)](#requirements)
<br/>&nbsp;

### [**Download the latest release**](https://github.com/Xanashi/Icaros/releases/latest)

<br/>

**Icaros is, at this point in time, not open source, so this repository is for tracking issues,<br/>
and downloading the latest releases of Icaros.**

<br/>

[Filetypes](#supported-filetypes) &nbsp;•&nbsp;
[Installation](#installation--activation) &nbsp;•&nbsp;
[Options](#shell-extension-options) &nbsp;•&nbsp;
[Cache](#icaros-cache) &nbsp;•&nbsp;
[FAQ](#faq--troubleshooting) &nbsp;•&nbsp;
[Donate](#donations)<br/>&nbsp;

</div>

## Description

Icaros is a collection of lightweight, high quality, Windows Shell Extensions.

Icaros can provide Windows Explorer thumbnails for essentially any video media format supported by FFmpeg,
this includes popular filetypes such as: Mkv, Flv, Avi, Mp4, Mov, Rmvb, M2ts, Ogm etc.

Besides the FFmpeg supported filetypes, Icaros also contains custom parsers,
which can produce thumbnails for comic books, eBooks, Camera RAW files, a large number of image formats,
and Cover Art thumbnails for Mkv, Flac, Ape, Mpc and several other filetypes.

Icaros also provides Windows Explorer properties for popular filetypes such as:
Mkv, Mk3d, Mp4, Mov, Webm, Ogm, Ogg, Flv, Avi, Rm, Rmvb, Flac, Opus, Spx, Ape, Mp3, Mpc, Mka, Tak, Tta, Ofr, Wav and more.
Properties refer to the info shown for each file in Explorer, such as length, width, height, title, channels and so on.

<p align="center"><br/>
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/showcase-1.png" alt="IcarosConfig in dark and light mode" width="255" />&nbsp;
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/showcase-2.png" alt="Icaros thumbnails and cover art in Windows Explorer" width="272" />&nbsp;
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/showcase-3.png" alt="Icaros properties in the Windows Explorer details pane" width="151" />
<br/>&nbsp;</p>

<br/>

## Supported Filetypes

By default Icaros only registers a number of common filetypes, but in principle it is possible to register
any filetype supported by FFmpeg, along with all of the filetypes below, which are supported natively by Icaros.
See [Adding Filetypes](#adding-filetypes) for the different ways to add more filetypes.

<details>
<summary><b>Show all known supported filetypes</b></summary>
<br/>

| Symbol | Meaning |
|:--:|:--|
| ✓ | Supported |
| ◐ | Partially supported. A thumbnail is only shown if the file contains an embedded image (e.g. cover art or a preview) |
| ○ | Should work through FFmpeg, but hasn't been tested yet |
| — | Not supported |

<br/>

| Extension | Type | Thumbnails | Properties | Notes |
|:--|:--|:--:|:--:|:--|
| `.264` | Video | ✓ | — | Raw H.264 stream |
| `.265` | Video | ✓ | — | Raw HEVC stream |
| `.266` | Video | ✓ | — | Raw H.266/VVC stream |
| `.3g2` | Video | ✓ | ✓ |  |
| `.3gp` | Video | ✓ | ✓ |  |
| `.3gp2` | Video | ✓ | — |  |
| `.3gpp` | Video | ✓ | — |  |
| `.amv` | Video | ✓ | — |  |
| `.apv` | Video | ✓ | — | Advanced Professional Video |
| `.asf` | Video | ✓ | — |  |
| `.avc` | Video | ✓ | — | Raw H.264 stream |
| `.avi` | Video | ✓ | ✓ |  |
| `.avs` | Video | ✓ | — | Raw AVS stream (not AviSynth) |
| `.bik` | Video | ✓ | — |  |
| `.cine` | Video | ✓ | — | Phantom high-speed camera |
| `.cpk` | Video | ✓ | — | Sega FILM |
| `.dav` | Video | ✓ | — |  |
| `.divx` | Video | ✓ | ✓ | Embedded cover art supported |
| `.dnxhd` | Video | ✓ | — |  |
| `.dpg` | Video | ✓ | — |  |
| `.dps` | Video | ✓ | — |  |
| `.drc` | Video | ✓ | — | Dirac/VC-2 |
| `.dv` | Video | ✓ | — |  |
| `.dvr-ms` | Video | ✓ | — |  |
| `.evo` | Video | ✓ | — |  |
| `.f4v` | Video | ✓ | ✓ |  |
| `.flc` | Video | ✓ | — | Autodesk FLIC animation |
| `.fli` | Video | ✓ | — | Autodesk FLIC animation |
| `.flv` | Video | ✓ | ✓ | Embedded cover art supported |
| `.gxf` | Video | ✓ | — |  |
| `.h264` | Video | ✓ | — | Raw H.264 stream |
| `.h265` | Video | ✓ | — | Raw HEVC stream |
| `.h266` | Video | ✓ | — | Raw H.266/VVC stream |
| `.hdmov` | Video | ✓ | — |  |
| `.hevc` | Video | ✓ | — |  |
| `.ism` | Video | ✓ | ✓ |  |
| `.ismv` | Video | ✓ | ✓ |  |
| `.ivf` | Video | ✓ | — | VP8/VP9/AV1 stream |
| `.ivr` | Video | ○ | — | RealPlayer recording |
| `.k3g` | Video | ✓ | — |  |
| `.kux` | Video | ○ | — | Youku video |
| `.lxf` | Video | ○ | — | Broadcast LXF |
| `.m1v` | Video | ✓ | — |  |
| `.m2p` | Video | ✓ | — |  |
| `.m2t` | Video | ✓ | — |  |
| `.m2ts` | Video | ✓ | — |  |
| `.m2v` | Video | ✓ | — |  |
| `.m4p` | Video | ✓ | — |  |
| `.m4v` | Video | ✓ | ✓ |  |
| `.mj2` | Video | ✓ | ✓ |  |
| `.mjpeg` | Video | ✓ | — |  |
| `.mjpg` | Video | ✓ | — |  |
| `.mk3d` | Video | ✓ | ✓ | Embedded cover art supported, Landscape covers optional |
| `.mkv` | Video | ✓ | ✓ | Embedded cover art supported, Landscape covers optional |
| `.mlv` | Video | ✓ | — | Magic Lantern RAW video. Colours look dark and flat, as the RAW footage isn't colour processed |
| `.mod` | Video | ✓ | — | Camcorder MPEG-2 |
| `.mov` | Video | ✓ | ✓ |  |
| `.mp2v` | Video | ✓ | — |  |
| `.mp4` | Video | ✓ | ✓ |  |
| `.mp4v` | Video | ✓ | — |  |
| `.mpe` | Video | ✓ | — |  |
| `.mpeg` | Video | ✓ | — |  |
| `.mpg` | Video | ✓ | — |  |
| `.mpv2` | Video | ✓ | — |  |
| `.mpv4` | Video | ✓ | — |  |
| `.mqv` | Video | ✓ | — |  |
| `.mts` | Video | ✓ | — |  |
| `.mve` | Video | ✓ | — | Interplay MVE |
| `.mxf` | Video | ✓ | — | Embedded cover art supported |
| `.nsv` | Video | ✓ | — |  |
| `.nut` | Video | ✓ | — |  |
| `.nuv` | Video | ✓ | — | MythTV recording |
| `.obu` | Video | ✓ | — | Raw AV1 stream |
| `.ogm` | Video | ✓ | ✓ | Embedded cover art supported |
| `.ogv` | Video | ✓ | ✓ | Embedded cover art supported |
| `.pmp` | Video | ✓ | — |  |
| `.psp` | Video | ✓ | ✓ |  |
| `.qt` | Video | ✓ | — |  |
| `.r3d` | Video | ✓ | — | RED camera. Colours look off, as the RAW footage isn't colour processed |
| `.ram` | Video | ✓ | — |  |
| `.rm` | Video | ✓ | ✓ | Embedded cover art supported |
| `.rmvb` | Video | ✓ | ✓ | Embedded cover art supported |
| `.roq` | Video | ✓ | — | id Software RoQ |
| `.ser` | Video | ✓ | — |  |
| `.sfd` | Video | ✓ | — |  |
| `.skm` | Video | ✓ | — |  |
| `.smk` | Video | ✓ | — |  |
| `.swf` | Video | ✓ | — |  |
| `.thp` | Video | ✓ | — | Nintendo THP |
| `.tod` | Video | ✓ | — | Camcorder MPEG-2 |
| `.tp` | Video | ✓ | — |  |
| `.tpr` | Video | ✓ | — |  |
| `.trp` | Video | ✓ | — |  |
| `.ts` | Video | ✓ | — |  |
| `.ty` | Video | ✓ | — | TiVo recording |
| `.usm` | Video | ✓ | — |  |
| `.vc1` | Video | ✓ | — | Raw VC-1 stream |
| `.vdr` | Video | ✓ | — |  |
| `.vob` | Video | ✓ | — |  |
| `.vp6` | Video | ✓ | — |  |
| `.vqa` | Video | ✓ | — | Westwood VQA |
| `.vro` | Video | ✓ | — | DVD-VR recording |
| `.vvc` | Video | ✓ | — | Raw H.266/VVC stream |
| `.webm` | Video | ✓ | ✓ | Embedded cover art supported |
| `.webmv` | Video | ✓ | ✓ |  |
| `.wm` | Video | ✓ | — |  |
| `.wmv` | Video | ✓ | — |  |
| `.wtv` | Video | ✓ | — |  |
| `.xmv` | Video | ✓ | — | Xbox video |
| `.xvid` | Video | ✓ | ✓ | Embedded cover art supported |
| `.y4m` | Video | ✓ | — | Uncompressed YUV4MPEG |
| `.aif` | Audio | ◐ | ✓ | Embedded cover art only |
| `.aifc` | Audio | ◐ | ✓ | Embedded cover art only |
| `.aiff` | Audio | ◐ | ✓ | Embedded cover art only |
| `.ape` | Audio | ◐ | ✓ | Embedded cover art only |
| `.flac` | Audio | ◐ | ✓ | Embedded cover art only |
| `.isma` | Audio | ◐ | ✓ | Embedded cover art only |
| `.m4a` | Audio | ◐ | ✓ | Embedded cover art only |
| `.m4b` | Audio | ◐ | ✓ | Embedded cover art only |
| `.mka` | Audio | ◐ | ✓ | Embedded cover art only |
| `.mp3` | Audio | ◐ | ✓ | Embedded cover art only |
| `.mpc` | Audio | ◐ | ✓ | Embedded cover art only |
| `.ofr` | Audio | ◐ | ✓ | Embedded cover art only |
| `.ofs` | Audio | ◐ | ✓ | Embedded cover art only |
| `.oga` | Audio | ◐ | ✓ | Embedded cover art only |
| `.opus` | Audio | ◐ | ✓ | Embedded cover art only |
| `.spx` | Audio | ◐ | ✓ | Embedded cover art only |
| `.tak` | Audio | ◐ | ✓ | Embedded cover art only |
| `.tta` | Audio | ◐ | ✓ | Embedded cover art only |
| `.wav` | Audio | ◐ | ✓ | Embedded cover art only |
| `.webma` | Audio | ◐ | ✓ | Embedded cover art only |
| `.wv` | Audio | ◐ | ✓ | Embedded cover art only |
| `.ogg` | Audio / Video | ◐ | ✓ | Video frame, or embedded cover art for audio |
| `.ai` | Image | ◐ | — | Embedded preview only |
| `.apng` | Image | ✓ | — |  |
| `.avif` | Image | ✓ | — |  |
| `.avifs` | Image | ✓ | — |  |
| `.bmp` | Image | ✓ | — |  |
| `.bw` | Image | ✓ | — |  |
| `.dds` | Image | ✓ | ✓ |  |
| `.dpx` | Image | ✓ | — | Film scan / VFX |
| `.eps` | Image | ◐ | — | Embedded preview only |
| `.exr` | Image | ✓ | — |  |
| `.fit` | Image | ✓ | — | Astronomy image |
| `.fits` | Image | ✓ | — | Astronomy image |
| `.fts` | Image | ✓ | — | Astronomy image |
| `.gif` | Image | ✓ | — |  |
| `.hdr` | Image | ✓ | — |  |
| `.heic` | Image | ✓ | — |  |
| `.heif` | Image | ✓ | — |  |
| `.indd` | Image | ◐ | — | Embedded preview only |
| `.j2c` | Image | ✓ | — |  |
| `.j2k` | Image | ✓ | — |  |
| `.jls` | Image | ✓ | — |  |
| `.jp2` | Image | ✓ | — |  |
| `.jpc` | Image | ✓ | — |  |
| `.jpeg` | Image | ✓ | — |  |
| `.jpg` | Image | ✓ | — |  |
| `.jxl` | Image | ✓ | — | Requires the Atlas add-on |
| `.mpo` | Image | ✓ | — |  |
| `.pbm` | Image | ✓ | — |  |
| `.pcx` | Image | ✓ | — |  |
| `.pfm` | Image | ✓ | — |  |
| `.pgm` | Image | ✓ | — |  |
| `.phm` | Image | ✓ | — |  |
| `.pix` | Image | ✓ | — |  |
| `.png` | Image | ✓ | — |  |
| `.pnm` | Image | ✓ | — |  |
| `.ppm` | Image | ✓ | — |  |
| `.psb` | Image | ✓ | — | Photoshop Large Document |
| `.psd` | Image | ✓ | ✓ |  |
| `.psx` | Image | ✓ | — |  |
| `.psxprj` | Image | ✓ | — |  |
| `.px` | Image | ✓ | — |  |
| `.pxz` | Image | ✓ | — |  |
| `.qoi` | Image | ✓ | — |  |
| `.ras` | Image | ✓ | — |  |
| `.rgb` | Image | ✓ | — |  |
| `.sgi` | Image | ✓ | — |  |
| `.sun` | Image | ✓ | — |  |
| `.svg` | Image | ✓ | — | Requires the Atlas add-on |
| `.svgz` | Image | ✓ | — | Requires the Atlas add-on |
| `.tga` | Image | ✓ | ✓ |  |
| `.tif` | Image | ✓ | — |  |
| `.tiff` | Image | ✓ | — |  |
| `.vbn` | Image | ✓ | — |  |
| `.webp` | Image | ✓ | ✓ | Animated WEBP supported |
| `.xbm` | Image | ✓ | — |  |
| `.xwd` | Image | ✓ | — |  |
| `.3fr` | Camera RAW | ✓ | — | Embedded preview |
| `.arw` | Camera RAW | ✓ | — | Embedded preview |
| `.bay` | Camera RAW | ✓ | — | Embedded preview |
| `.cr2` | Camera RAW | ✓ | — | Embedded preview |
| `.cr3` | Camera RAW | ✓ | — | Embedded preview |
| `.dcr` | Camera RAW | ✓ | — | Embedded preview |
| `.dcs` | Camera RAW | ✓ | — | Embedded preview |
| `.dng` | Camera RAW | ✓ | — | Embedded preview |
| `.drf` | Camera RAW | ✓ | — | Embedded preview |
| `.erf` | Camera RAW | ✓ | — | Embedded preview |
| `.fff` | Camera RAW | ✓ | — | Embedded preview |
| `.k25` | Camera RAW | ✓ | — | Embedded preview |
| `.kdc` | Camera RAW | ✓ | — | Embedded preview |
| `.mef` | Camera RAW | ✓ | — | Embedded preview |
| `.mos` | Camera RAW | ✓ | — | Embedded preview |
| `.nef` | Camera RAW | ✓ | — | Embedded preview |
| `.nrw` | Camera RAW | ✓ | — | Embedded preview |
| `.orf` | Camera RAW | ✓ | — | Embedded preview |
| `.ori` | Camera RAW | ✓ | — | Embedded preview |
| `.pef` | Camera RAW | ✓ | — | Embedded preview |
| `.raf` | Camera RAW | ✓ | — | Embedded preview |
| `.rw2` | Camera RAW | ✓ | — | Embedded preview |
| `.rwl` | Camera RAW | ✓ | — | Embedded preview |
| `.sr2` | Camera RAW | ✓ | — | Embedded preview |
| `.srf` | Camera RAW | ✓ | — | Embedded preview |
| `.srw` | Camera RAW | ✓ | — | Embedded preview |
| `.odp` | Document | ✓ | — | Uses the embedded thumbnail |
| `.ods` | Document | ✓ | — | Uses the embedded thumbnail |
| `.odt` | Document | ✓ | — | Uses the embedded thumbnail |
| `.pdf` | Document | ✓ | — | Requires the Atlas add-on |
| `.epub` | eBook | ✓ | — | Uses the embedded cover |
| `.fb2` | eBook | ✓ | — | Uses the embedded cover |
| `.mobi` | eBook | ✓ | — | Uses the embedded cover |
| `.cb7` | Comic Book | ✓ | — | Uses the cover/first page |
| `.cbr` | Comic Book | ✓ | — | Uses the cover/first page |
| `.cbz` | Comic Book | ✓ | — | Uses the cover/first page |

</details>

> [!TIP]
> **If you have a filetype that is not present in the above list it may still work with Icaros.**<br/><br/>
> If you're in doubt whether a filetype is supported or not, try dropping a file of that filetype
> onto the 'THUMBNAILING' page in IcarosConfig. Icaros will then check the filetype and add it if it's supported,
> or show a dialog if it's not.

<br/>

## Requirements

The Icaros shell extensions have no dependencies.
If manually registered, they should work right away on any of the supported systems.
Check the [Manual Registration](#manual-registration) section below for further information.

| Component | Requirement |
|:--|:--|
| Icaros Thumbnail Provider | Windows Vista, 7, 8/8.1, 10 or 11 |
| Icaros Property Handler | Windows Vista, 7, 8/8.1, 10 or 11 |
| Atlas add-on (optional) | Windows 7 or newer |
| IcarosConfig (the GUI) | [.NET Framework 4.6](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net46) (preinstalled on most Windows versions, otherwise installed automatically by the installer) |

<details>
<summary><b>Windows XP (legacy)</b></summary>
<br/>

Icaros 3.0.3 and previous versions works partially on Windows XP (SP2+) (Thumbnails only).

On Windows XP the Icaros Property Handler is not supported, due to the way XP handles file properties,
and on Windows XP SP2, one additional library is required for the Icaros Thumbnail Provider to work.
The library can be downloaded here:

- 32-bit: https://download.cnet.com/Microsoft-Windows-Imaging-Component-32-bit/3000-12511_4-75578540.html
- 64-bit: https://download.cnet.com/Microsoft-Windows-Imaging-Component-64-bit/3000-2192_4-75578538.html

NOTE: enu is English

</details>

<br/>

## Installation & Activation

Activating Icaros is simple:

1. Open **IcarosConfig.exe** with administrative privileges.
2. The second column from the left is the **Activation Panel**. In this panel you can see each Icaros component,
   as well as their activation state (e.g. `THUMBNAILING - DEACTIVATED`).
3. To activate a feature, just click on the name of it to change its state.
4. To deactivate/unregister Icaros, click the name again to change the state once more.

If a filetype is already registered to another shell extension, then Icaros will remember the previous shell extension,
and during deactivation (or removal of the filetype from Icaros), reinstate the old shell extension for the specified filetype.

> [!TIP]
> **Atlas** is an optional add-on for Icaros, which adds thumbnails for SVG, SVGZ, PDF and JXL files (Windows 7 or newer).
> It is kept separate from Icaros itself, so you only need it if you want thumbnails for those filetypes.
>
> If you use the installer, Atlas can be installed with a single checkbox during the install/upgrade process.
> If you use the portable version, just download `Atlas.zip` from the [releases page](https://github.com/Xanashi/Icaros/releases/latest)
> and drop it onto the 'THUMBNAILING' page of IcarosConfig, and Atlas will be installed automatically.

<br/>

## Shell Extension Options

Each component in Icaros has several options, that allows you to tweak the overall experience of Icaros.
To the left of each component name and state, an icon for that component is located.
Click these icons to access each specific component's page of options.

Remember all of the below options can be utilized even while Icaros is active.
IcarosConfig will automatically handle any changes on-the-fly.

### Thumbnailing Options

<p align="center"><br/>
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/thumbnailing.png" alt="IcarosConfig - THUMBNAILING page" width="600" />
<br/>&nbsp;</p>

#### ADDING FILETYPES

There are four different ways to add new thumbnail filetypes:

<details>
<summary><b>1. Presets</b></summary>
<br/>

As the name implies, Presets are pre-configured lists of thumbnail filetypes.
This feature was added as a "set-once" kind of option for new users, to apply a large amount of well known (working) filetypes, with two simple clicks.
Just open IcarosConfig and select a preset that matches your needs, and that's it.

| Preset | Contains |
|:--|:--|
| **Default** | A selection of the most common filetypes that Windows can't thumbnail on its own, including the Atlas formats |
| **Video Only** | All known video filetypes |
| **Audio Only** | All known audio filetypes (cover art) |
| **Images Only** | All known image filetypes, including Camera RAW |
| **Documents Only** | PDF, eBooks, OpenDocument files and comic books |
| **All Known** | Every filetype from all of the above, plus the less common ones from the [supported filetypes list](#supported-filetypes) |

If you currently have filetypes registered which are not included in a selected preset, IcarosConfig will prompt whether to discard or keep those filetypes.

</details>

<details>
<summary><b>2. Add New Filetypes button</b></summary>
<br/>

Click the "Add New Filetypes" button to the right of the filetypes box.
This will bring up an Open File dialog, from where you can select any number of different files, and simply click 'Open' to add their filetypes.

However, before adding the filetypes, IcarosConfig will perform a "thumbnail check" on each file selected, and test if a thumbnail can be
created from them. If one or more files fails this test, the user will be notified (after all files have been checked), and can ultimately decide
whether to discard or apply the failed filetypes.

</details>

<details>
<summary><b>3. Drag 'n Drop</b></summary>
<br/>

This is another quite easy way to add new filetypes. If you drag 'n drop files and/or folders onto the thumbnail page, IcarosConfig will automatically
perform the "thumbnail check" from the previous step on each file dropped.

Dropping a folder is basically the same as dropping all the files of that folder. All subdirectories will be ignored.

</details>

<details>
<summary><b>4. Editing the filetypes string</b></summary>
<br/>

Click the Thumbnail Filetypes textbox to make the filetypes string editable, then modify the string by adding or removing filetypes
using the following syntax:

```
avi;flv;mov;ogv;flac
```

Notice that the list is semi-colon separated and filetypes can optionally be preceded by a period `.`.
This is currently also the best way to remove singular filetypes from the list.

</details>
<br/>

#### OTHER THUMBNAILING OPTIONS

| Option | Description |
|:--|:--|
| **Thumbnail Offset** | Set the offset in percent, or as a timestamp in milliseconds ('Prefer Timestamp'). This determines at what position in the stream/file the frame (thumbnail) will be grabbed. If the timestamp is preferred, Icaros will first try to grab the frame from the specified timestamp, and if it fails to do so, it will then fall back to using the percentage offset. |
| **Disable transparency for** | Thumbnails of these filetypes are shown without transparency. This can be useful for textures that store e.g. a specular map in the alpha channel. |
| **Black/white frame detection** | Icaros will perform a quick and simple scan of the grabbed frame. If the frame is either too dark or too light, Icaros will skip forward and try to find a better suited frame. The threshold (0–30%) determines the aggressiveness of the scan. The higher the value, the more frames will be detected as 'unsuited', which can make the overall thumbnailing slightly slower. It is recommended to leave this at its default value of **8%**. |
| **Icon overlays** | Enable/disable the small icon overlay located at the bottom right of each thumbnail. |
| **Movie reel** | Enable/disable the movie reel (film strip) shown on video thumbnails. |
| **Cover Art** | Icaros will look for embedded cover art in files that support it, while generating thumbnails. If a cover is found, it will be used as thumbnail, otherwise Icaros will automatically fall back to normal thumbnailing. This should not affect the thumbnailing speed in any noticeable way. |
| **Use any embedded image as Cover Art** | Icaros will use any embedded image in the file as a cover, whether it follows the file specifications or not. Images intended as covers will always be preferred. |
| **Prefer Landscape Covers** | Some MKV files contain multiple covers. With such files Icaros will default to using the first normal/vertical cover. This option will make Icaros prioritize landscape/horizontal covers instead. |

<br/>
<p align="center"><img src="assets/dividers/moon-phases-muted.svg" width="100%" alt="" /></p>

### Property Options

<p align="center"><br/>
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/properties.png" alt="IcarosConfig - PROPERTIES page" width="600" />
<br/>&nbsp;</p>

You can enable/disable Explorer Properties for specific filetypes via the checkboxes located on the PROPERTIES page.
If all checkboxes are disabled, the property handler will not be registered during activation.

The 'Show [Und] on tracks with an undefined language' option will add an `[Und]` tag to audio and subtitle tracks, that don't have a language set.

<br/>

## Icaros Cache

The Icaros Cache was implemented to counteract the issue where Windows occasionally deletes its own thumbnail cache,
which forces every thumbnail to be generated from scratch again.

If the Icaros Cache is enabled, Icaros will be able to store a copy of any thumbnail in an internal cache, and if for some reason
Explorer deletes its own thumbnail cache, Icaros will be able to regenerate all the thumbnails again at almost instant speed.

If the Cache is disabled, it won't have any impact on the thumbnail provider at all. The thumbnail provider will just work like
it did in previous versions of Icaros.
<br/>

### How a thumbnail finds its way to Explorer

<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/icaros-cache-flowchart.png" alt="Flowchart showing how File Explorer, the Windows Cache, the Icaros Thumbnail Provider and the Icaros Cache work together" />

<p align="center"><sub>Click the chart to view it in full size.</sub></p>
<br/>

The Cache was designed to deliver thumbnails to Explorer at the highest possible speed, however Explorer still needs to process
each thumbnail (i.e. validate, crop, apply adornments, and add it to the Windows cache), so you may still experience a small
rendering delay even when the cache is used.

<br/>
<p align="center"><img src="assets/dividers/moon-phases-muted.svg" width="100%" alt="" /></p>

### Activation states

| State | Description |
|:--|:--|
| **Disabled** | Cache disabled. |
| **Enabled (Static)** | Icaros Thumbnail Provider will use the cache, but without adding any new entries to it. IcarosConfig can still modify the cache (see below). |
| **Enabled (Dynamic)** | Icaros Thumbnail Provider will use the cache, and add new entries to it dynamically, as it thumbnails files that are not yet cached. |

### Cache options

<p align="center"><br/>
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/cache.png" alt="IcarosConfig - CACHE page" width="600" />
<br/>&nbsp;</p>

On the CACHE page of IcarosConfig, you can find several options for the internal cache:

| Option | Description |
|:--|:--|
| **Max Cache Size** | Allows you to set a maximum limit for how large the Icaros Cache can get in MB. `0` is unlimited. |
| **Min Free Space** | Allows you to limit the cache from growing further, if the drive the cache is located on only has limited space left. |
| **Cache Location** | Gives you the option to change the default cache location. |
| **Excluded Filetypes** | A list of filetypes which won't be added to the internal cache. A number of image formats are added by default, as they rarely gain any benefits from being added to the internal cache. |
| **Indexer Threads** | More threads makes the indexing faster, but use more memory. If 0 or no value is set, Icaros chooses automatically. |

<br/>
<p align="center"><img src="assets/dividers/moon-phases-muted.svg" width="100%" alt="" /></p>

### Cache Indexer

On the CACHE page of IcarosConfig, another feature known as the **Cache Indexer** is available.
The Cache Indexer allows you to fill up/clean up the Icaros Cache directly from IcarosConfig.

The Cache Indexer can be used even before Icaros has been activated, so it can be used to pre-thumbnail
all your files, right after installing Icaros.

1. To start using the Cache Indexer, add one or more folders to the **LOCATIONS** tab on the CACHE page.
   These folders should contain the files whose thumbnails you want added to the internal cache.
   - Be sure to set the same 'View Size' for each folder as you use in Windows Explorer.
   - If 'Recursive' is checked, the Cache Indexer will also index all subdirectories found in that folder.
   - If you want all subdirectories to be indexed, except one or two, you can use the 'Excluded Locations' list to add these directories.
   - It is possible to drag 'n drop folders (including mapped network drives) to the LOCATIONS tab directly from Explorer to add them to either list.
2. Go back to the **SETTINGS** tab and click the **Build Cache** button, to start filling the cache with entries from the included locations.
3. Once the indexer has completed, make sure Icaros Thumbnail Provider is ACTIVATED and the Icaros Cache is ENABLED.
   Browse to any of the included locations, which have yet to be thumbnailed by Icaros, to see the internal Cache in action.
4. To clean up the existing cache (removing unused entries, and adding new entries from recently created files),
   click the **Rebuild Cache** button. Be sure to use this button as well, if you're adding or removing folders on the LOCATIONS page.
5. Finally it is possible to delete the internal cache by clicking the **Clear Cache** button.

> [!WARNING]
> Be careful rebuilding your cache when using the DYNAMIC mode, as all dynamic entries will be removed
> when the cache is cleaned up.

To avoid having entries disappearing unintentionally from the internal cache, Icaros does not have any automatic clean up routines of the internal cache.

<br/>

## Tools

The TOOLS page in IcarosConfig contains a couple of handy utilities:

| Tool | Description |
|:--|:--|
| **Windows Thumbnail Cache** | Shows the size of the Windows thumbnail cache, and allows you to clear it or open its location. |
| **Windows Explorer** | Refresh the thumbnails of the selected files in Explorer, or restart Explorer entirely. |
| **Reset Native Filetypes** | Resets all native filetypes back to their default thumbnail providers and/or property handlers. Only available while Icaros thumbnailing and/or properties are not activated. |
| **Debug Page** | Drop files and/or folders onto the page to test thumbnailing and properties, either via Icaros directly or via Explorer. It shows the time it took, which shell extension handled the file, and whether the thumbnail came from the cache. |

<br/>

## FAQ & Troubleshooting

<details>
<summary><b>I activated Icaros, but my thumbnails are not showing</b></summary>
<br/>

Explorer may still be showing old entries from its own thumbnail cache.
Go to the TOOLS page in IcarosConfig, clear the **Windows Thumbnail Cache**, and then **Restart** Explorer.

If it still doesn't work, drop the file onto the **Debug Page** and run the **THUMBNAILING VIA EXPLORER** test,
to see which shell extension is actually handling it.

</details>

<details>
<summary><b>Another program is showing thumbnails for a filetype instead of Icaros</b></summary>
<br/>

Some codec packs and media programs also register their own thumbnail providers, and Windows will use whichever was registered last.
Use the **THUMBNAILING VIA EXPLORER** test on the **Debug Page** to check which shell extension is handling the file. Removing the filetype from Icaros and adding it again
should make Icaros take it over once more.

</details>

<details>
<summary><b>Windows keeps deleting my thumbnails</b></summary>
<br/>

Windows will occasionally clear its own thumbnail cache, e.g. during automatic maintenance or Disk Cleanup.
This is exactly what the [Icaros Cache](#icaros-cache) is made for. Enable it, and use the Cache Indexer to pre-thumbnail
your folders, and Icaros will be able to restore your thumbnails at almost instant speed.

</details>

<details>
<summary><b>Thumbnails don't show up in some programs' Open/Save dialogs</b></summary>
<br/>

The program is most likely 32-bit. Icaros must also be registered in 32-bit mode for 32-bit programs.
See the note in [Manual Registration](#manual-registration).

</details>

<details>
<summary><b>Some of my video thumbnails are just a black frame</b></summary>
<br/>

Enable **Black/white frame detection** on the THUMBNAILING page, or adjust the **Thumbnail Offset**,
so Icaros grabs the frame from a different position in the file.

</details>

<details>
<summary><b>How do I report a bug?</b></summary>
<br/>

Please [open an issue](https://github.com/Xanashi/Icaros/issues/new/choose) and include your Icaros version,
your Windows version, and if possible a sample file (or a link to one). A screenshot of the Debug Page, showing the result of the **VIA EXPLORER** test, also helps a lot!

</details>

<br/>

## Manual Registration

To register/activate Icaros manually, follow these steps:

1. Open a command prompt with administrative privileges.
2. *(Optional)* All Icaros Thumbnail Provider and Icaros Property Handler options can be managed via the registry keys below.
   Icaros will automatically use the default values, if any of the values are not set.
3. Run one (or both) of the following commands:

   ```bat
   RegSvr32.exe "Path\To\IcarosThumbnailProvider.dll"
   RegSvr32.exe "Path\To\IcarosPropertyHandler.dll"
   ```

4. To unregister, run:

   ```bat
   RegSvr32.exe /u "Path\To\IcarosThumbnailProvider.dll"
   RegSvr32.exe /u "Path\To\IcarosPropertyHandler.dll"
   ```

> [!IMPORTANT]
> If you're on a 64-bit system, make sure you register the dlls located in the 64-bit directory.
> If you need to enable Icaros in 32-bit dialogs on 64-bit systems, you must also register the dlls
> located in the 32-bit directory.

<details>
<summary><b>Registry values</b></summary>
<br/>

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\Software\Icaros]
; Filetypes that will be registered by the thumbnail provider
"Thumbnail Extensions"=".mkv;.flv;.mov;.ogv"
; (Optional) Excluded property filetypes (default: none are excluded)
"Excluded Properties"=".ogm;.ogv;.ogg"
; (Optional) If a localization file is present, this value determines what language
; the Icaros Explorer properties will show up in after registration
"Prop Local"="ru"

[HKEY_CURRENT_USER\Software\Icaros]
; (Optional) Enable Icaros Cache (0: disabled  1: enabled (static)  2: enabled (dynamic))
"Cache"=dword:00000001
; (Optional) Thumbnail offset in percent, in hex
"Offset"=dword:00000023
; (Optional) Thumbnail offset in milliseconds, in little-endian hex
"TimeOffset"=hex(b):10,27,00,00,00,00,00,00
; (Optional) Enable Cover Art (0: disabled  1: use normal cover  2: use landscape cover)
"UseCoverArt"=dword:00000001
; (Optional) If this value exists, Icaros will try to detect black and white thumbnails and
; replace them with a better frame from the file. The value (0-30) determines how aggressive
; the scan will be, 30 being the most aggressive. It is recommended to leave this value at 8.
"FrameThresh"=dword:00000008

[HKEY_CURRENT_USER\Software\Icaros\Cache]
; (Optional) Filetypes that will be ignored by the Icaros Cache
"ExclExts"="jpg;png;gif"
; (Optional) Maximum cache size in MB, in hex (0 is unlimited)
"MaxCacheSize"=dword:000001f4
; (Optional) Minimum free space in MB, in hex (default is 1024MB)
"MinFreeSpace"=dword:00000800
```

</details>

<br/>

## Additional GUI Features

<p align="center"><br/>
<img src="https://raw.githubusercontent.com/Xanashi/Icaros/master/assets/screenshots/ui-settings.png" alt="IcarosConfig in different colors" width="300" />
<br/>&nbsp;</p>

If you click the gear icon in the upper right corner of IcarosConfig, you'll find the 'UI settings' page.
On this page, a wide range of options allows you to customize the look, interactions and language of IcarosConfig.

Changing the language here also gives you the option to change the language of the property labels in Windows Explorer.

<br/>

## Translations

If Icaros isn't currently translated in your language, and you wish to help out with the translation,
please check out this simple guide on how to translate Icaros:

**[Guide: How to translate Icaros](https://github.com/Xanashi/Icaros/discussions/29)**

Be sure to contact me at Xanashi[at]gmail[dot]com if you have any questions or have a translation
file completed, and I'll be sure to include it in the next release of Icaros.

<br/>

## Donations

If you like Icaros and wish to support the free development of the project,
please consider making a donation to the developer. ❤️

[![Donate with PayPal](https://img.shields.io/static/v1?label=DONATE&message=PAYPAL&labelColor=363A4F&color=096D82&style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=A4SV4449UB4UQ&lc=GB&item_name=Project%20Icaros&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donate_LG%2egif%3aNonHosted)
[![Support on Ko-fi](https://img.shields.io/static/v1?label=SUPPORT&message=KO-FI&labelColor=363A4F&color=096D82&style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/xanashi)

Starring the project here on GitHub is also greatly appreciated. ❤️

<br/>

## FFmpeg Info

Icaros is using the free software project FFmpeg, to extract frames from various media files.
FFmpeg is licensed under the LGPLv2.1, which you can find in the Licenses directory of Icaros,
or read online at: http://www.gnu.org/licenses/lgpl-2.1.txt

Icaros is using nevcairiel's fork of FFmpeg, which contains various fixes and improvements.
The source code for this fork can be browsed online here: http://git.1f0.de/gitweb?p=ffmpeg.git;a=summary

Great thanks to both nevcairiel ([LAV Filters](http://1f0.de/)) and the [FFmpeg Team](http://ffmpeg.org/)
for all the hard work they've put into FFmpeg.

<br/>

<div align="center">
<img src="assets/footer.svg" alt="Thank you for using Icaros" width="100%" />
<br/>
<sub>Icaros © Tabibito Technology · Created and Developed by Xanashi</sub>
</div>
