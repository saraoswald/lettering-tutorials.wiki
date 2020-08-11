**Outline:**
* [What are all these lines?](#what-are-all-these-lines)
     * [InDesign Bleed, Trim, and Margin](#indesign-bleed-trim-and-margin)
     * [Additional Guides](#additional-guides)
* [Placing the art](#placing-the-art)
     * [Placing the art using a script](#placing-the-art-using-a-script)
     * [Placing the art manually](#placing-the-art-manually)
* [Sizing the art](#sizing-the-art)
     * [Determine Art Scale](#determine-art-scale)
     * [Sizing the art using a script](#sizing-the-art-using-a-script)
     * [Sizing the art manually](#sizing-the-art-manually)
* [Resizing a Lettered Page](#resizing-a-lettered-page)
* [General Placement Comments](#general-placement-comments)

***

# What are all these lines? 
## InDesign Bleed, Trim, and Margin
When we set up our InDesign document, we set a **bleed** and **margin** value. Those are important in printing because pages shift as they're cut, and you can read more on bleed [here](https://en.wikipedia.org/wiki/Bleed_(printing)). 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-trim-demo.png" width=500>

The space inside of the margin is sometimes referred to as the **safety**, so anything "placed outside the safety" is past the margin line in InDesign.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-safety.png" width=500>

## Additional Guides
If you're provided a template from your publisher, or you use the Initialize Document script [below](#placing-the-art-using-a-script), you may see additional guides on the inside of each page. This is the **Text Safety**. Its purpose is to prevent text from being at the very very edge of a printed page. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-spread-with-guides.png" width=450>

Try your best not to place text beyond the text safety, but it's not mandatory. Every page and every project is different, so ask your editor if you're ever unsure. 

**Note:** PDF Exports may change the color of the bleed, trim, and margin lines compared to how they appear as in InDesign. Sometimes proofreaders will mark corrections in the PDF referring to the color of the line, and you should figure out which line in InDesign this corresponds to. 

***

# Placing the art
## Placing the art using a script
The easiest way to place art is to use a script. Sometimes it doesn't work, but you should always try this first. 
1. Create a new document with the correct size specifications. (See [Making a preset](./Making-a-preset))
2. Run the [Initialize Document](https://github.com/papatangosierra/Manga-Scripts-for-Indesign/blob/master/Document%20Setup/Initialize%20Document.jsx) script. (See [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
     * Alternatively, if you don't want the extra setup actions that Initialize Document runs, you can use [Auto-Place Artwork from Folder](https://github.com/papatangosierra/Manga-Scripts-for-Indesign/blob/master/Art%20Placement/Auto-Place%20Artwork%20From%20Folder.jsx), though this tutorial will assume you're using Initialize Document.
3. Select your art folder from the selection menu. 
4. Wait for the art to be placed. This can take a long time, but there should be a progress bar. If there's no progress bar, and you've been waiting a long time, you might need to Force Quit InDesign and [place the art manually](#placing-the-art-manually).

## Placing the art manually
1. Create a new document with the correct size specifications. (See [Making a preset](./Making-a-preset))
2. From the Pages Panel (`Window > Pages`), double-click on the spread for A-Master to bring you to the master spread.

![Pages Panel](https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-pages-panel.png)

3. In the Layers Panel, make sure you have the Art layer selected (or whichever layer you want to place the art on). Using the Rectangle Frame Tool (`F`), draw a frame around both pages on the spread. Make sure to the frames go all the way to the bleed lines. 
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-master-frames.png" width=500>

4. Use the Pages Panel again to return to Page 1. (Alternatively, `CMD+J` opens the Go to Page feature, where you can type in `1`)
5. Make sure that your InDesign document has the correct number of pages. Use `Layout > Pages > Insert Pages...` to insert more pages, making sure to apply the A-Master master we just edited. 
6. Use `File > Place...` (`CMD+D`), and select the folder containing the art you want to place. 
     * if the art is in multiple folders, you can either: 
          * consolidate all the art into one folder
          * repeat Steps 6 - 7 multiple times for each folder
7. With your art loaded, you can click the frame we created on each page to place it. The art should be named to match the page number it corresponds to, though not always. Consult your reference book/PDF to make sure all your pages are placed as intended.
Some tips:
     * `Cmd+Z` works in this tool, so feel free to use it if you mess up. 
     * If your file is set up Right to Left, you can use the Links Panel to confirm the art is placed on the right page (e.g. 012.tif should show that it's placed on page 12 in the document)

# Sizing the art
This guide assumes you are not printing at the same dimensions as the original Japanese, and that you aren't working off of the original INDD files. This process is varies across publishers and even across editors, so take this section with a grain of salt.

American book sizes generally have a skinnier dimension compared to a Japanese tankobon, and some art doesn't have much leeway in the bleed to allow you to move the page around. A perfect 1:1 with the Japanese edition isn't always going to happen, but try your best and ask your editor for guidance.

Consider, for example, how a book originally published as 5" x 7" will have to be scaled up to be able to meet the bleed on 5" x 7.5" trim. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-book-size-comparison.png" width=500>

## Determine Art Scale 
1. After art files have been [placed](#Placing-the-art) correctly across the book, select a spread to use as your reference. Try to pick a spread that has a panel composition representative of most pages in the book. 
2. Use the Selection Tool (`V`) to select the art inside of the frame (either double-click, or single-click the concentric circle icon that appears as you hover over the frame).
3. Scale the art using the Scale X Percentage tool at the top of the window. We will adjust the exact position later, so just focus on getting a good scale size. **While scaling, these dimensions should always be constrained proportionally, and therefore should always be the same percentage**
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-page-scaling.png" width=500>

## Sizing the art using a script
1. [Determine a good scale](#determine-art-scale) to use across the whole book. You might need to test it out on a couple pages. 
2. Run [Position.js](https://github.com/saraoswald/Manga-Scripts/blob/master/position.js). (See [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
3. Enter the scale(s) you calculated before, check the `Scale` checkboxes, and hit `OK`.
4. Use Position.js in combination with trial and error to adjust the position of the pages. For example, though the scaling was correct on this page, it needed to be shifted 5px up and 9px right to meet the guides. Consistent placement makes [page numbering](./Page-Numbers) easier.
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-page-nudging.png" width=500>

5. Go through the book spread by spread, manually adjusting pages as needed.

## Sizing the art manually
The steps below are done so that all of the odd pages are sized, and **then** all of the even pages are sized. 
1. [Determine a good scale](#determine-art-scale) to use across the whole book. You might need to test it out on a couple pages. 
2. On the first odd-numbered page, use the Selection Tool (`V`) to select the art inside of the frame (either double-click, or single-click the concentric circle icon that appears as you hover over the frame).
3. Go to `Object > Transform > Scale...`, and enter the scale percentage you calculated. Make sure the `Constrain proportions for scaling` is turned on.
4. (optional) Go to `Object > Transform > Move`, and nudge the horizontal and vertical position so that the trim matches your reference book/PDF. 
5. Go to the next page down (the next odd page), select the art frame as in Step 2, and go to `Object > Transform Again > Transform Sequence Again` (`alt + CMD + 4`). 
6. Repeat Step 5 for all the remaining odd pages. 
7. Repeat Steps 1-6, except for all the even pages now.
8. Go through the book spread by spread, manually adjusting pages as needed.

# Resizing a Lettered Page
Once a page has been lettered, adjusting the size and position of the art can be tricky in InDesign. All of the text on the page has to be scaled at the same time as the background image, but the base image frame should be kept the same size. 
1. Select everything on the page, dragging your mouse with the Selection Tool (`V`, `Escape`). Hold shift and select the art inside of the base image frame. 
     * (Optional) Use [Select All on Page](https://github.com/saraoswald/Manga-Scripts/blob/master/Select%20All%20on%20Page.js) to do this automatically
2. Use `Object > Transform > Scale...` to change the scale of the page, and `Object > Transform > Move...` (or the Selection Tool and arrow keys) to shift the page around
     * (Optional) Set `Scale...` to a Keyboard Shortcut for fast access
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-resize-demo.gif" width=500>


## General Placement Comments

* Use the Japanese version provided to you (either physical or PDF) as a reference on where the art should be placed. You want the **trim** line in InDesign to match up with the edge of your reference.  

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-tanko-reference.png" width=600>

* Do not let unfinished art show up. This can be halftone, lineart, panel borders, etc. Everything showing inside of the bleed line should be finished art. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-trim-lineart.png" width=500> 