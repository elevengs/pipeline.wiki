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
2. Obtain `pipeline` through one of the following methods:
    1. **Clone (recommended)**
        1. [Make sure you have git](https://github.com/elevengs/pipeline/wiki/Git).
        2. In the terminal, [change directories](https://github.com/elevengs/pipeline/wiki/Terminal#changing-directories) to where you want the pipeline to be, and run `git clone https://github.com/elevengs/pipeline`
        3. This will allow you to pull the latest changes by running the simple command `git pull` in the folder instead of re-downloading the code.
    2. Download (not recommended)
        1. Click [this link](https://github.com/elevengs/pipeline/archive/refs/heads/master.zip) and extract the ZIP archive.
3. Install the Python dependencies using **one** of the following methods:
    1. **[uv (recommended)](https://docs.astral.sh/uv/)**:
        1. Make sure uv is installed.
        2. In the terminal, [change directories](https://github.com/elevengs/pipeline/wiki/Terminal#changing-directories) to the `pipeline` folder.
        3. Run these commands in order:
            1. `uv venv .venv`
            2. `uv sync`
            3. `source .venv/bin/activate`
    2. [Nix](https://nixos.org/):
        1. `nix develop`
    3. [conda](https://docs.conda.io/projects/conda/en/latest/index.html#):
        1. In the terminal, [change directories](https://github.com/elevengs/pipeline/wiki/Terminal#changing-directories) to the `pipeline` folder.
        2. Run these commands in order:
            1. `conda create -n pipeline python=3.12`
            2. `conda activate pipeline`
            3. `conda install -c conda-forge numpy scipy pandas matplotlib scikit-image tifffile imageio shapely seaborn tqdm pathspec h5py`
            4. `python -m pip install "nd2[legacy]" mpl-tools matplotlib-scalebar ruff ty`

