# Introduction to HTML

Welcome to the world of **HTML** (HyperText Markup Language)! This tutorial will take you step by step through everything you need to know about HTML, from what it is to how it helps you build websites. Don’t worry if you're new to this – we’ll keep it simple and fun, so even primary school students can understand.

---

### What is HTML?

**HTML** is a language used to create websites. You can think of it as the skeleton of a website – it tells the web browser (like Chrome or Safari) how to display the text, images, and other parts of a webpage. Just like how a skeleton holds your body together, HTML holds your webpage together.

### How Does HTML Work?

When you visit a website, your browser reads the HTML code and shows you the page. Imagine HTML as a recipe: it tells the browser what ingredients (text, pictures, etc.) to use and how to arrange them.

### Basic Structure of an HTML Page

An HTML page is made up of several important building blocks. Let's break it down:

---

#### 1. **The HTML Tag** (`<html>`)

The `<html>` tag tells the browser, “Hey, this is an HTML document!” It’s the opening tag of the page and tells the browser everything between this tag is HTML code.

```html
<html>
  <!-- Your HTML content will go here -->
</html>
```

#### 2. **The Head Section** (`<head>`)

The `<head>` tag contains information about the page that isn't visible to users, like the title of the page and links to styles (how the page looks).

Inside the `<head>`, you’ll often see the `<title>` tag. This is what shows up at the top of the browser when you visit a webpage.

Example:

```html
<html>
  <head>
    <title>My First Web Page</title> <!-- This is the title that shows on the browser tab -->
  </head>
  <body>
    <!-- Page content goes here -->
  </body>
</html>
```

#### 3. **The Body Section** (`<body>`)

The `<body>` tag is where all the content you see on the webpage goes, like text, images, and links. Everything inside this tag is what the user will interact with.

Example:

```html
<html>
  <head>
    <title>My First Web Page</title>
  </head>
  <body>
    <h1>Welcome to My Website!</h1>
    <p>This is my very first webpage. I’m excited!</p>
  </body>
</html>
```

---

### Important HTML Tags

Now, let’s look at some common HTML tags that you’ll use to create different parts of a webpage.

#### 1. **Headings** (`<h1>`, `<h2>`, `<h3>`, etc.)

Headings are like titles for different sections of your page. The `<h1>` tag is the most important, and it’s used for the main title of the page. After that, you have `<h2>`, `<h3>`, etc., for smaller titles.

Example:

```html
<html>
  <head>
    <title>Headings Example</title>
  </head>
  <body>
    <h1>This is the main heading</h1>
    <h2>This is a subheading</h2>
    <h3>This is an even smaller heading</h3>
  </body>
</html>
```

#### 2. **Paragraphs** (`<p>`)

Use the `<p>` tag to add paragraphs of text. Paragraphs are blocks of text that help break up the content and make it easier to read.

Example:

```html
<html>
  <head>
    <title>Paragraph Example</title>
  </head>
  <body>
    <p>This is my first paragraph of text. I’m learning HTML!</p>
    <p>HTML stands for HyperText Markup Language. It's the language of the web.</p>
  </body>
</html>
```

#### 3. **Links** (`<a>`)

Links are used to connect one page to another. The `<a>` tag is short for "anchor." It tells the browser that the text inside it is a link. You can also add a special `href` attribute to specify where the link should go.

Example:

```html
<html>
  <head>
    <title>Link Example</title>
  </head>
  <body>
    <p>Click <a href="https://www.example.com">here</a> to visit another website.</p>
  </body>
</html>
```

When you click the word **here**, it will take you to `https://www.example.com`.

#### 4. **Images** (`<img>`)

Images are added to a webpage using the `<img>` tag. The `src` attribute tells the browser where the image is located (usually a URL or a file path). You can also add an `alt` attribute, which describes the image for users who can't see it (important for accessibility).

Example:

```html
<html>
  <head>
    <title>Image Example</title>
  </head>
  <body>
    <img src="cat.jpg" alt="A cute cat">
  </body>
</html>
```

---

### Putting It All Together: A Simple HTML Page

Let’s put everything together to create a simple HTML page. This page will have a heading, a paragraph, a link, and an image.

```html
<html>
  <head>
    <title>My First Web Page</title>
  </head>
  <body>
    <h1>Welcome to My First Web Page</h1>
    <p>This is a simple HTML page I made to practice my skills!</p>
    <p>Click the link to learn more: <a href="https://www.wikipedia.org">Visit Wikipedia</a></p>
    <img src="puppy.jpg" alt="A cute puppy">
  </body>
</html>
```

---

### Recap: HTML Basics

- **HTML** is the language used to create webpages.
- **HTML tags** are the building blocks of a webpage, and they help organize the content.
- Tags like `<h1>`, `<p>`, `<a>`, and `<img>` help create headings, paragraphs, links, and images.
- The structure of an HTML page includes the `<html>`, `<head>`, and `<body>` tags.

---

### Fun Fact:
HTML is not a programming language; it’s a **markup language**. This means it’s used to "mark" or "define" the content on a webpage but doesn’t do things like calculations or logic (that's what programming languages like JavaScript are for!).

