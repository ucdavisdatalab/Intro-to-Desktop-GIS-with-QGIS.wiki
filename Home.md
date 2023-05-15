Welcome to the Intro-to-Desktop-GIS-with-QGIS wiki!


# Rendering Notes

To make a PDF of the workshop materials in one file:
1. If you haven't done it already, install pandoc.
1. Open your command line tool.
2. cd into the directory that contains the docs folder of your workshop's github repository.
3. Then, choose your own adventure:
* Mac: `pandoc -s *.md -o output.pdf --pdf-engine=xelatex`
* Windows: `pandoc -s @(Get-ChildItem *.md) -o output.pdf --pdf-engine=xelatex`
