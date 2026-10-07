## Requirements

To run the pipeline, you will need:
1. A computer running a recent version of MacOS, Windows, or Linux.
2. One or more images and their labels.

## Steps

1. Set up your "data folder."
    1. Make a folder (it doesn't matter where for now) with all of your sample images and their labels.
    2. Ensure that:
        1. Each image is formatted as either an [ND2 file](https://bio-formats.readthedocs.io/en/v8.5.0/formats/nikon-nis-elements-nd2.html) (ends with `.nd2`) or a [TIFF file](https://bio-formats.readthedocs.io/en/v8.5.0/formats/photoshop-tiff.html) (ends with `.tif` or `.tiff`).
        2. Each labels file is formatted either as a [PNG file](https://bio-formats.readthedocs.io/en/v8.5.0/formats/png.html) (ends with `.png`) or a TIFF file.
    3. Place, and rename, each of the labels files so that the pipeline can locate them properly.
        1. The labels should be in the same folder as the images they correspond to.
        2. The labels should be named by appending `_labels` to the file name. 
            1. For example, for an image named `Example.nd2`, there might be a `Example_labels.png` next to it.
    4. Make, or download, a [`meta.json` file](https://github.com/elevengs/pipeline/wiki/Metadata-Files) which tells the pipeline important information about the images you want to analyze.
        1. For each image, the pipeline needs to be able to find a `meta.json` in either the same folder or a parent folder.
        2. You can download example `meta.json` files here:
            1. [For TIFF images](https://pastebin.com/dl/NiLKzRL8)
            2. [For ND2 images](https://pastebin.com/dl/iGUdY89f)
        3. See the [`meta.json` documentation](https://github.com/elevengs/pipeline/wiki/Metadata-Files) for a more detailed explanation of this scheme.
    5. By the end, your folder should be laid out something like [this](https://github.com/elevengs/pipeline/wiki/Example-Data-Folder-Layout).
