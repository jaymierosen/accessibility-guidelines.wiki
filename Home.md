# [Accessibility Guidelines](https://www.w3.org/TR/UNDERSTANDING-WCAG20/intro.html)

## The four principles

WCAG is broadly broken down into four principles — major things that web content must be to be considered accessible.

**1. Perceivable:** Users must be able to perceive it in some way, using one or more of their senses.

**2. Operable:** Users must be able to control UI elements (e.g. buttons must be clickable in some way, such as a mouse, keyboard, voice command, etc.).

**3. Understandable:** The content must be understandable to its users.

**4. Robust:** The content must be developed using well-adopted web standards that will work across different browsers, now and in the future.


***


### 1. Perceivable:

#### HTML and Accessibility

Semantic HTML is very important:

    + Easier to develop with
    + Better on mobile [semantic HTML is arguably lighter in file size than non-semantic spaghetti code, and easier to make responsive]
    + Good for SEO

The following is an example of using a button element over a generic div element. Using a button element in this case, where you have some sort of interaction, where the user is clicking on something, makes more sense here.

```
<div>Play video</div>
```

```
<button>Play video</button>
```

+ Try not to use use `<br />` tags to separate HTML elements.

+ Don't use dashes if you can avoid it. Instead of writing 5–7, write 5 to 7.

+ Expand abbreviations — instead of writing Jan, write January.

Here is an example of a simple page layout that should be a basis for all web pages:

```
<!DOCTYPE html>
<html lang="en">
<!-- head contains information we don't see on the web page -->
<head>
    <meta charset="UTF-8">
    <!-- this meta tag makes your page responsive in a browser -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- this meta tag makes your page responsive in a browser -->
    <title>Document Title</title>
    <!-- link to our stylesheet here -->
    <link rel="stylesheet" href="style.css">
    <!-- link to our stylesheet here -->
    <!-- or, you can add styles in a style tag but linking to a separate CSS stylesheet file is recommended -->
    <style>
        h1 {
            color: blue;
        }
        p {
            font-size: 18px;
        }
    </style>
</head>
<body>
    <!-- header & nav should be used across all web pages on a website -->
    <!-- the nav can be embedded in the header -->
    <!-- header beginning -->
    <header>
        <!-- each page should contain one h1 tag -->
        <!-- some theories argue you can have one h1 tag in each individual section/compontent on a web page -->
        <h1>Heading</h1>
    </header>
    <!-- header end -->
    <!-- main navigation in here -->
    <nav>
      <!-- common practice is to put a list here -->
      <!-- for example: -->
      <ul>
          <!-- each href is linking to a component on the same page, i.e. a section, div, article, etc. -->
          <!-- alternatively, you can link to other pages, such as in a mutlipage website -->
          <a href="#home"><li>Home</li></a>
          <a href="#about"><li>About</li></a>
          <a href="#work"><li>Work</li><a/>
          <a href="#contact"><li>Contact</li></a>
      </ul>
    </nav>
    <!-- main navigation in here -->
    <!-- Here is our page's main content -->
    <main>
        <!-- It contains an article -->
        <article>
            <h2>Article heading</h2>
            <!-- example of a good link -->
            <!-- do not hyperlink CLICK HERE -->
            <p>Whales are really awesome creatures. <a href="whales.html">Find out more about whales</a>.</p>
            <!-- article content in here -->
        </article>
        <!-- asides are good for sidebars, or for information not as important as an article -->
        <aside>
            <h2>Related</h2>
            <!-- aside content in here -->
        </aside>
        <!-- section -->
        <section>
            <h2>My heading</h2>
            <p>This is the first section of my document.</p>
            <p>I'll add another paragraph here too.</p>
            <ol>
                <li>Here is</li>
                <li>an ordered list for</li>
                <li>you to read</li>
            </ol>
            <ul>
                <li>Here is</li>
                <li>an unordered list for</li>
                <li>you to read</li>
            </ul>
            <h3>My subheading</h3>
            <p>This is the first subsection of my document. I'd love people to be able to find this content!</p>
            <h4>My 2nd subheading</h4>
            <p>This is the second subsection of my content. I think is more interesting than the last one.</p>
            <!-- examples of buttons -->
            <button>Click me!</button>
            <button>Click me too!</button>
            <button>And me!</button>
            <!-- examples of buttons -->
            <!-- examples of images -->
            <img src="https://picsum.photos/400/300" width="400" height="300" alt="A laptop on a wooden table." title="A laptop on a wooden table">
            <figure>
                <img src="images/dinosaur.jpg" alt="A laptop on a wooden table." width="400" height="300">
                <figcaption>A laptop on a wooden table.</figcaption>
            </figure>
            <!-- for images that are purely decorative, leave the alt text empty; the screen reader will not read out the alt text is the alt attribute is empty; you can put an aria-label and the role attribute -- role=”img” aria-label=”laptop” -->
            <!-- for images are that are important for the web page, *DO NOT* leave the alt text empty -->
            <!-- examples of images -->
            + Informative images: Images that graphically represent concepts and information, typically pictures, photos and illustrations. The text alternative should be at least a short description conveying the essential information presented by the image.
            + Decorative images: Provide a null text alternative (alt=””) when the only purpose of an image is to add visual decoration to the page, rather than to convey information that is important to understanding the page.
            + Functional images: The text alternative of an image used as a link or as a button should describe the functionality of the link or button rather than the visual image. Examples for such images are a printer icon to represent the print function or a button to submit a form.
            <!-- example of a form -->
            <form>
                <div>
                    <label for="name">Fill in your name:</label>
                    <input type="text" id="name" name="name">
                </div>
                <div>
                    <label for="age">Enter your age:</label>
                    <input type="text" id="age" name="age">
                </div>
                <div>
                    <label for="mood">Choose your mood:</label>
                    <select id="mood" name="mood">
                        <option>Happy</option>
                        <option>Sad</option>
                        <option>Angry</option>
                        <option>Worried</option>
                    </select>
                </div>
            </form>
            <!-- example of a form -->
        </section>
        <!-- section -->
    </main>
    <!-- Here is the end of the page's main content -->
    <!-- And here is our main footer that is used across all the pages of our website -->
    <footer>    
        <!-- footer content in here -->
    </footer>
    <!-- And here is the end of our main footer that is used across all the pages of our website -->
    <!-- script tags usually belong before the closing body tag -->
    <!-- you can add as many scripts as you want, but try to keep it organized and well commented -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
    <!-- you can add a JavaScript file using a separate file -->
    <script src="main.js"></script>
    <!-- you can add JavaScript in a script tag -->
    <script>
        $(function(){
            alert("hello!");
        })
    </script>
</body>
</html>
```

#### Colour

Colour contrast checker: [WebAim](https://webaim.org/resources/contrastchecker/)

When choosing a color scheme for your website, make sure that the text (foreground) color contrasts well with the background color. Your design might look cool, but it is not good if people with visual impairments, such as blindness, can't read your content.

