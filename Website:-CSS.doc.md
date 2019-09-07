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

