**Outline:**
* [Text Placement and Balancing](#text-placement-and-balancing)
* [Placing Text](#placing-text)
    * [Placing Text with a Spreadsheet](#placing-text-with-a-spreadsheet)
    * [Placing Text with a Script](#placing-text-with-a-script)
* [Formatting Text](#formatting-text)
    * [Set up Styles](#set-up-styles)
    * [Styling Tricks](#styling-tricks)
    * [Changing Text Size](#changing-text-size)
        * [Sizing The Fast Way](#sizing-the-fast-way)
        * [Sizing The Long Way](#sizing-the-long-way)
    * [Crossbar-I](#crossbar-i)
    * [Em Dash](#em-dash)
* [Replacing Text](#replacing-text)
    * [Basic Replacing](#basic-replacing)
    * [Advanced Replacing](#advanced-replacing)
* [Balancing Text](#balancing-text)
    * [To Break or Not to Break](#to-break-or-not-to-break)
    * [Balancing with Scripts](#balancing-with-scripts)
        * [Setup Balancing Scripts](#setup-balancing-scripts)
        * [Using Balancing Scripts](#using-balancing-scripts)
    * [Balancing without Scripts](#balancing-without-scripts)
* [Centering Text](#centering-text)
    * [Set Up Centered Alignment](#set-up-centered-alignment)
    * [Different Balloon Shapes](#different-balloon-shapes)
        * [Perfect Ovals](#perfect-ovals)
        * [Oddly Shaped Balloons](#oddly-shaped-balloons)
        * [Butted Balloons](#butted-balloons)
* [Asides](#asides)

# Text Placement and Balancing
This guide will cover typesetting in InDesign only. I don't have much experience typesetting in Photoshop, and I wouldn't recommend it unless you're explicitly asked to typeset in Photoshop. 

There are three steps to typesetting: 
1. Placing text frames
2. Placing text into frames
3. Formatting and balancing text

<img src="https://github.com/saraoswald/lettering-tutorials/blob/master/resources/typesetting/typeset-page-balloon.png?raw=true" width=600>

There's no correct order to this process, but I recommend doing each step in batches, by panels, pages, or even chapters. Here's what this process looks like if you do a whole page at a time: 

<img src="https://github.com/saraoswald/lettering-tutorials/blob/master/resources/typesetting/typeset-page-whole.png?raw=true" width=850>

Text should be placed on its own layer, separate from the art and images. This makes it possible to lock the layers you're not using while you're typesetting so that you don't mess up your previous work. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/layers-panel-locked.png" width=450>

# Placing Text
Getting the text from the script into InDesign is a very important step, and everyone has a different method for getting it done. 

Every publisher has a different script format, but for the purposes of this guide I'll just be using this tab-delimited script: 

	1.1	Caption:	It is a truth universally acknowledged, that a single man in possession of a good fortune, must be in want of a wife.
		Mrs. Bennet: 	My dear Mr. Bennet,
		Mrs. Bennet:	have you heard that Netherfield Park is let at last?
		Mr. Bennet:	I had not.
		Mrs. Bennet: 	But it is,
		Mrs. Bennet:	for Mrs. Long has just been here, and she told me all about it.
		FX:		SIIIGH
	.2	FX:		GRR
		Mrs. Bennet:	Do not you want to know who has taken it?
		Mr. Bennet:	You want to tell me, and I have no objection to hearing it.
		Mr. Bennet:	What is his name?
		Mrs. Bennet:	Bingley.
		Mr. Bennet:	Is he married or single?
		Mrs. Bennet: 	A single man of large fortune—four or five thousand a year.
		Mrs. Bennet/aside:	What a fine thing for our girls! ☆
		Mr. Bennet: 	How so? how can it affect them?
	.3	FX:		SILENCE
	.4	Mrs. Bennet: 	You must know that I am thinking of his marrying one of them.
		Mrs. Bennet/aside:	You have no compassion on my poor nerves.
		Mr. Bennet: 	You mistake me, my dear. 
		Mr. Bennet:	I have a high respect for your nerves. They are my old friends.
		Mr. Bennet:	I have heard you mention them with consideration these twenty years at least.
		Mr. Bennet: 	But I hope you will get over it, and live to see many young men of four thousand a year come into the neighbourhood.
	.5	Mrs. Bennet: 	It will be no use to us, if twenty such should come since you will not visit them.
		Mr. Bennet:	Depend upon it, my dear, that when there are twenty, I will visit them all.

## Placing Text with a Spreadsheet
This method is recommended if you don't want to bother with scripts and you want to avoid using your mouse. 
I'll demonstrate using Google Sheets since it's free, but feel free to use whatever spreadsheet software you want. This works best with tab-delimited scripts like shown above.

### Setting up the Spreadsheet
1. Create a new spreadsheet.
2. Open your script, and copy all of its text. Paste it into your spreadsheet.
3. Format the spreadsheet as you'd like, adding colors and conditional formatting to draw your attention. 
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-placement-spreadsheet.png" width=600>

### Using the Spreadsheet
1. In InDesign, use the Type Tool (`T`) to draw a text frame over a balloon.
    * (optional) drawing all the frames on a page — or even a chapter — can help streamline your workflow
2. Press `CMD + Tab` to switch to your spreadsheet.
3. Use `Arrow Keys`, `Enter`, `Tab` to navigate to the next cell with text you'd like to copy. 
4. Press `CMD + C` to copy the text inside the cell. 
5. Press `CMD + Tab` to switch back to InDesign. 
6. Double-click on the text frame you made in Step 1, and press `CMD + V` to paste the text. 

## Placing Text with a Script
1. Install [Letterer Buddy](https://github.com/saraoswald/InDesign-Scripts/blob/master/lettererbuddy.jsx) (See [How to Install Scripts](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
    * (optional) Also install [Go to Next Line](https://github.com/saraoswald/InDesign-Scripts/blob/master/lettererbuddy%20-%20Go%20to%20Next%20Line.jsx) and [Go to Previous Line](https://github.com/saraoswald/InDesign-Scripts/blob/master/lettererbuddy%20-%20Go%20to%20Prev%20Line.jsx), and assign them to keyboard shortcuts. These will make it easier to navigate the script quickly.
2. Save your script as a plain text file (.txt). In Word, this is one of the options in the `Save As` dialog.
3. Run Letterer Buddy (See [How to Use Scripts](https://github.com/saraoswald/Manga-Scripts#how-to-use-scripts-in-indesign))
4. Click on `Load Script` at the bottom of the panel, under `Actions`. Choose the .txt file you created in Step 2.
5. Select `Settings` at the top of the panel, and set the `Paste from Column` option to whichever column the text is in.
    * For example, if your script looked like this, the `Paste from Column` would be `3`:

|  |  |  |
| -- | -- | -- |
| Page 1 |  |  |
| 1.1 | Caption: | It is a truth universally acknowledged, that a single man in possession of a good fortune, must be in want of a wife. |
|  | Mrs. Bennet: | My dear Mr. Bennet, |
|  | Mrs. Bennet: | have you heard that Netherfield Park is let at last? |

6. Click on `Script` at the top of the panel to bring you back to the script. 
7. If you already have text frames placed, simply click on a frame to insert the active line in the script. If not, you can draw a text frame, and then press `Escape` to insert the active line in the script. 

A video of this process in action can be found here: [https://twitter.com/salinsley/status/1347979426387132417](https://twitter.com/salinsley/status/1347979426387132417)

***
# Formatting Text

## Set up Styles
Using InDesign styles is useful not only for creating font samples, but also while typesetting. Instead of remembering which style you're using for flashbacks, you can make InDesign remember that for you. 

There are three style types that we'll be working with. They each have their own Panel that you can find under `Window > Styles`: 
* Object Styles
* Paragraph Styles
* Character Styles

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-style-breakdown.png" width=550>

**To create a new style,** click the `Create new style` button in the bottom right corner, or go to the panel's options menu (hamburger icon) to select `New Object Style...`.

**To edit a style,** right-click on its name and select `Edit [Style Name]...`. 

Whatever styles are selected will be used by the Text Tool (T) as the default. For example, in the case below, if I created a new text frame, it would have the Object Style "Centered" and the Paragraph Style "Dialogue"

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/styles-panels.png" width=350>

## Styling Tricks
Besides the ability to automatically [center text](#set-up-centered-alignment), here are some extra useful tricks that Styles can do. 

### Character Styles
* **Faux Italics** 
    * If your font doesn't have italics, you can use Skew to simulate it, and a Character Style to keep track of how much you used
    * `Advanced Character Options` > `Skew`
* **Special Glyphs**
    * If you're using a different font to bring up heart and star glyphs, you can keep track of which font you used by creating a Character Style

### Paragraph Styles
* **Leading Percentage**
    * Using the `(Auto)` leading in InDesign makes it easier to scale text on the fly, as you don't have to change both the size and leading every time.
    * The `(Auto)` leading is calculated from a given paragraph's Auto-Leading Percentage. Edit it under `Justification` > `Auto-Leading`.
        * e.g. if your font looks great at **7pt Font Size** and **8pt Leading**, the percentage would be **114%**
            * `8 / 7 * 100 ~= 114.2857`


## Changing Text Size
Your base "Dialogue" [Paragraph Style](#set-up-styles) should have a basic font size assigned to it (e.g. 7 pt)
### Sizing The Fast Way
1. [Set the Auto-Leading on your paragraph style proportionally](#paragraph-styles). 
2. Set the Leading to `Auto` in your paragraph style (`Paragraph Style Options > Basic Character Formats > Leading`). 
3. Go to `Preferences > Units & Increments > Keyboard Increments`. Adjust the `Size/Leading` setting to be `0.5 pt` (or whatever you want. I think the default is 2pt, which is really big). Click `OK`. 
4. With a text frame selected, use the keyboard shortcut `Shift + CMD + ,` to decrease the font size and `Shift + CMD + .` to increase font size. Repeat as necessary. The leading will change automatically with the text. 

### Sizing The Long Way
1. Using the Character Panel (`Window > Type & Tables > Character`), select a different font size, either by entering a new number or using the incremental arrows. 
2. Edit the Leading setting proportionally.

## Crossbar-I
Consult your publisher's style guide for rules on when to use the crossbar-I glyph. If it's not specified, then I recommend using [Blambot's guidance](https://blambot.com/pages/lettering-tips#gallery-1). 

Depending on your font and the age of the file you have, the crossbar-I glyph may show up automatically, or it may be mapped to a different key. [See the guide on using fonts for more information.](./Fonts#using-fonts) 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-crossbar-i.png" width=500>

## Em Dash
Like with the crossbar-I, consult your publisher's style guide for rules on how em dashes (—) should be formatted. If it's not specified, feel free to use the default behavior of the font you're using. 

Some fonts use a double-dash (--) glyph for em and en dashes, and your publisher might ask you to change them to long dashes. I recommend: 
- Changing the character to a hyphen 
- Using a [Character Style](#set-up-styles) set to 200% Horizontal Width

You can do this either by [running a script on each text frame](https://github.com/saraoswald/Manga-Scripts/blob/master/Manga%20Em%20Dash.js), or by using InDesign's Find/Replace feature while finishing a book. 
Here's an example query that you could use, substituting your specific font name: 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/em-dash-query.png" width=500>

***
# Replacing Text
There are a number of reasons why we would want to replace text programmatically as letterers. The script could be unedited and full of mistakes, there might be a common replacement you need to do (e.g., `<3` -> `♡`), a particular font may need a pipe symbol (`|`) to get crossbar-I's, etc. This guide will give you some guidance and show you some best practices. 

## Basic Replacing

The Find/Replace window in InDesign is incredibly powerful, and we'll go over some of its most useful features. You can open this dialog by pressing `CMD + F` or navigating to `Edit > Find/Replace` in the top menu bar. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-replace-id.png" height=500>

You can do basic text replacement in the `Find what:` and `Change to:` fields. Both of these fields have a handy menu for inserting special characters. For example, if you wanted to change all instances of two hyphens to be an em dash, you can use the `@` menu to select the em dash character, instead of remembering what the combination is on your keyboard. Selecting `Hyphens and Dashes > Em Dash` will insert the special character that InDesign recognizes as an em dash (`^_`):

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-replace-id-emdash.png" height=500>

In addition to searching for basic text, you can also search by text styles. If you click inside the `Find Format:` or `Change Format:` fields, you will have access to a dialog where you can specify Fonts, Tracking, Character Styles, Paragraph Styles, Font Weights, Colors, etc. 

Here is an example of how you can replace one font with another, perhaps because you got feedback in revisions to replace it:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-replace-id-format.png" height=500>

If you navigate to the `Color` tab in the Find/Replace dialog, you'll be able to replace colors as well. You could use this to consolidate colors, or to replace Registration Black with true Black: 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-replace-id-color.png" height=500>

## Advanced Replacing
If you're comfortable with regular expressions, you'll be able to do more comprehensive text replacement in InDesign. If not, check out the examples below and consider poking around with writing one yourself. 

Here are some common patterns I've used in the past. Copy the `Find what:` value into the `Find what:` field in the Find/Replace dialog, and likewise for the `Change to:` value.
| Description | Find what: | Change to: |
| ----------- | ---------- | ---------- |
| Replace two hyphens with an em-dash | -- | ^_ |
| Straight double quote to typographer's quote* | ^" | " |
| Straight single quote to typographer's quote* | ^' | ' |
| Convert an ellipsis into three periods on three lines | (?<!.)(~e\|\.\.\.)(?!.) | .\n.\n. |
| Add a line break after an honorific | (-)((san)\|(sama)\|(kun)\|(chan)\|(senpai)\|(sempai)) | $1~b$2 |
| Make capital I's at the beginning of a word lowercase | I(?=[\l\u-]) | i |
| Convert uppercase I's in the middle of a word to lowercase | (\l?)(I)(\l) | $1i$3 | 
| Remove extra whitespace at the end of a text frame* | \s+$ | |

(*) This is a default query included with InDesign, but I'm pasting it here both for perpetuity and because they're great. 

If you don't know what one of these would be used for, don't ask. If you do know, you're a real one. 

***
# Balancing Text
When letterers balance text, we're trying to get it to look as much like a "diamond" as possible. This is part of the Western comic book letterers' canon, and you can read more about it in [Blambot's lettering tips](https://blambot.com/pages/lettering-tips#gallery-5). 

Since manga letterers don't get to choose the shape of balloons, we have to make do with what we have.

Here are a couple different shapes of balloons, and the general shape you're trying to achieve with English text:

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-balanced-singles.png" width=600>

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-balanced-compound.png" width=400>

Some general guidelines: 
- Shape the text so that it matches the shape of the balloon, with the top and bottom lines being shorter than the middle ones.
- [Break words thoughtfully](#to-break-or-not-to-break).
- Leave at least one letter's width between the text and the balloon's border.
- In compound balloons, leave plenty of space between the blocks of text, keeping them separate with negative space.
- You can decrease the horizontal width of a line to get it to fit, but more than a 6% decrease will look too noticeable. 
- **If a piece of text just absolutely won't fit in a balloon, it's okay to ask your editor for an alternate translation.** Don't sacrifice readability for the sake of squeezing a long translation into a balloon. Words look different on a script than on the page. 

## To Break or Not to Break
When you're balancing text, **readability is always paramount**. Try not to break too many words, but if you have to, here are some of the easiest targets:
- Compound words
    - e.g. basket/ball, some/thing, lunch/time, news/paper
- Honorifics
    - e.g. Natori-/san, Yamada-/kun, Mitsuki-/chan

Try your very best not to break: 
- Proper nouns (names, places, etc)
    - if you need to break a name, ask your editor how they'd prefer it to be broken, or if possible consult the kanji (e.g. Yama/shita)
- Non-English words
    - e.g. *wagashi*, *yakisoba*

InDesign has its own dictionary to break words, but feel free to search for the word name + "definition" to get a dictionary breakdown of a given word (e.g. `em·bar·rass·ing`)

## Balancing with Scripts
Balancing text can involve repetitive mouse-wagging, so, if you like using the keyboard to save your wrist from RSI, I recommend using scripts.
It takes a little bit of setup, but it saves a ton of time long-term.

### Setup Balancing Scripts
1. Save these four scripts (see [How to Save Scripts](https://github.com/saraoswald/Manga-Scripts#the-fast-and-simple-way) for directions on where to save them):
    * [Squeeze Frame - Horizontal - In.js](/Squeeze%20Frame%20-%20Horizontal%20-%20In.js)
    * [Squeeze Frame - Horizontal - Out.js](/Squeeze%20Frame%20-%20Horizontal%20-%20Out.js)
    * [Squeeze Frame - Vertical - In.js](/Squeeze%20Frame%20-%20Vertical%20-%20In.js)
    * [Squeeze Frame - Vertical - Out.js](/Squeeze%20Frame%20-%20Vertical%20-%20Out.js)
2. [Set the scripts from Step 1 to keyboard shortcuts.](https://github.com/saraoswald/Manga-Scripts#setting-up-keyboard-shortcuts)
    * The shortcuts I use, for example: 
        * `Squeeze Frame - Horizontal - In.js` = `Opt + A`
        * `Squeeze Frame - Horizontal - Out.js` = `Opt + D`
        * `Squeeze Frame - Vertical - In.js` = `Opt + S`
        * `Squeeze Frame - Vertical - Out.js` = `Opt + W`
3. Set [Add Break to Bottom.js](https://github.com/saraoswald/Manga-Scripts/blob/master/Add%20Break%20to%20Bottom.js) and [Add Break to Top.js](https://github.com/saraoswald/Manga-Scripts/blob/master/Add%20Break%20to%20Top.js) to keyboard shortcuts as in Step 2. 
    * The shortcuts I use: 
        * `Add Break to Bottom.js` = `alt + 0`
        * `Add Break to Top.js` = `alt + 1`
4. Set [Add Break to Second to Bottom.js](https://github.com/saraoswald/Manga-Scripts/blob/master/Add%20Break%20to%20Second%20to%20Bottom.js) and [Add Break to Second to Top.js](https://github.com/saraoswald/Manga-Scripts/blob/master/Add%20Break%20to%20Second%20to%20Top.js) to keyboard shortcuts as in Step 2. 
    * The shortcuts I use: 
        * `Add Break to Second to Bottom.js` = `alt + 9`
        * `Add Break to Second to Top.js` = `alt + 2`

### Using Balancing Scripts
1. Select a frame with [text already placed](#placing-frames), where the text is [centered vertically and horizontally](#centering-text).
2. Nudge the horizontal bounds in and out with the shortcuts you created in Step 3 of the [setup above](#setup-balancing-scripts).
3. (optional) Add breaks at the top and bottom of the balloon with the shortcuts you created in Steps 4 and 5 of the [setup above](#setup-balancing-scripts).
4. (optional) Continue to add breaks manually using `Shift + Enter` on your keyboard. **Note:** using `Shift + Enter` (line break) is different from `Enter` (Paragraph Break)
    * If you use `Shift + Enter`, you can use the script [Remove Breaks](https://github.com/saraoswald/Manga-Scripts/blob/master/Remove%20Breaks.js) to clear out all your manual breaks to start over. 
        * I have `Remove Breaks.js` set to `CMD + Enter`
5. Repeat Steps 2-4 as necessary.

The process should look something like this, completely without a mouse: 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-balacing-script-demo.gif" width=400>

## Balancing without Scripts
1. Select a frame with [text already placed](#placing-frames), where the text is [centered vertically and horizontally](#centering-text).
2. Using the Selection Tool (`Escape`, `V`) and holding `alt`, drag the horizontal bounds until the text looks close to the shape you want. 
3. Add breaks manually inside the text frame to balance.
4. Repeat Steps 2-3 as necessary.
    * **Note:** While editing text, you can use `Escape` to return to the Selection Tool 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-balacing-noscript-demo.gif" width=400>

***
# Centering Text
## Set Up Centered Alignment 
InDesign will take a lot of the guesswork out of alignment for you. Use [styles](#set-up-styles) to center text vertically and horizontally with:
* **Object Style Options:** `Text Frame General Options` > `Vertical Alignment`> `Align` > `Center`
* **Paragraph Style Options:** `Indents and Spacing` > `Indents and Spacing` > `Alignment` > `Center`
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/style-centered-object.png" height=350>
<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/style-centered-paragraph.png" height=350>

## Different Balloon Shapes

### Perfect Ovals
This is the most common shape. After [setting up centering with InDesign](#set-up-centered-alignment), use the Selection Tool (`V`, `Escape`) to move the frame handles to the top and bottom of the balloon.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-centered-demo-1.png" width=400>

### Oddly Shaped Balloons
If the balloon is an irregular shape, you should align it to the **center of gravity** to compensate for the extra whitespace. Notice how, when compared to the perfect oval, the vertical alignment is slightly lower.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-centered-demo-2.png" width=400>

### Butted Balloons
For balloons that are cut off by the panel border (a.k.a. butting), refer to your publisher's style guide. 

Some publishers ask that you align it based on the visible whitespace. In other words, align it to the "center of gravity". In this case, the horizontal alignment is slightly nudged up to compensate for the extra whitespace.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-centered-demo-3.png" width=400>

Some publishers ask that you align it to the inferred shape of the balloon. Imagine where the balloon would be, and then align it as close to that center while leaving at least a character's space between the text and the frame edge.

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/text-centered-demo-4.png" width=400>

# Asides
An **aside** is dialogue that's spoken outside of a balloon, usually to illustrate casual or offhand speech. They're usually drawn by hand and therefore flattened into the artwork, and you will have to retouch/redraw the art beneath it. 

Here are some common positions for asides to be in: 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/Asides_JP-placement.png" width=700>

As demonstrated in the first example, placement of asides in speech balloons can be tight, since Japanese can be written vertically. It can be tempting to try to place an aside exactly where the Japanese was, but remember that readability always comes first. 

Like all text placement, asides are subjective and vary widely. Before placing an aside, try to "read" the text first to get an idea of the flow of the panel. As a letterer, it's your responsibility to guide a reader's eyes across the page. 

Place asides so that they complement the reading order of dialogue text. Here are some examples of localized placement, with the reading order highlighted. 

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/Asides_placement-1.png" width=700>

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/Asides_placement-2.png" width=700>

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/Asides_placement-3.png" width=750>

Every panel is different, and this is just to illustrate the importance of good placement. **Guide the reader's eyes across the panel.**

<img src="https://raw.githubusercontent.com/saraoswald/lettering-tutorials/master/resources/typesetting/Asides_placement-full.png" width=750>

Asides often have hand-drawn hearts, stars, music notes, faces, etc. Unless you're very lucky, they won't be placed in a convenient spot for the English translation. Feel free to move them or replace them with a pretty font's glyph. (Tutorial coming soon...)