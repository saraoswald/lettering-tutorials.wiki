**Outline:**
* [Reversing a PDF](#reversing-a-pdf)

***

After you're done lettering, you'll need to prepare all of your assets to send to your client. This guide will walk you through how to perform some common operations.

**NOTE:** Prepress duties are not considered a part of the letterer's duties. Prepress work should be compensated separately from lettering work. Prepress duties include:
* Preparing PDFs to send to the printer
* Calculating signatures and adjusting the book layout to compensate for color inserts
* Converting spot colors

The work of letterers and prepress professionals has been blurred over the years. Know that it _is_ additional work that you should be compensated for. Publishers should have trained in-house staff to perform these duties. 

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