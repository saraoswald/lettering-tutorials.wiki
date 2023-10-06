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
* [Resizing a Book's Trim](#resizing-a-books-trim)
     * [Set the Liquid Page Rule in InDesign](#set-the-liquid-page-rule-in-indesign)
     * [Set the Liquid Page Rule with Scripts](#set-the-liquid-page-rule-with-scripts)
     * [Change the Document Size](#change-the-document-size)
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
2. Run [Place Art.js](https://github.com/saraoswald/Manga-Scripts/blob/master/Place%20Art.js). (See [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
3. Select your art files from the selection menu. 
4. Wait for the art to be placed. You should see images appearing on the pages and links appearing in the Links Panel. If not, you might need to [place the art manually](#placing-the-art-manually).

NOTE: IF you notice that all of the pages have a black border around them, that's coming from your document settings. To fix this, open the `Object Styles` window, right-click on `Basic Graphics Frame`, select `Edit "[Basic Graphics Frame]"`. Under `Basic Attributes`, select `Stroke`, and then select `[None]` to remove the stroke. Select OK, and the border should be gone from your frames. 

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


# Resizing a Book's Trim
Occasionally, you may be asked to resize a book that was lettered at the incorrect trim size. For example, the book may have been lettered as 5x7.5", but the final trim size *actually* needed to be 7x10". You can do this pretty quickly in InDesign. 

If the book you're resizing hasn't already been lettered, you can skip to [Change the Document Size](#change-the-document-size).

**NOTE:** You should save a backup version of your document before you start any of these steps. 

## Set the Liquid Page Rule in InDesign
1. Open the file in InDesign, and navigate to the base Master/Parent spread (`A-Master` is the default name in English InDesign)
2. Select the Page Tool from the toolbar. The keyboard shortcut is <kbd>shift</kbd> + <kbd>P</kbd>
3. Select both the left and right pages of the Master spread.
4. In the top menu bar for the Page Tool, change the `Liquid Page Rule` to be `Scale`:

![](https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-liquid-page-rule.png)

5. Repeat Steps 2 - 4 for any remaining Master Spreads that are not based on the first Master. 

## Set the Liquid Page Rule with Scripts
If you have a complicated InDesign file, you can manually set the liquid page rule for every page with this script. 

1. Open the file in InDesign. 
2. Run this script (See [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign). You may need to save this as a file like `Set Liquid Page Rule to Scale.js`):
```JavaScript
app.activeDocument.pages.everyItem().layoutRule = LayoutRuleOptions.SCALE;
```

## Change the Document Size
After you've changed the liquid page rule to be "Scale" for every page in your document (see [above](#set-the-liquid-page-rule-in-indesign)), you can now resize the document
1. Open the Document Setup by navigating to `File > Document Setup...`
2. Change the Page Size, Margins, and Bleed settings as necessary. You might want to uncheck `Preview` while you do this so that your computer doesn't slow down.
3. Press OK.
4. Make sure that the resize operation performed as expected. 

### Troubleshooting Document Resizing
**The document settings are the right size, but the art is off. How do I scale the art up/down by a couple percentage points?** 
> Head to the section on [Resizing a Lettered Page with Scripts](#resizing-a-lettered-page-with-scripts) for instructions on how to use [Scale Pages.js](https://raw.githubusercontent.com/saraoswald/Manga-Scripts/master/Scale%20Pages.js)


**Only pages with the base Master applied scaled correctly, and all the other Masters' pages didn't scale. How do I make them all scale regardless of what Master is applied?**
> You need to start over from the beginning, and make sure you [set the liquid page rule with a script](#Set-the-Liquid-Page-Rule-with-Scripts) this time. This will make sure that *every* page has the liquid page rule set to `Scale`. 


**Is there a way to unlock all the items in the document so that they're scaled with the page?**

> Yes, you can run this script to unlock every page item in the document: 
```JavaScript
app.activeDocument.pages.everyItem().pageItems.everyItem().locked = false;
```
> You can also combine this with the liquid page rule script from above, like so:
```JavaScript
app.activeDocument.pages.everyItem().pageItems.everyItem().locked = false;
app.activeDocument.pages.everyItem().layoutRule = LayoutRuleOptions.SCALE;
```


# Resizing a Lettered Page
Once a page has been lettered, adjusting the size and position of the art can be tricky in InDesign. All of the text on the page has to be scaled at the same time as the background image, but the base image frame should be kept the same size. 

## Resizing a Lettered Page Manually
1. Select everything on the page, dragging your mouse with the Selection Tool (`V`, `Escape`). Hold shift and select the art inside of the base image frame. 
     * (Optional) Use [Select All on Page](https://github.com/saraoswald/Manga-Scripts/blob/master/Select%20All%20on%20Page.js) to do this automatically
2. Use `Object > Transform > Scale...` to change the scale of the page, and `Object > Transform > Move...` (or the Selection Tool and arrow keys) to shift the page around
     * (Optional) Set `Scale...` to a Keyboard Shortcut for fast access
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-resize-demo.gif" width=500>

## Resizing a Lettered Page with Scripts
This method is essentially the same process as above, but the computer does everything for you. 
1. Run [Scale Pages.js](https://raw.githubusercontent.com/saraoswald/Manga-Scripts/master/Scale%20Pages.js) (See [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
2. Lock any layers that you do not want to be adjusted with this script. 
3. In the popup, provide a factor by which to scale page items and a range of pages. This script ignores page binding settings, so page 1 to the script is Page 1 to InDesign. 
4. Click `OK`. 



## General Placement Comments

* Use the Japanese version provided to you (either physical or PDF) as a reference on where the art should be placed. You want the **trim** line in InDesign to match up with the edge of your reference.  

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-tanko-reference.png" width=600>

* Do not let unfinished art show up. This can be halftone, lineart, panel borders, etc. Everything showing inside of the bleed line should be finished art. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-trim-lineart.png" width=500> 