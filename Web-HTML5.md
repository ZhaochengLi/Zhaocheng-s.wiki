HTML: Hypertext Markup Language
===
### Overview:
- [Creating a Simple Page (HTML Overview)](#creating-a-simple-page)
- [Marking Up Text](#marking-up-text)
- [Adding Links](#adding-links)
- [Adding Images](#adding-images)
- [Table Markup](#table-markup)
- [Forms](#forms)

### Creating a Simple Page

1. How to write comments? Try using:

        <!-- comments -->

2. Introducing HTML elements

        <element name> Content Here </element name>
3. Basic document structure
    - A document type declaration (also called **DOCTYPE** declaration) that identifies this document as an HTML5 document. We need to put it as the first line of program.

            <!DOCTYPE html>
    - the entire document is contained within an **html** element. This element is called the **root element** because it contains all the elements in the document.

    - Within the **html** element, the document is divided into a **head** and a **body**

    - the **meta** elements within the **head** element provide information about the document itself. It can be used to provide all sorts of information, but in this case, it specifies the **character encoding**.

            <meta charset="utf-8">
    - Also it is mandatory in the **head** to have **title** element.
    - the **body** element contains everything that we want to show up in the browser window.

            <!DOCTYPE html>
            <html>
            
            <head>
                <meta charset="htf-8">
                <title> Title here </title>
            </head>

                <body>
                    Page content here
                </body>

            </html>

    - Block and inline elements. It is worth pointing out that the heading and paragraph elements start on new lines and do not run together as they did before. That is bacause by default, headings and paragraphs display as **block elements**.

    - Add an image using **img** element. 

            <img src="bird.jpg" alt="bird photo">
<hr>

### Marking Up Text

1. **Paragraphs**

        <p> it is a paragraph </p>
2. **Headings**

        <h1> ... </h1>
        <h2> ... </h2>
        <h3> ... </h3>
        <h4> ... </h4>
        <h5> ... </h5>
        <h6> ... </h6>

3. A horizontal rule, if you want to indicate that one topic or thought has completed and another one is beginning you can insert what is called in HTML5 a "paragraph-level thematic break" using the **hr** element. 

        <hr> // this will be a line-breaker~~~~

4. **Heading Groups**, it is common for headlines to have clarifying subheads or tagline. **hgroup** element indentifies a stack of headings as a "group". Browsers that support **hgroup** know to count only the "highest-ranked" heading in the outline and **ignore the rest**.

        <hgroup>
            <h1>A big heading<h1>
            <h2>Sub-heading<h2>
        </hgroup>
5. Lists
    - Unordered Lists, we can take that same unordered list markup and radically **change its appearance by applying different style sheets**.

            <ul>
                <li><a href="">Spurs</a></li>
                <li><a href="">Lakers</a></li>
                <li><a href="">Celtics</a></li>
                <li><a href="">Rockets</a></li>
            </ul>
    - Ordered Lists, if you do not want a numeberred list to start ar 1, you can use **start** element.

            <ol start="13">
                <li>happy new year</li>
                <li>happy christmas</li>
                <li>happy halloween</li>
            </ol>
    - Description Lists, it is used for any type of name/value pairs, such as terms and their definitions, questions, and answers, or other types of terms and their associated information.

            <dl> ... </dl> // A description list
            <dt> ... </dt> // A name, such as a term or label
            <dd> ... </dd> // A value, such as a descripttion or fefinition.

            <dl>
                <dt>Central Theorem</dt>
                <dd>The definition if it</dd>

                <dt>Left Theorem</dt>
                <dd>The definition if it</dd>

                <dt>Right Theorem</dt>
                <dd>The definition if it</dd>
            </dl>

6. More Content Elements
    - Long quotations

            <blackquote>
                <p>This is a long night, and the victory is surely worth fighting for.</p>
            </blackquote>    
    - Preformatted Text. **pre** element is an unique  element in that it is displayed exactly as it is typed -- including all the carriage returns and multiple character spaces. It is also displayed in a constant-width font(monospace) by default.

            <pre>
            This is an       big space and it keeps in pre element!
                       or the reutrn
            </pre>

    - Figures. The **figure** element is used for content that illustrate or supports some point in the text. A figure may contain an image, a video, a code snippet, text, or even a table -- pretty much anything that can go in the flow of web content -- and should be treated and referenced as **a self-contained unit**.

            <figure>
                <img src="piechart.png" alt="chart">
            </figure>

            // a caption can also be contained
            <figure>
                <pre><code> 
                body {
                    background-color: #000;
                    color: red; }
                </code></pre>
                <figcaption>
                    Sample CSS rule.
                </figcaption>
            </figure>
7. Organizing Page Content 
    - **Sections and articles**. Long documents are easier to use when they are divided into smaller parts. To divide long web documents into sematicssections, use the aptly named **section** element. Sections typically have a heading (inside the **section** element) and any other content that has a meaningful reason to be grouped together. The **section** element has a broad range of uses, for example, a document with information about typography resources has been divided into two sections **based on resource type**.

            <section>
                <h2>Typography Books</h2>
                <ul>
                    <li> ... </li>
                </ul>
            </section>

            <section>
                <h2>Online Tutorials</h2>
                <p>These are the best tutorials on the web.</p> 
                <ul>
                    <li>...</li>
                </ul>
            </section>
    - use the **article** element for self-contained works that could stand or **be reused** in a different context. It is useful for magazine or newspaper articles, blog posts, comments, or other items that could be extracted for external use. You can think of it as a specialized section element that answers the question **"Could this appear on another site and make sense" with "yes"**.
    
            <article>
                <h1>Get to Know Helvetica</h1> 
                <section>
                    <h2>History of Helvetica</h2>
                    <p>...</p>
                </section>
  
                <section>
                    <h2>Helvetica Today</h2> 
                    <p>...</p>
                </section>
            </article>

    - conversely a section in a web document might be comprised of a number of articles. The **section** and **article** elements are easily confused, particularly because it is possible to nest one in the other and vice versa. **Key in mind that is the content is self-contained and could appear outside the current context, it is best marked up as an article**.

    - **Aside(sidebars)**, the **aside** element identifies conetnt that is related but tangential to the surrounding content. It is a sematics meaning

            <p>We now have a number of methods for using beautiful fonts on web pages...</p>
            <aside>
                <h2>Web Font Resources</h2>
                <ul>
                    <li><a href="http://typekit.com/">Typekit</a></li>
                    <li><a href="http://www.google.com/webfonts">Google Fonts</a></li> 
                </ul>
            </aside>
    - **Navigation**. The new **nav** element gives developers a semantic way to identify navigation for a site.

            <nav>
            <ul>
                <li><a href="">Serif</a>/li> <li><a href="">Sans-serif</a></li> 
                <li><a href="">Script</a></li> <li><a href="">Display</a></li> 
                <li><a href="">Dingbats</a>/li>
            </ul>
            </nav>
    - **Headers and Footers**. The **header** element is used for introductory material that **typically appears at the beginning od a web page or at the top of a section or article**; The **footer** element is used to indicate the type of information that **typically comes at the end of a page or an article**, such as its author, copyright information, related documents, or navigation.

            <article>
                <header>
                    <h1>More about WOFF</h1>
                    <p>by Jennifer Robbins, <time datetime="11-11-2011" pubdate>November 11, 2011</time></p>
                </header>
                <p>...article content starts here...</p> 
                <footer>
                    <p><small>Copyright &copy;2012 Jennifer Robbins.</small></p> 
                    <nav>
                    <ul>
                        <li><a href="">Previous</a></li>
                        <li><a href="">Next</a></li> </ul>
                    </nav>
                </footer>
            </article>
    - **Addresses**. It is used to create an area for contact information for the author or maintainer of the document. It is generally placed at the end of document or in a section or article within a document. An **address** would be right at home in a **footer** element.

            <address>
            Contributed by <a href="../authors/robbins/">Jennifer Robbins</a>, <a href="http://www.oreilly.com/">O'Reilly Media</a>
            </address>
8. The Inline Element Roundup

    Element | Description
    --- | ---
    a | An anchor or hypertext link
    **abbr** | **Abbreviation**
    **b** | **Added visual attention, such as keywords(bold)**
    bdi | Indicates text that may have directional requirements
    bdo | Bidirectional override; explicitly indicates text direction (left to right, **ltr**, or right to left, **rtl**)
    br | Line break
    cite | Citation, a reference to the title of a work, such as a book title
    code | Computer code sample
    data | Machine-readable equivalent dates, time, weights, and other measurable values
    del | Deleted text; indicates an edit made to a document
    **dfn** | **The defining instance or first occurrence of a term**
    **em** | **Emphasized text**
    **i** | **Alternative voice (italic)**
    ins | Inserted text; indicates an insertion in a document
    kbd | Keyboard; text entered by a user (for technical documents)
    **mark** | **Contextually relevant text (highlighted text)**
    **q** | **Short, inline quotation**
    ruby, rt, rp | Provides annotations or pronumciation guides under East Asian typography and ideographs
    **s** | **Incorrect text (strike-through)**
    **small** | **Small print, such as a copyright or legal notice (displayed in a smaller type size)**
    samp | Sample output from programs
    **strong** | **Content of strong importance**
    span | Generic phrase content
    sub | Subscript
    sup | Superscript
    **time** | **Machine-readable time data**
    **u** | **Underlined**
    var | A variable or program argument (for technical documents)
    wbr | word break    

    - Examples

            <p>When checking out of the hotel, <strong>drop the keys in the red box by the front desk</strong>.</p>
            // strong indicates that a word or phrase as important

            // the abbr element provides useful information for search engines, screen renders, and other devices.
            // the title attribute provides the long version of the shortened term
            <abbr title="Points">pts</abbr>


