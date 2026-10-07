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
4. At this point, move your data folder to the same place as `pipeline` so that it is readily accessible.
5. Run the pipeline in one of the following ways:
    1. **Jupyter notebook (recommended)**:
        1. Open `pipeline` in [Visual Studio Code](https://github.com/elevengs/pipeline/wiki/Visual-Studio-Code).
            1. Make sure you have installed the extensions.
        2. Click on the paper icon in the sidebar on the left of the screen to show the File Explorer. You should see `pipeline.ipynb`.
        3. Open `pipeline.ipynb`.
        4. At the top right of your window, it may ask you to select a kernel (the Python that it will use to run the notebook). 
            1. Select whichever one ends with `-virtual-env` if there are multiple.
        5. Read the information in the notebook. 
        6. In the first cell, under the header "Configuration," change the line `DATA = Path("../../data")` to point to your data folder.
            1. If the data folder and `pipeline` are siblings, i.e. right next to each other, write `DATA = Path("../data")`. 
                1. This tells the notebook that your data folder is located one folder up from the folder the notebook is in (`..` means the immediate parent of the current folder).
        7. Change the `INCLUDE` and `EXCLUDE` patterns to match only the images you want. Whatever images match an `INCLUDE` pattern and no `EXCLUDE` pattern will be analyzed.
            1. These can be paths to the source files, like "A/B/C/D" 
            2. You can include wildcards: 
                1. "A/B/**/D" matches any descendent of "A/B" named "D" 
                2. "A/B/*" matches any immediate descendent of "A/B" 
                3. "A/B/**/*.tif" matches any descendent of "A/B" ending with ".tif" 
            3. For further details see [the gitignore pattern matching documentation](https://git-scm.com/docs/gitignore).
            4. These patterns **should not** match the labels images; those will be located automatically.
        8. If you wish, adjust the [focus detection parameters](https://github.com/elevengs/pipeline/wiki/Focus-Detection#parameters) in the cell under the heading `Step 1: Inventory`.
        9. Run the cells in the notebook in order.
    2. Terminal
        1. Open `pipeline` in [Visual Studio Code](https://github.com/elevengs/pipeline/wiki/Visual-Studio-Code).
        2. [Open a terminal](https://github.com/elevengs/pipeline/wiki/Terminal#visual-studio-code-terminal) and ensure that you are in the `pipeline` folder.
            1. If you are not, [change directories](https://github.com/elevengs/pipeline/wiki/Terminal#changing-directories) to it.
        3. Activate your virtual environment if it is not already.
            1. uv or conda: `source .venv/bin/activate`
            2. Nix: `nix develop`
        4. Inventory your fields of view, detecting foci and mapping cells:
            1. `python -m src.quant.main ./out/cells ./out/cell_layers ./out/foci --root ../data --include "**/*.nd2" --max-workers 8`
        5. Create plots and CSVs for each group:
            1. `python -m src.finalize.main ./out/final --root ../../data --cells-dir ./out/cells --cell-layers-dir ./out/cell_layers --foci-dir ./out/foci --include "**/*.nd2" --max-workers 8`
        6. You may have to add options or flags to each command.
            1. Add the `--help` flag to either command for a list of options, arguments, and help.
        7. See [the command line utility guide]() for a more thorough explanation of how to run through the terminal.
