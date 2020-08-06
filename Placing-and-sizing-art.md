# What are all these lines? 
When we set up our InDesign document, we set a bleed and margin value. Those are important in printing because pages shift as they're cut, and you can read more on bleed [here](https://en.wikipedia.org/wiki/Bleed_(printing)). 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-trim-demo.png" width=400>

**Note:** PDF Exports may change the color of the bleed, trim, and margin lines compared to how they appear as in InDesign. Sometimes proofreaders will mark corrections in the PDF referring to the color of the line, and you should figure out which line in InDesign this corresponds to. 

# Placing the art
## Placing the art using a script
The easiest way to place art is to use a script. Sometimes it doesn't work, but you should always try this first. 
1. Create a new document with the correct size specifications. (See [Making a preset](./Making-a-preset))
2. Run the [Initialize Document](https://github.com/papatangosierra/Manga-Scripts-for-Indesign/blob/master/Document%20Setup/Initialize%20Document.jsx) script. (See [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
* Alternatively, if you don't want the extra setup actions that Initialize Document runs, you can use [Auto-Place Artwork from Folder](https://github.com/papatangosierra/Manga-Scripts-for-Indesign/blob/master/Art%20Placement/Auto-Place%20Artwork%20From%20Folder.jsx), though this tutorial will assume you're using Initialize Document.
* You will need to also run 
3. Select your art folder from the selection menu. 
4. Wait for the art to be placed. This can take a long time, but there should be a progress bar. If there's no progress bar, and you've been waiting a long time, you might need to Force Quit InDesign and [place the art manually](#placing-the-art-manually).

## Placing the art manually
1. 