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

## 