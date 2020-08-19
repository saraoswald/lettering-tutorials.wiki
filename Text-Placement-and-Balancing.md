**Outline:**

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

# Placing Frames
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
Besides the ability to automatically [center text](#set-up-centered-alignment), here are some useful tricks that Styles can do. 

### Character Styles
* **Faux Italics** 
    * If your font doesn't have italics, you can use Skew to simulate it, and a Character Style to keep track of how much you used
    * `Advanced Character Options` > `Skew`
* **Special Glyphs**
    * If you're using a different font to bring up heart and star glyphs, you can keep track of which font you used by creating a Character Style

### Paragraph Styles
* **Leading Percentage**
    * Using the `(Auto)` leading in InDesign makes it easier to scale text on the fly, as you don't have to change both the size and leading every time.
    * The `(Auto)` leading is calculated by 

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