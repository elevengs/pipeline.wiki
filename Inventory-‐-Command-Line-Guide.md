The `batch_inventory` function, exposed to the command line in [src/quant/main.py](https://github.com/elevengs/pipeline/blob/master/src/quant/main.py), takes in a set of images and their labels and returns:

1. A list of cells
2. A list of cell layers (cell + fluorescence channel combination)
3. A list of detected foci

## Setup

The setup is essentially the same as for the Jupyter notebook; follow the [Basic Walkthrough](https://github.com/elevengs/pipeline/wiki/Basic-Walkthrough) up until the point where you run the notebook cells.

## Use

To run from the command line, you have a couple of options. First, make sure you [change directories](https://github.com/elevengs/pipeline/wiki/Terminal#changing-directories) to `pipeline`. Then, you can run the corresponding commands based on your setup:

1. UV: `uv run -m src.quant.main [...arguments and options]`
2. Nix: `python -m src.quant.main [...arguments and options]` 
3. Anaconda:
    1. `source .venv/bin/activate`
    2. `python -m src.quant.main [...arguments and options]`

I will be using the UV format for the rest of this guide.

### Arguments

The command line version accepts three ["arguments,"](https://betterdev.blog/command-line-arguments-anatomy-explained/) which you must provide for the command to run. 

These arguments are, in order:

1. `cells_dir`, the path where you want it to place CSVs with the cell data.
2. `cell_layers_dir`, for the cell layers CSVs.
3. `foci_dir`, for the foci CSVs.

I prefer to put these all in a directory called `out`. They must be provided in that order; the command invocation will look something like
```
uv run src.quant.main ./out/cells ./out/cell_layers ./out/foci [...options]
```

This will save all CSVs in the `out/cells`, `out/cell_layers`, and `out/foci` subdirectories.

### Options

In addition to arguments, there are many [options](https://en.wikipedia.org/wiki/Command-line_interface) which you may, but do not have to, provide. (In reality, the command will not do anything useful if you don't provide the options.) These options are all documented in the help text, which you can view with

```
uv run src.quant.main --help
```

#### `root`

This option tells the `batch_inventory` function what folder to look to to find your image files. This should usually be set to your data folder:

```
uv run src.quant.main ./out/cells ./out/cell_layers ./out/foci --root ../data
```

No images outside the root will be processed. This also determines where, precisely, the CSVs are saved; the structure of each of the output directories will mirror the `root` directory.

#### `include`

Includes particular images in the batch inventory by a glob pattern evaluated with respect to the `root` folder. By default, this will be set to include all ND2 files in all subdirectories of the `root` folder.

A glob pattern is essentially a template that will "match" certain files. A glob pattern can be as simple as a file name or path, or it can include wildcards. 

`*` matches any sequence of characters without slashes, and `**/*` matches any sequence of characters at all.

| Pattern | Matches | Does not match |
|---|---|---|
| **`*`**`.nd2` | **`foo`**`.nd2`<br>**`bar`**`.nd2`<br>**`baz`**`.nd2` | `foo/bar.nd2`<br>`baz.tif` |
| **`*`**`.tif` | **`foo`**`.tif`<br>**`bar`**`.tif`<br>**`baz`**`.tif` | `foo/bar.tif`<br>`baz.nd2` |
| **`**`**`/`**`*`**`.nd2` | **`foo`**`.nd2`<br>**`bar`**`/`**`baz`**`.nd2`<br>**`foo/bar`**`/`**`baz`**`.nd2` | `foo.tif`<br>`bar/baz.tif` |
| **`**`**`/`**`*`**`.tif` | **`foo`**`.tif`<br>**`bar`**`/`**`baz`**`.tif`<br>**`foo/bar`**`/`**`baz`**`.tif` | `foo.nd2`<br>`bar/baz.nd2` |
| `foo/`**`*`**`.nd2` | `foo/`**`bar`**`.nd2` | `baz/bar.nd2` |
| `foo/bar.nd2` | `foo/bar.nd2` | `foo/bar.tif`<br>`foo.tif`<br>`bar.tif` |

See [the gitignore pattern matching documentation](https://git-scm.com/docs/gitignore) for more detailed information.

Include all TIFFs:
```
uv run src.quant.main ./out/cells ./out/cell_layers ./out/foci --root ../data --include "**/*.tif"
```
Include all ND2s:
```
uv run src.quant.main ./out/cells ./out/cell_layers ./out/foci --root ../data --include "**/*.nd2"
```

You can add the option multiple times, for instance to include all TIFFs and ND2s:
```
uv run src.quant.main ./out/cells ./out/cell_layers ./out/foci --root ../data --include "**/*.nd2" --include "**/*.tif"
```

#### `exclude`

Works like the opposite of [`include`](https://github.com/elevengs/pipeline/wiki/Inventory-%E2%80%90-Command-Line-Guide#include).

Include all TIFFs except the labels (they will be automatically included anyway):
```
uv run src.quant.main ./out/cells ./out/cell_layers ./out/foci --root ../data --include "**/*.tif" --exclude "**/*_labels.tif"
```

