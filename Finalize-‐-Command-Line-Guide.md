The `finalize` command, exposed to the command line in [src/finalize/main.py](https://github.com/elevengs/pipeline/blob/master/src/finalize/main.py), takes in a set of images, their labels, and the [inventory CSVs](https://github.com/elevengs/pipeline/wiki/Inventory-%E2%80%90-Command-Line-Guide) and produces for each group:

1. Plots
    1. [Length vs. location](https://github.com/elevengs/pipeline/wiki/Length-Location-Plots)
    2. [Representative maps](https://github.com/elevengs/pipeline/wiki/Representative-Maps)
    3. Cell size histograms
2. Joint CSVs for all of the group's images

## Setup

Follow [the `inventory` command line guide](https://github.com/elevengs/pipeline/wiki/Inventory-%E2%80%90-Command-Line-Guide).
This should leave you with an `out` folder with CSVs for each image.

## Use

To run from the command line, you have a couple of options. First, make sure you [change directories](https://github.com/elevengs/pipeline/wiki/Terminal#changing-directories) to `pipeline`. Then, you can run the corresponding commands based on your setup:

1. UV: `uv run -m src.finalize.main [...arguments and options]`
2. Nix: `python -m src.finalize.main [...arguments and options]` 
3. Anaconda:
    1. `source .venv/bin/activate`
    2. `python -m src.finalize.main [...arguments and options]`

I will be using the UV format for the rest of this guide.

### Arguments

The command line version accepts one ["argument"](https://betterdev.blog/command-line-arguments-anatomy-explained/) which you must provide for the command to run: the `out` directory to write the groupwise plots and CSVs to.

I prefer to set this to `./out/final`.
Thus, the command invocation will, before adding any [options](https://github.com/elevengs/pipeline/wiki/Finalize-%E2%80%90-Command-Line-Guide#options), look something like 
```
uv run src.finalize.main ./out/final [...options]
```

### Options

In addition to arguments, there are many [options](https://en.wikipedia.org/wiki/Command-line_interface) which you may, but do not have to, provide. (In reality, the command will not do anything useful if you don't provide the options.) These options are all documented in the help text, which you can view with

```
uv run src.finalize.main --help
```

#### `root`

This option tells the `batch_inventory` function what folder to look to to find your image files. This should usually be set to your data folder:

```
uv run src.finalize.main ./out/cells ./out/cell_layers ./out/foci --root ../data
```

No images outside the root will be processed. This also determines where, precisely, the CSVs are expected to be found; the structure of each of the output directories will mirror the `root` directory. 