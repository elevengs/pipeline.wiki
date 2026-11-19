The pipeline currently requires images to be accompanied by a `meta.json` file which provides channel names and an image date, among other information.

## What is a `.json` file?

JSON (JavaScript Object Notation) files are a common way to store information in a structured way. They can be edited with any text editor, and [formatting rules and syntax](https://en.wikipedia.org/wiki/JSON#Syntax) are not especially strict, which is why they are a suitable choice for image metadata for this pipeline.

## Editing

I recommend editing JSON files with Visual Studio Code (VS Code), which you should install anyway for running the pipeline (see [the installation instructions](https://github.com/elevengs/pipeline/wiki/Visual-Studio-Code#installation)). 

However, you can also edit them using apps that are installed by default, though it will be less pleasant.
1. MacOS: [TextEdit](https://support.apple.com/guide/textedit/welcome/mac)
2. Windows: [Notepad](https://apps.microsoft.com/detail/9msmlrh6lzf3)
3. Linux (if none of these are installed, you probably know what you're doing anyway):
    1. Graphical: 
        1. Gnome: [Gnome Text Editor](https://apps.gnome.org/TextEditor/)
        2. KDE: [KWrite](https://apps.kde.org/kwrite/)
    2. Command line:
        1. [`nano`](https://www.nano-editor.org/)
        2. [`vi`](https://ex-vi.sourceforge.net/)

## Format

The `meta.json` file will look like this.

```json
{
  "group": "MCPmTQParCKO",
  "layers": [
    {
      "name": "phase",
      "kind": "phase"
    },
    {
      "name": "MCPmTQ",
      "kind": "fluor"
    }
  ],
  "image_dimensions": {
    "x": {
      "microns": 135.39,
      "pixels": 2044
    },
    "y": {
      "microns": 135.65,
      "pixels": 2048
    }
  },
  "date": "4/16/2026"
}
```

### `group`
Type: `string`

The experimental group label; for example, this could be a certain strain name, or a genotype/phenotype. Each group will be analyzed separately by the pipeline.

### `layers`
Type: `list`

The names and kinds of each layer. `kind` can be either `phase` (for a phase contrast layer) or `fluor` (for a fluorescence layer).

The source images are assumed to be of shape `(N, X, Y)` where `N` is the length of this list. The order of the layers in this list should match the order in the source image.

Each entry in the list may optionally provide `additional_focus_detection_config` and/or `additional_plot_config`, like so:
```json
{
      "name": "MCPmTQ",
      "kind": "fluor",
      "additional_focus_detection_config": {
            "bg_sub_radius": 2
      },
      "additional_plot_config": {
            "rep_foci_symmetrize": "x",
            "rep_foci_average_method": "tukey_biweight_location",

            "rep_intensity_scalebar_size_um": 3
      }
}
```
This will change the [focus detection parameters](https://github.com/elevengs/pipeline/wiki/Focus-Detection#parameters) or [plot config](https://github.com/elevengs/pipeline/wiki/Plot-Config) only as to that layer/channel for the files which this `meta.json` applies to.

Note that all FOVs within a group must have the same plot config for each layer.

### `image_dimensions`
Type: `dict`

The size of each 2D layer. This is not required for ND2 files because the [ND2 metadata](https://github.com/tlambert03/nd2#metadata-structures) provides the same information.

### `date`
Type: `string`

The date that this image was taken. This is used to check that each `group` has images from multiple different dates (biological replicates). The date can be formatted in whatever way you like. This is also not required for ND2 files for the same reason.

## Layout

The pipeline expects at least one `meta.json` file to be present for each image.
It looks for one in each of the image file's parent folders. If there are multiple, the nearest to the image takes precedence; this way, you can have one `meta.json` for a really big folder, and override specific metadata for some images in that folder. 

### Example

For instance, a data folder (omitting the labels) might look something like this:
```
data
├── meta.json
├── StrainA
│   ├── meta.json
│   ├── Replicate1
│   │   ├── 1.nd2
│   │   ├── 2.nd2
│   │   ├── 3.nd2
│   │   └── meta.json
│   ├── Replicate2
│   │   ├── 1.nd2
│   │   ├── 2.nd2
│   │   └── 3.nd2
│   └── Replicate3
│       ├── 1.nd2
│       ├── 2.nd2
│       └── 3.nd2
└── StrainB
    ├── meta.json
    ├── Replicate1
    │   ├── 1.nd2
    │   ├── 2.nd2
    │   └── 3.nd2
    ├── Replicate2
    │   ├── 1.nd2
    │   ├── 2.nd2
    │   └── 3.nd2
    └── Replicate3
        ├── 1.nd2
        ├── 2.nd2
        └── 3.nd2
```

For the image at `data/StrainA/Replicate1/2.nd2`, there would be three `meta.json` files detected. In order of precedence:
1. `data/StrainA/Replicate1/meta.json` - in the immediate parent folder
2. `data/StrainA/meta.json` - in the grandparent folder
3. `data/meta.json` - in the great-grandparent folder

So, if the channels in `data/StrainA/Replicate1` got switched around for some reason, the `meta.json` in that folder could reflect that. Then, the images in that folder would be read with the swapped channel order, and all of the other images would be read with the normal channel order.