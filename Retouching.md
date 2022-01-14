**Outline:**
* [Practice Files](#practice-files)
* [File Types](#file-types)
     * [Batch Conversion](#batch-conversion)
* [Color Mode](#color-mode)
     * [Bitmap Conversion Method](#bitmap-conversion-method)
* [Tones](#tones)
     * [Tone Types](#tone-types)
* [Techniques](#techniques)
     * [Speedlines](#speedlines)
     * [Radial Gradients](#radial-gradients)
* [Tools](#tools)
     * [Photoshop](#photoshop)
          * [Actions](#actions)
          * [Zoom](#zoom)
          * [Lasso](#lasso)
          * [Magic Wand](#magic-wand)
          * [Quick Mask Mode](#quick-mask-mode)
          * [Brush](#brush)
          * [Clone Stamp](#clone-stamp)
          * [Content-Aware Fill](#content-aware-fill)
          * [Patterns](#patterns)
* [Batch Automation](#batch-automation-in-photoshop)

# Practice Files

I occasionally run [lettering challenges on Twitter](https://twitter.com/salinsley/status/1348283865476034561). I made these images, and anyone is free to use them for practicing. Also feel free to put them in your [portfolio](https://github.com/saraoswald/lettering-tutorials/wiki/finding-work#portfolio) if you'd like. 
* [Retouch Challenge 1](https://github.com/saraoswald/lettering-tutorials/blob/master/resources/retouch-challenges/Retouch%20Challenge%201.tif?raw=true)
* [Retouch Challenge 2](https://github.com/saraoswald/lettering-tutorials/blob/master/resources/retouch-challenges/Retouch%20Challenge%202.tif?raw=true)

All practice files found below in this guide: 
* [Speedlines Practice](https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/Speedlines%20Practice.tif)
* [Gradient Practice 1](https://github.com/saraoswald/lettering-tutorials/blob/master/resources/retouching/Gradient%20Practice%201.tif?raw=true)
* [Gradient Practice 2](https://github.com/saraoswald/lettering-tutorials/blob/master/resources/retouching/Gradient%20Practice%202.tif?raw=true)

***
The kind of file and amount of retouch you'll encounter vary from publisher to publisher, from artist to artist, from book to book. There's no away to cover every possible scenario, so this is a guide to some of the tools and techniques available to you. 

This guide assumes at least a basic understanding of the software it covers, so if you need a Photoshop 101, search for one of the many guides online. 

# File Types
It's your responsibility to maintain the resolution and quality of the art, and submit it in the format requested by the client. If you're ever unsure of which image files to use or what resolution or file format they should be submitted as, reach out to your client. 

## Batch Conversion
You can quickly convert a bunch of images at once using Photoshop's Batch functionality. 
1) [Create an Action](#actions) for converting the image's color mode and saving as the desired file type. 
2) Go to `File > Automate > Batch...`
3) Select the Action you created in Step 1, the source folder with all the images, and the destination folder. 

You can relink images that have already been placed in InDesign using the [Relink All Images](https://github.com/saraoswald/Manga-Scripts/blob/master/Relink%20All%20Images.js) script. ([How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))

If you'd like to be able to quickly switch between source and converted files in InDesign, you can bind the [Relink Image](https://github.com/saraoswald/Manga-Scripts/blob/master/Relink%20Image.js) script to a [keyboard shortcut](https://github.com/saraoswald/Manga-Scripts#setting-up-keyboard-shortcuts). 

# Color Mode 
The two main color modes you'll work with are Bitmap and Grayscale, unless you're working on full color pages. 
* **Bitmap** - Only black and white values. Many features are unavailable, such as multiple layers and the stamp tool preview. 
* **Grayscale** - Black, white, and gray values. Much more functionality. 

## Bitmap Conversion Method
If your client requires images to be submitted as Bitmaps and if you're retouching them as Grayscale, you'll need to pay attention to the conversion method.

**Note:** Each tool description below has an explanation of how to avoid creating gray values. By default, Photoshop tries to make a smooth look with anti-aliasing, but we don't want that!

When you select `Image > Mode > Bitmap...`, the `Method` section in the popup dialog will have a number of conversion methods. Here's a brief explanation of each:
* **50% Threshold** 
    * essentially erases all sub-100K values, which was catastrophic for the plain gray swatch
    * removes **all** aliasing on textures
    * most destructive method
* **Halftone Screen**
    * converts everything into a halftone texture
    * can be used to create your own halftone textures, but I recommend using Clip Studio Paint to do that if possible
    * halftone dots create a uniform "grid" look
* Pattern Dither
    * converts gray values into "specks" in a uniform grid
* Diffusion Dither
    * converts gray values into randomly-placed "specks"

The main way they differ is by how they handle gray values. Here's a quick diagram showing an expanded view of how gray is output in each conversion method: 

![](https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/bitmap-comparison.png) 


# Tones
Tones (also known as "halftones" or "screentones") are a way to reproduce shades of a color with only one ink. Here is an example of how a gray gradient (left) is represented as tones (right):

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tones-grays-comparison.png" width=400>

## Tone Types
Tones can look very different depending on the artist, the publisher, and when the comic was made. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-types.png" width=600>

### Physical Tones
Traditionally, artists used physical sheets of tone to shade their line art. Some artists still use it today, though it's fallen out of popularity with the rise of digital art. 

**Advantages**:
* Imperfection is pretty
* Nostalgic

**Potential Issues**:

* **Slipping** - As physical tones are glued onto the page, sometimes they slip. This means that, if you start retouching tone on one side of a block of text, it might not meet up perfectly when you get to the other side
* **Warping** - This is exaggerated in the example above, but physical tones are not always completely flat. This makes using Photoshop patterns to retouch areas of tone much more difficult
* **Shadows** - When the tones are digitized, sometimes the scanner picks up the overlap between the tones and paper. This overlap shows up as a shadow in the image file, which needs to also be removed when retouching an area.

### Digital Tones
Usually applied in Clip Studio Paint, digital tones have all the advantages of physical tones with none of the issues. 

**Advantages**:
* Very easy to replicate in CSP or Photoshop
* All of the tones are perfectly uniform
* Very compatible with CSP's tone creation and removal features

**Potential Issues**:
* Artists have access to thousands of custom patterns online. They can be really complex, and you likely won't be told where to find them

### Resized Digital Tones
One technique publishers use to avoid [moiré](https://en.wikipedia.org/wiki/Moir%C3%A9_pattern) in printed books is to resize the image, and allow the color conversion algorithm generate random fuzz around halftone dots. 

Notice how the original digital tone is completely uniform, while the resized tone varies a little bit with each dot.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-resized.png" width="400">


**Advantages**:
* Almost all the advantages of [digital tones](#digital-tones)
* Less moiré in print

**Potential Issues**:
* When using patterns in Photoshop, you might need to sample larger areas to make the tone look natural 
* Results may vary when using CSP's tone creation and removal 


# Techniques
The retouching process can be boiled down into three essential steps: 
1) **Remove** all the Japanese by selecting it and filling it in with white
2) **Replace** all of the halftone
3) **Redraw** any lines on top of the halftone

Below you can find a number of tools to help, but following those steps in that specific order is a recipe for success. 


## Speedlines

The image used in this guide can be downloaded [here](https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/Speedlines%20Practice.tif). (Copyright's mine, feel free to use however you want)

**Step 1**: Use the [Magic Wand](#magic-wand) to select the sound effect, and `Select > Modify > Expand...` to expand the selection until all of the black parts of the sound effect are selected.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/speedlines-step-1.png" width=400> 

**Step 2**: On a new Layer (`Shift + CMD + N`), fill the selection with white (`CMD + Delete` fills with background color, and `Option + Delete` fills with foreground), and then deselect with `CMD + D`.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/speedlines-step-2.png" width=400> 

**Step 3**: Style and place the sound effect's translation, trying to cover up as much of the original sound effect as possible. Here I have the retouch layer from Step 2 set to 50% Opacity so I can see the original:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/speedlines-step-3.png" width=400> 

**Step 4**: On a new Layer, draw in the speedlines. **You do not have to retouch underneath the sound effect**, and placing the sound effect first like we do in this guide is an excellent way to save time.

Here I'm using the [Polygonal Lasso Tool](#lasso) to create a selection. Next, fill with black the same way you did in Step 2. Repeat on all 
* The Pen tool and paths can do something similar to make selections, if you're more comfortable with that tool
* **Optional** - If you're redrawing speedlines often, there are paid apps that allow you to create dynamic rulers to draw against:
     * For Windows: [Lazy Nezumi](https://lazynezumi.com/) 
     * For Mac OS: [Hej Stylus!](https://hejstylus.com/)

A video of this process can be found [here](https://twitter.com/salinsley/status/1372924696061214729).

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/speedlines-step-4.png" width=400> 

**Step 5**: Zoom out, make sure there aren't any patches that need to be retouched, and BAM you're done!

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/speedlines-step-5.png" width=400> 

## Radial Gradients
**Step 1**: Identify clean tone, select the [Clone Stamp Tool](#clone-stamp) and sample from somewhere in the clean tone by holding `option`/`alt`

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/radial-gradient-step-1.png" width=400> 

**Step 2**: Use the Clone Source panel to transform the source as needed (this example uses the Horizontal Flip option). Align the source tone with the destination's tone. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/radial-gradient-step-2.png" width=400> 

**Step 3**: Draw the new tone, resampling as needed.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/radial-gradient-step-3.png" width=400>

And done!

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/radial-gradient-step-4.png" width=400>


***

# Tools

## Photoshop

Certain tools are not available in Bitmap files, or they have limited capabilities. Here's a list of the functions covered in this guide for quick reference: 

| Feature Name  | Grayscale  | Bitmap | Limited Bitmap Functionality |
|  ---: |  :---: | :---: | :---: |
| Layers |  X |   |   |
| Actions | X | X  |   |
| Zoom | X | X  |   |
| Lasso | X | X  |  |
| Magic Wand  | X |   |   |
| Quick Mask Mode | X |   |   |
| Brush | X |  X | X  |
| Clone Stamp | X | X | X  |
| Content-Aware Fill | X |   |   |
| Patterns | X |   |   |

I recommend [converting Bitmap images into Grayscale](#color-mode) if you will be doing a significant amount of work on them. The benefits of Grayscale images often result in cleaner and faster retouching. You have to be more careful not to add noise, but that can be avoided with a few simple steps outlined in this guide.

### Layers

**Always use at least new layer to retouch on.** It’s easier to see what you’ve already retouched, and it's easier to retrace your steps. 
I recommend using separate layers for replacing halftone and redrawing lines.

As you're retouching, you can hide and show the current layer with `Command + ,`, and you can also change the opacity of a layer to 50% (and toggle it with [Actions](#actions))

Access Layer Styles by double-clicking on a layer's name. Here are some useful styles you might need: 
- **Stroke** (add multiple strokes with the `+` icon)
- **Pattern Overlay** (covered below in [Patterns](#patterns))
- **Color Overlay**
- **Drop Shadow**
- **Outer Glow**

**To avoid grays**, set the blend mode of the layer and layer's styles to `Dissolve`. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/layer-blend-mode.png" width=600> 

### Actions
If you're doing something repeatedly, it's a good idea to use Actions to make your life easier. You can also map them to your keyboard and tablet buttons for easy access. 

To create an Action:
1) Open the Actions Panel 
2) Click the `+` icon at the bottom to create a new action. 
3) Perform whatever steps you want recorded
4) Click the stop-sign icon at the bottom of the Actions Panel to stop recording

Some useful things to save as Actions: 
* Expanding the selected area (`Select > Modify > Expand...`) for multiple pixel values
* Converting color modes and saving as various file types
* Setting the current layer's opacity to 50% and 100%
* Creating new layers with specific names and settings (perhaps one for retouching halftone and one for lineart)
* Applying common layer styles (like a white stroke)
* Setting the font family of some text
* Filling with a specific color (`Edit > Fill...`)
* Combining any of the above actions!

### Zoom
This might seem overly simple, but zooming out (`Command + -`) can help you see messy patches of retouched halftone!

Depending on your monitor's resolution, zooming out will force the tone to look more like the gray it's trying to mimic on paper. You'll be able to see defects in retouched halftone more clearly.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/zoom-retouch.png" width=800> 

You can find the raw, unretouched image from above to practice with [here](https://github.com/saraoswald/lettering-tutorials/blob/master/resources/retouching/Gradient%20Practice%201.tif?raw=true). 

### Lasso
**Shortcut**: `L`

**Great for**: 
- Quickly selecting a large areas of text that need to be removed (like aside text)
- Redrawing straight lines (including speed lines) 
- Mouse users

**Usage Tips**: 
- Hold `Shift` to add to your selection, or select the "Add to selection" option in the tool menu
- Press `Shift + L` to cycle through the different Lasso types
- Press `Esc` to remove all the points you've placed
- Press `CMD + Delete` to undo the last point you placed

**To avoid grays** - uncheck "Anti-alias" in the tool menu at the top of the window

### Magic Wand
**Shortcut**: `W`

**Great for**:
- Selecting whole sound effects to fill with white

**Usage Tips**: 
- Use `Select > Modify > Expand...` with 1-5px after selecting something to make sure you get all the fuzzy bits (you can set this + `Edit > Fill...` to an [Action](#actions) for easy access)
- Hold `Shift` (or select "Add to selection" in the tool menu) to add to the selection
- Hold `Option` to remove pixels from the selection

**To avoid grays** - uncheck `Anti-alias` in the tool menu at the top of the window

### Quick Mask Mode
**Shortcut**: `Q` (toggles the mode on and off)

**Great for**:
- Making selections via the Brush tool
- Quickly touching up selections made with the [Magic Wand](#magic-wand)

### Brush
**Shortcut**: `B`

If you have a drawing tablet, the Brush tool is perfect for redrawing lines. You can get by with just the default Hard Round Pressure Size brush, but feel free to experiment with other brushes. 

**Usage Tips**: 
- Hold `Shift` while drawing to straighten your line perpendicular to the canvas
- Hold `Shift` and click/draw two separate points to automatically draw a line between those two points
- Turn up the `Smoothing` in the tool options menu to smooth your brush strokes. This may slow down your computer as you draw, though
- Use `[` and `]` to quickly change the brush size (your drawing tablet likely has dedicated buttons for this)
- Press `X` to flip between foreground and background colors (and `D` to reset them back to black and white)
- Turn down the `Opacity` and `Flow` with the `Blending Mode` set to `Dissolve` to simulate a distressed texture

**To avoid grays** - set the Mode in the tool options menu to `Dissolve`

### Clone Stamp
**Shortcut**: `S`

**Great for**: 
- Retouching halftone and toned textures
- Redrawing speed lines

**The Clone Source Panel** 
The biggest advantage to converting Bitmap images to Grayscale is the ability to use the Clone Stamp's options.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/clone-source-options.png" width=600> 


The Horizontal and Vertical flip buttons are very useful, as well as the rotation angle.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/clone-source-flipping.png" width=600> 


<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/clone-source-rotate.png" width=600> 

**Usage Tips**:
- Decrease the opacity of the overlay to make it easier to line up the sample with where you're drawing.
- Use `alt/option + Shift` and the arrow keys to nudge the sample offset pixel by pixel
- If you're using a drawing tablet, I recommend sticking to the Hard Round brush (no pressure sensitivity) for filling, to prevent a splotchy fill. Only use pressure sensitivity if you're redrawing toned lineart
- Try to avoid sampling from tone you've reconstructed yourself
- Try to resample often to prevent striping
- [Zoom out often to spot defects](#zoom)
- In the tool options menu, I recommend checking `Aligned`. This will prevent you from having to resample every time you start a new stroke. 
- When retouching halftone, make sure to only rotate the source in increments of 90°. This will maintain the grid of the halftone. 

**To avoid grays**:
- in `Preferences > General`, set the `Image Interpolation` setting to `Nearest Neighbor (preserve hard edges)`
- set the Mode in the tool options menu to `Dissolve`

### Content-Aware Fill

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/contentaware-demo.png" width=600> 

**Location**: `Edit > Content-Aware Fill...` (this can also be set to a keyboard shortcut in `Edit > Keyboard Shortcuts...`)

The Content-Aware Fill functionality is very powerful in CC 2020+. You can select specific patches to sample from, and the computer will try its best to fill in the selection area. 

It can take some getting used to, and you'll quickly learn what its algorithm is and isn't good at recreating.

You can find the raw, unretouched image from above to practice with [here](https://github.com/saraoswald/lettering-tutorials/blob/master/resources/retouching/Gradient%20Practice%202.tif?raw=true). 

**Great for**: 
- Retouching art in areas where it's okay if the tone looks a little messy (like the area underneath a sound effect or text)
- Retouching large patches of flat tone from a small sample area

**Terrible for**:
- Redrawing lineart
- Large areas of tone that need to be picture-perfect

**Usage Instructions**:
1) Create a selection of tone that needs to be retouched. (Consider using [Lasso](#lasso), [Magic Wand](#magic-wand), and [Quick Mask Mode](#quick-mask-mode)).
2) Make sure the selection overlaps the source tone by a couple pixels at least. This will help the new tone to blend into its surroundings. You can expand the selection area easily with `Select > Modify > Expand...`. 
3) Activate the CAF dialog with `Edit > Content-Aware Fill...`
4) Using the [Brush Tool](#brush) (`B`), sample tone from the area surrounding the selection until the preview on the right looks nice.
5) Click `OK` or press `Enter`

**Usage Tips**: 
- **Save your file before you open the Content-Aware dialog.** This process is computationally intensive, and it can break Photoshop. 

**To avoid grays**
- Set the `Color Adaptation` in the tool options to `None`


### Patterns

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-demo-1.png" width=600> 

**Great for**: 
- Filling sound effects with tone
- Creating large areas of clean tone to retouch with
- Reusing assets across a book, or even a series if you're lucky

**Terrible for**:
- Gradient tones
- [Physical tones](#physical-tones)

**To create a Pattern:**
1. Select the `Rectangular Marquee Tool (M)`, and sample an area of tone (see [below](#sampling-tone))
2. Go to `Edit > Define Pattern...`, and give it a name if you want. Hit `OK`. 

**To use a Pattern:**
1. Create a new layer, and use the `Rectangular Marquee Tool (M)` to select a large area. Fill with white (`Edit > Fill...` or `CMD + Delete`).
2. (optional) Set the Layer Opacity to 50%.
3. Double-click on the layer in the Layers panel to bring up the `Layer Options` dialog. Click on `Pattern Overlay` to activate the pattern overlay and bring up its options. 
4. Under `Pattern Overlay > Pattern > Pattern`, click on the dropdown to select the tone pattern you'd like to use. Make sure that `Opacity` and `Scale` are set to `100`, and that `Angle` is set to `0`. 
5. (optional) With the Layer Options dialog still open, use your mouse/stylus to drag the layer around the canvas until it matches the art. If you set the opacity to 50% in Step 2, it should make it easier to line the dots up perfectly. 
6. Click `OK`. If the tone looks weird, you might need to resample the tone and start over. If you lowered the opacity in Step 2, make sure to return it to 100%.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-layer-style-dialog.png" width=600> 


**Usage Tips**: 
- If the tones are [resized](#resized-digital-tones), the tone will look more natural the larger your sample area is
- If your pattern is off by a pixel or two and you can't seem to get it to match up, you can rasterize and resize it like this: 
    - With the tone layer at 100% opacity, rasterize the pattern by right-clicking on the layer in the Layers panel and selecting "Rasterize Layer Style"
    - Set the tone layer to 50% opacity, and use Free Transform (`Edit > Free Transform` or `CMD + T`) to resize the tone area until it matches up with the source. 
    - Set the opacity back to 100% 

### Sampling Tone
The secret to creating seamless tone every time is to make sure the sample area is repeatable both horizontally and vertically. Here are two 

**Note:** your sampled area doesn't need to be a perfect square, or a square at all. These demos are oversimplified to show how samples work conceptually. 

**Imagine the Tone Repeating**
Imagine taking your sampled tone area and repeating it over and over to the right, and then again to the bottom. It should look like the tone you're trying to reproduce.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-sample-repeat.png" width=400> 


**Look at the Sample's Edges**

Look at the first row of pixels in your sample. They should exactly match the first row of pixels just outside the sample area. 

Here's what that looks like in the horizontal direction:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-sample-1.png" width=400> 

And here's what that looks like in the vertical direction:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/tone-sample-2.png" width=400> 

# Batch Automation in Photoshop
If you're doing the same task on every art file, it can be helpful to make Photoshop do the work for you. You create an Action, and tell Photoshop perform it on a whole bunch of files at once. 

**This feature can be found in PS 2020 under `File > Automate > Batch...`**

1) Open one of the files, and create an [Action](#actions) performing the steps that need to be automated. Close the file.
     - **Quick tip**: Don't include saving the file in your action. Leave that for the Batch dialog in the next steps
2) Open the Batch dialog under `File > Automate > Batch...`
3) Under the `Play` section, select the Action that you made in Step 1
4) Under `Source`, select `Folder` from the dropdown. Click `Choose...`, and select the folder of image files you'd like to convert. 
     - I recommend turning on "Suppress File Open Options Dialogs"
5) **Optional** - Under `Errors`, select "Log Errors to File" from the dropdown. Click `Save As...` to tell PS where to save the error log file.
6) Under `Destination`, select `Choose...`, and select the folder where you'd like the converted images to be saved. 
7) In the `File Naming` section, you can build the final file names. Here is an example of how to keep the same file name, but change the extension to ".tif":

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/retouching/batch-dialog.png" width=600> 

8) Click `OK`, and watch Photoshop do all the hard work for you. 