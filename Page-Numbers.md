**Outline:**
* [Document Order (RtL or LtR)](#document-order-rtl-or-ltr)
* [Select a Starting Page](#select-a-starting-page)
* [Right to Left Documents](#right-to-left-documents)
     * [Setup the Master With a Script](#setup-the-master-with-a-script)
     * [Setup the Master Without a Script](#setup-the-master-without-a-script)
     * [Apply the Page Numbers Master](#apply-the-page-numbers-master)
* [Left to Right Documents](#left-to-right-documents)
     * [Reference Page Numbers](#reference-page-numbers)
     * [Placing Page Numbers](#placing-page-numbers)

***
# Document Order (RtL or LtR)
Manga is primarily published right to left these days, which can be a hassle when (English) InDesign is set up to only ever work left to right. If you're given a template, you can determine if the page binding is RtL or LtR by checking out the Pages Panel. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-doc-order.png" width=500>

RtL documents have some advantages: 
- you work from the top of the document to the bottom like you'd expect
- page numbers can be handled automatically
- navigating between pages is more simple (you don't have to do math to find the page in ID)

You may not get to choose which page binding direction to use. **Check with your client to confirm page binding direction before you start work.**

To change the binding direction on a **new** document, run [Set Binding Right to Left](https://github.com/saraoswald/Manga-Scripts/blob/master/Set%20Binding%20Right%20to%20Left.js). Initialize Document does step this automatically.

# Select a starting page
If your document is set up right to left, you can change the page number that the document starts at. This is useful if you aren't going to be working on pages like the Table of Contents, or if you're working on a chapter that doesn't start at page 1. 
1. From the Pages Panel, select the options menu (little hamburger in the top right corner). Select `Numbering & Section Options...`
2. Select `Start Page Numbering at:`, change the number value, and hit `OK`. In this example, I'm starting from Page 3, since the first two pages are not my responsibility:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-change-first-page.png" width=400>

***


# Right to Left Documents
## Setup the Master With a Script
1. If you used [Initialize Document](https://github.com/papatangosierra/Manga-Scripts-for-Indesign/blob/master/Document%20Setup/Initialize%20Document.jsx) as recommended [earlier in this guide](./Placing-and-sizing-art#placing-the-art-using-a-script), you should have a second Master that shows in the Pages Panel as `B-Master`. If not, then run [Add Guides and Page Numbers](https://github.com/papatangosierra/Manga-Scripts-for-Indesign/blob/master/Document%20Setup/Add%20Guides%20and%20Page%20Numbers.jsx).
     * For help installing scripts, see [How to use scripts in InDesign](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign)
2. Using the Pages Panel, double-click on the `B-Master` spread so that it can be edited. 
3. The `B`s show you where and how page numbers will appear, so edit their style and position as needed. 
4. Continue to [Apply the Page Numbers Master](#apply-the-page-numbers-master).

## Setup the Master Without a Script
1. Create a new Master in the Pages Panel by selecting the options menu (hamburger icon in the top right of the panel), and clicking `New Master...`. Fill out the fields with the following settings, and then hit `OK`:
     * Prefix: **B**
     * Name: **Master**
     * Based on Master: **A-Master**
     * Number of Pages: **2**
2. Confirm in the Pages Panel that you are viewing the `B-Master` Master. 
3. Using the Type Tool (T), create a text frame at the bottom of the left-hand page of the spread. To insert the page number variable in the text frame, go to `Type > Insert Special Character > Markers > Current Page Number`. It should appear as a `B` in the text frame for now. 
4. Repeat Step 3 for the right-hand page on the spread. 
5. Style both page number text frames as needed.
6. Continue to [Apply the Page Numbers Master](#apply-the-page-numbers-master).

## Apply the Page Numbers Master
(optional) If you're working on a single chapter in your InDesign file that starts on, say, page 101, make sure to [change the starting page of your document](#select-a-starting-page). 
1. To add page numbers, right-click on a page in the Pages Panel, and then select `Apply Master to Pages...`. In the popup, select `B-Master`, make sure the `To Pages:` field includes all the pages you want, and hit `OK`.
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-apply-master.png" width=400>

2. The placement might look weird, so move the text frame in the Master until it fits the art.
     * You can nudge the page number for a single page by right-clicking on it in the Pages Panel > `Override All Master Page Items`. Then use the Selection Tool and arrow keys to move the text frame. 
     * If all of the page numbers can't seem to align correctly, you might need to edit your art placement. I recommend using guides for this reason, as mentioned in the article on [placing and sizing art](/Placing-and-sizing-art#sizing-the-art-using-a-script)

***

# Left to Right Documents
## Reference Page Numbers
(optional)

If you're easily confused by page numbers, I recommend running [RtL Page Nums](https://github.com/saraoswald/Manga-Scripts/blob/master/RtL%20Page%20Nums.js). It creates non-printing numbers at the bottom of the screen that correspond to the actual book page for reference. 

For example, in a 198-page document, the InDesign page numbers here are 58-59, but the actual book pages are 141-140. (198 - 58 = 140)

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-fake-page-nums.png" width=700>

You can change the appearance by editing the `Hidden Page Numbers` Object Style that the script creates. 

Alternatively, you can reference the Links Panel to see the image file name that's linked to any given page. 

## Placing Page Numbers 
1. In A-Master, place vertical and horizontal guides approximately where you'd like page numbers to be positioned.
2. Create a new Paragraph Style with the name "Page Numbers", and set it to whatever style you'd like (you can change this later). 
3. With the `Page Numbers` Paragraph Style selected and the Type Tool (T), draw a text box on a page where you'd like to add a page number. If you're using a separate layer for page numbers, make sure to have it selected.
4. Align the text box with the guides from the Master spread, and adjust those guides if needed. 
5. Change the text box contents to the current page number. 
6. Repeat Steps 3-6 for the remaining pages that need to be numbered.

Finished pages should look something like this:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/layout/layout-ltr-page-nums.png" width="700" alt="A document laid out in a left-to-right format with both printing and non-printing page numbers">

Notice above how the guides make art and page number placement more uniform and streamlined. 