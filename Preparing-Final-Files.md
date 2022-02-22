**Outline:**
* [Exporting a PDF](#exporting-a-pdf)
* [Reversing a PDF](#reversing-a-pdf)
* [Preparing Image Files](#preparing-image-files)

***

After you're done lettering, you'll need to prepare all of your assets to send to your client. This guide will walk you through how to perform some common operations.

**NOTE:** Prepress duties are not considered a part of the letterer's duties. Prepress work should be compensated separately from lettering work. Prepress duties include:
* Preparing PDFs to send to the printer
* Calculating signatures and adjusting the book layout to compensate for color inserts
* Converting spot colors

The work of letterers and prepress professionals has been blurred over the years. Know that it _is_ additional work that you should be compensated for. Publishers should have trained in-house staff to perform these duties. 

***

# Exporting a PDF

To export a PDF so that a proofreader can provide corrections, follow these steps: 
1. Select `File > Export...`, or press <kbd>command</kbd> + <kbd>E</kbd>
2. Provide a file name and destination, and make sure the `Format` is set as `Adobe PDF (Print)`
3. Select the `Adobe PDF Preset` for proofing. 
     * Ask your client if they have a PDF preset that they'd like you to use for proofs. If they don't, you can use [this one](https://github.com/saraoswald/lettering-tutorials/raw/master/resources/preparing-final-files/Proofing%20PDF%20Preset.joboptions). 
4. Click `Export`.

**Some tips for PDFs**:
* If your client is having issues opening your PDF because it's so large (1GB+), you can cut down on the size of the final PDF by reducing the size of the image files. If you're working on monochrome art, you can do this by converting all the images to flattened bitmaps. See [Preparing Image Files](#preparing-image-files) for more information. 
* Make sure you and your client are both viewing the PDF in Acrobat or Adobe Reader. There are a number of visual quirks that will appear in other PDF viewers, such as extra lines and malformed outlines.
* Working in manga, you might be asked to reverse the page order of a PDF, which can be done after exporting from InDesign. [See below for more information](#reversing-a-PDF)


*** 


# Reversing a PDF

## Reversing a PDF in Acrobat
You might be asked to reverse the page order of a PDF, for a variety of reasons. To do that in Adobe Acrobat, do the following: 
1) Open the PDF in Acrobat
2) Press <kbd>command</kbd> + <kbd>J</kbd> to open the JavaScript Debugger dialog
3) In the `View:` section, make sure that the dropdown has `Console` selected.
3) Copy this line, and then paste it into the text box in the `View:` section:
```JavaScript
for (i = this.numPages - 1; i >= 0; i--) this.movePage(i); 
```
4) Press <kbd>command</kbd> + <kbd>enter</kbd> to run the script. `Undefined` should show up on the next line underneath the script.
<img src="https://github.com/saraoswald/lettering-tutorials/blob/master/resources/preparing-final-files/reverse-debug-console.png" width="500">

5) The pages should now be reversed!

Note: Adobe Reader (the free version of Acrobat) doesn't allow users to use scripts, so this method won't work

*** 

# Preparing Image Files