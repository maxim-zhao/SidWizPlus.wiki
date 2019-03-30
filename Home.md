# Usage guide

## Extra programs

In order to render videos, you will need a copy of [FFMPEG](https://ffmpeg.org/). You can download builds at https://ffmpeg.zeranoe.com/builds/.

In order to automatically convert emulated video game music files, you will need a copy of [MultiDumper](https://bitbucket.org/losnoco/multidumper). You can download a build I made here: https://github.com/maxim-zhao/SidWizPlus/releases/tag/multidumper

## Commandline

The commandline version of SidWizPlus has a reasonably extensive usage guide built in.

## GUI

![](https://i.imgur.com/pMzji8p.png)

### Channels

Start with the channels tab. You should either have the files you want to draw in WAV format, or use the built-in MultiDumper integration to open a VGM, NSF, GBS, AY, SPC, etc file. Use the first toolbar button to open your file(s).

If you load an emulated audio file, you will be prompted to locate MultiDumper the first time. If the file has more than one song in it then you can select the one you want. It will then generate WAV files in the same directory as the file you chose.

Once you have some channels loaded, you will see a preview. You can move the slider below the image to see the view at different times during the sound:

![](https://i.imgur.com/uILMn0H.png)

You may find (if loading an emulated file) that some of the channels are silent. You can remove these by right-clicking on them or from the "remove channel" dropdown:

![](https://i.imgur.com/zReD7N0.png)

You can also right-click to perform other actions on the channels. Left-clicking populates the grid with the properties of the channel; clicking on a property gives you some guidance on what it does.

#### Adjustment

* Scale
  * This affects the vertical scaling of the waveform.
* ViewWidthInMilliseconds
* ViewWidthInSamples
  * This affects the width of the sample you see, but does not affect what part of the data is used for inter-frame alignment.

#### Appearance

* BackgroundColor
  * The background of the channel. Transparent by default.
  * You can enter colours using the picker or by typing. Here's some examples:
    * `Red` - .net colour names
    * `#006699` - HTML style hex codes
    * `0, 102, 153` - decimal RGB
    * `#80006699` - HTML style hex codes with alpha transparency
    * `128, 0, 102, 153` - decimal RGB with alpha transparency
* BorderColor, BorderWidth
  * How the border is drawn. Note that borders overlap each other.
* BorderEdges
  * If set to false, borders won't be drawn on the outside edges. This is useful when there are margins applied.
* FillColor
  * The waveform fill colour. Transparent by default. You can use this to get "solid" wave shapes.
* Label
  * The channel label. This is automatically guessed from the filename when you load it.
* LabelAlignment, LabelColor, LabelFont, LabelMargins
  * Settings for how the label is drawn.
* LineColor, LineWidth
  * Settings for how the waveform line is drawn.
* ZeroLineColor, ZeroLineWidth
  * Settings for a line drawn at the centre point of the wave.

#### Data

* ErrorMessage
  * Will be populated with any errors when loading the file.
* Filename
  * The file used for this channel. You can load a new WAV file from here.
* Length, Max, SampleRate
  * Details about the loaded data. These are not editable.

#### Triggering

* Algorithm
  * This lets you select the algorithm used for aligning the waveform. Each algorithm works by looking at a "window" into the data, and then tries to decide which point in that window to draw at the centre of the drawn rectangle for the channel.
    * LibSidWiz.Triggers.AutoCorrelationTrigger
      * Don't use this. It doesn't work.
    * LibSidWiz.Triggers.BiggestPositiveWaveAreaTrigger
      * Scans the window for the largest area above the centre line, and aligns to the left edge of the largest one found. Partial areas are not used.
    * LibSidWiz.Triggers.BiggestWaveAreaTrigger
      * Scans the window for entire waveforms (enclosing an area above and then below the centre line), calculates the area of each, and aligns to the left edge of the largest one found. Partial areas are not used.
    * LibSidWiz.Triggers.MiddleWidest
      * Scans the window for entire waveforms, then aligns to the left edge of the widest (lowest frequency) one found. If more than one of the same width is found, the one closest to the middle of the window is used. This corresponds to SidWiz's "alternate" algorithm.
    * LibSidWiz.Triggers.NullTrigger
      * Makes no attempt to align anything at all. Use this if you want to draw like a "normal" waveform renderer.
    * LibSidWiz.Triggers.PeakSpeedTrigger
      * Scans the window for the highest point, then aligns to the closest zero point before that. If there is more than one peak at the same value, the one where the zero point is closest is chosen.
    * LibSidWiz.Triggers.RisingEdgeTrigger
      * Aligns to the first point in the window where the wave goes from below to above the zero line.
    * LibSidWiz.Triggers.WidestWaveTrigger
      * Scans the window for entire waveforms, then aligns to the left edge of the widest (lowest frequency) one found. If more than one of the same width is found, the leftmost is used. This is almost identical to the MiddleWidest algorithm.

#### Level 4