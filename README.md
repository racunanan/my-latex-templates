# My LaTeX Templates
These are just some LaTeX templates that I created for various personal uses.
I uploaded these here so that my friends and colleagues can get them without it being lost in their computers.
It may be of some use to you as well.
I'll most likely update this with new templates that I find useful later on.

Disclaimer: I am no LaTeX pro nor am I a graphic designer.

# VSCode Setup
If you are using VSCode, I would suggest installing the following extensions:
1. LaTeX Workshop by James Yu
2. LTeX+ Grammar and Spell Checker

I have also included a JSON file containing LaTeX-specific configurations that I use.
You may paste them into your own VSCode settings JSON.

## Specific Settings to Look for
There are some settings that I would like to give attention to.
1. `latex-workshop.latex.outDir` &mdash;
  This setting changes the output directory of LaTeX artifact files that are generated during compilation.
  This is also where the PDF file will be located.
  Providing a specific out directory is useful for organization.
2. `latex-workshop.latex.tools` &mdash;
  This setting specifies LaTeX commands that the compiler will use when compiling `.tex` files.
  You may also specify build arguments for each command, such as the custom out directory.
3. `latex-workshop.latex.recipes` &mdash;
  This setting provides custom build macros that you can choose from when compiling a LaTeX document.
  `latexmk` is the default build recipe that runs when you use the build shortcut.
  You may choose the specific build recipe in the TeX tab in your VSCode window (provided you downloaded the extension).
  This is especially useful (required even) when building LaTeX documents with glossaries.

<p style="text-align: center">
  <img src="./assets/vscode-tex-tab.jpg" alt="TeX tab in VSCode" />
</p>

# Some Notes
1. I only included the `.tex` files and some sample assets in the repo.
   You will have to build the `.pdf` file yourselves using your own LaTeX compiler or Overleaf.
   I made each file as standalone as possible to help make compilation easy.
2. Some of the files use assets from the `assets` folder.
   Feel free to replace them.
   Do note that moving the `.tex` files around may affect the file path for the images.
3. Some templates will have custom macros and commands between the `\usepackage` declarations and the `\begin{document}` proper.
   You don't have to modify them (feel free to experiment with them though).
   Just focus on editing the actual content.
