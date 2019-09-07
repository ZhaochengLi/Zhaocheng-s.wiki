CSS for Presentation
===
### Overview:
- [Cascading Style Sheets](#cascading-style-sheets)
- [Formatting Text (Plus More Selectors)](#formatting-text)
- [Colors and Backgrounds (Plus Even More Selectors and External Style Sheets)](#colors-and-background)
- [Thinking Inside the Box (Padding, Borders, and Margins)](#thinking-inside-the-box)
- [Floating and Positioning](#floating-and-positioning)
- [Page Layout with CSS](#page-layout-with-css)
- [Transitions, Transforms, and Animation](#transitions-transforms-and-animation)
- [CSS Techniques](#css-techniques)

### Cascading Style Sheets
Cascading Style Sheets (CSS) is the W3C standard for defining the presentation of documents written in HTML, and in fact, any XML language. Presentation, again, refers to the way the document is displayed or delivered to the user, whether on a computer screen, a cell phone display, printed on paper, or read aloud by a screen reader.

- [How It Works](#how-it-works)
- [The Big Concepts](#the-big-concepts)

#### How It Works
1. How it works?
- Start with a document that has been marked up in HTML.
- Write style rules for how you'd like certain elements to look.
- Attach the style rules to the document. When the browser displays the document, it follows your rules for rendering elements (unless the user has applied some mandatory styles, but we'll get to that later).

2. Writing the rules
- A style sheet is made up of one or more style instructions (called rules or rule sets) that describe how an element or group of elements should be displayed. **Each rule selects an element and declares how it should look**.

- In CSS terminology, the two main sections of a rule are the **selector** that identifies the element or elements to be affected, and the **declaration** that provides the rendering instructions.

- The **declaration**, in turn, is made up of a property (such as **color**) and its **value** (**green**), separated by a colon and a space.

        selector {property: values;} // or
        selector {
            property1: value1;
            property2: value2;
            proeprty3: value3;
            }

3. Attaching the styles to the document. We embedded the style sheet right in the document using the **style** element. That is just one of the three ways that style information can be applied to an HTML document.
- External style sheets. An external style sheet is a separate, text-only document that contains a number of style rules. It must be named with the *.css* suffix.
- Embedded style sheets. This is placed in a document using the **style** element, and its rules apply only to that document. **The style element must be placed in the head of the document**.

        <head>
            <title>Required document title here</title>
            <style>
                /* style rules go here */
            </style>
        </head>

- Inline styles. You can apply properties and values to a single element using **style** attribute in the element itself:

        <h1 style="color: red; margin-top: 2em">Introduction</h1>

#### The Big Concepts
- **Interitance**. You can use inheritance to your advantage when writing style sheets. For example, if you want all text elements to be rendered in the Verdana font face, you could write separate style rules for every element in the document and set the **font-face** to Verdana. *A better way would be to write a single style rule that applies the **font-face** property to the **body** element, and let all the text elements contained in the **body** inherit that style*. **Any property applied to a specific element will override the inherited values for that property**.

- **Conflicting Styles: the Cascade**. CSS allows you to apply several style sheets to the same document, which means there are bound to be conflict. The folks who wrote the style sheet specification anticipated this problem and advised a hierarchical stytem that assigns different weights to the various sources of style information. The **cascade** refers to what happens when several sources of style information vie for control of the elements on a page: **style information is passed down ("cascades" down) until it is overridden by a style command with more weight**.

- To prevent a specific rule from being overridden, you can assign "importance" with the **!important** indicator.

        p{color: blue !important;}

**Style Sheet Hierarchy** (from general to specific, items lower in the list will overrid items above them;)
- Browser default settings
- User style settings (set in a browser as a "reader style sheet")
- Linked external style sheet (added with the **link** element)
- Imported style sheets (added with the **@import** function)
- Embedded style sheets (added with the **style** element)
- Inline style information (added with the **style** attribute in an opening tag)
- Any style rule marked **!important** by the author
- Any stile rule marked **!important** by the reader (user)

**Rule Order**: if there are conflicts within style rules of identical weight, whichever one comes last in the list "wins". For example,

        <style>
            p {color: red;}
            p {color: blue;}
        </style>
        /* in this scenario, the paragraph will be blue. */

- **The box model**, it is the cornerstone of the CSS visual formatting system. The easiest way to think of the box model is that browsers see every element on the page (both block and inline) as being contained in a little rectangular box. You can apply properties such as borders, margins, padding and backgrounds to these boxes, and even reposition them on the page.

- **Grouped selectors**, if you ever need to apply the same property to a number of elements, you can group the selectors into one rule by separating them with commas.

        h1, h2, p, em, img {border: 1px solid blue;}

### Formatting Text
- [The Font Properties](#the-font-properties)
- [Changing Text Color](#changing-text-color)
- [Text Line Adjustments](#text-line-adjustments)
- [Underlines and Other "Decorations"](#underlines-and-other-decorations)
- [Changing Capitalization](#changing-capitalization)
- [Spaced Out](#spaced-out)
- [Text Shadow](#text-shadow)
- [Changing List Bullets and Numbers](#changing-list-bullets-and-numbers)

#### The Font Properties
At a glance, the font-related properties:
- **font-family**
- **font-size**
- **font-weight**
- **font-style**
- **font-variant**
- font

##### font-family: to specify a font or list of fonts (known as a font stack)
- Value: one or more font or generic font family names, separated by commas / inherit
- Default: depends on the browser
- Applies to: all elements
- Inherits: yes
- Examples:
    
        body {font-family: Arial;}
        p {font-family: "Duru Sans", Courier, monospace;}
        // notice for font names with character space, we must use quotation marks.

- Why do we need to list more than one font? It is because browsers are limited to displaying fonts they have access to. So CSS allows us to provide a list of back-up fonts, or font stack. If the first specified font is not found, the browser tries the next one, and down through the list until it finds one that works.

- Generic font families. There are five of them, when you specify a generic font family, the browser chooses an available font from that stylistic vategory. Generic font family names do not need to be capitalized.
    - serif, ex., **Times**, **Times New Roman**
    - sans-serif, ex., Arial, Arial Black, Verdana
    - monospace, ex., Courier, Courier New
    - cursive, ex., Apple Chancery, Comic Sans
    - fantasy, ex., Impact, Western

- Best Font Stack Combinations, we here only mention one:

        Monospace: "Andale Mono WT", "Andale Mono", "Lucida Console", "Liberation Mono", "Courier New", Courier, Monospace;

##### font-size: to specify the size of the text
- Value: length unit / pertentage / xx-small / x-small / small / medium / large / x-large / xx-large / smaller / larger / inherit
- Default: medium
- Applies to: all elements
- Inherits: yes
- Examples: 

        h1 {font-size: 1.5em;}
        h2 {font-size: 150%}
- Percentage values: usually, the **body** element has been specified as 100% of the default text size (generally 16 pixels).

**CSS Units of Measurement**, ther are two categories:
- Realtive units: they are based on the size of something else, such as the default text size or the size of the parent element.
    - **px**, pixel, considered relative in CSS2.1 because it varies with display resolution.
    - **em**, a unit of measurement equal to the current font size.
    - **ex**, x-height, approximately the height of a lowercase "x" in the font.

- Absolute units: **it should be avoided for web page style sheets because they are not relavant on computer screens. However, if you are creating a style sheet to be used when the document is printed**, they may be just the ticket.
    - **px**, pixel, predefined as an asolute measurement equal to 1/96 of an inch in CSS3.
    - **pt**, points (1/72 inch)
    - **pc**, picas, 1 picas = 12 points = 1/6 inch
    - **mm**, millimeters
    - **cm**, centimeters
    - **in**, inches

**em measurements**: it is calculated as the distance between baselines when the font is set without any extra space between the lines. **For text width with a font size of 16 pixels, an em measures 16 pixels; for 12-pixel text, an em euqals 12 pixels, and so on**.

**Keywords**, they are predefined absolute keywords: xx-large, x-large, large, medium, small, x-small, xx-small. The keywords *do not correspond to particular measurements, but rather are scaled consistently in relation to one another*. *medium* is set as default in current browser. The relative keywords, *larger* and *smaller*, are used to shift the size of text relative to the size of the parent element text. The exact amount of the size change is determined by each browser and is out of control.

##### font-weight:
- Value: normal / bold / bolder / lighter / 100 / 200 / 300 / ... / 900 / inherit
- Default: normal
- Applies to: all elements
- Inherits: yes
- Examples:

        dt {font-weight: bold;}

##### font-style: 
- Value: normal / italic / oblique / inherit
- Default: normal 
- Applies to: all elements
- Inherits: yes
- Examples:
  
        strong {font-style: italic;}

##### font-variant: this is a separate font design that uses **small uppercase-type letters in place of lowercase letter designs**
- Value: normal / small-caps / inherit
- Default: normal
- Applies to: all elements
- Inherits: yes

##### font: the shortcut
- Value: *font-style font-weight font-variant font-size/line-height font-family* / inherit
- Default: depends on default value for each proprty listed
- Applies to: all elements
- Inherits: yes
- Examples:

        h3 { font: oblique bold small-caps 1.5em/1.8em Verdana sans-serif; }

#### Changing Text Colors

##### color:
- Value: color value (name or numeric)
- Default: depends on the browser and user's preferences
- Applies to: all elements
- Inherits: yes
- Examples: 

        h1 {color gray;}
        h1 {color #666666;}

#### A Few More Selector Types
- Element selectors
- Grouped selectors
- Descendant selectors

