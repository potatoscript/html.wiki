# Images in HTML 🖼️

In HTML, you use the `<img>` tag to add images to your webpage. The **`<img>`** tag is like a **magic window** that lets you see an image on your webpage. 🌈

You can place any picture you want on your website using the `<img>` tag. Whether it's a **cute cat** 🐱, a **rainbow** 🌈, or a **delicious cake** 🍰, you can put it all on your page!

---

### 1. **Adding an Image** 🖼️

To add an image, you use the **`<img>`** tag, and you also need to tell the browser where to find the image. This is done with the `src` (source) attribute, which tells the browser the image's **location**. You can also give it an `alt` (alternative) text in case the image doesn’t load. The `alt` is like a **description** of the image that appears if it can't be shown.

#### Example:

```html
<img src="https://via.placeholder.com/150" alt="Placeholder Image">
```

In this example:
- **`src="https://via.placeholder.com/150"`** is the location of the image (it’s an image link from the internet).
- **`alt="Placeholder Image"`** is a short description of the image in case it doesn’t show up.

---

### 2. **Image Size** 📏

Sometimes you might want to change the size of your image. You can do this using the `width` and `height` attributes. This allows you to make the image **bigger** or **smaller**!

#### Example:

```html
<img src="https://via.placeholder.com/150" alt="Placeholder Image" width="300" height="200">
```

Here:
- **`width="300"`** sets the width of the image to **300 pixels**.
- **`height="200"`** sets the height to **200 pixels**.

This will resize the image, making it wider and shorter. 📏

---

### 3. **Image Alignment** 🔄

You can align your image in different ways. By default, an image will show up on the left side of the page. But what if you want it centered? Or on the right side? Let’s see how we can do this with **CSS**.

#### Example: Centered Image

```html
<style>
  img {
    display: block;
    margin: 0 auto;
  }
</style>

<img src="https://via.placeholder.com/150" alt="Centered Image">
```

In this example:
- **`display: block;`** makes the image behave like a block-level element.
- **`margin: 0 auto;`** centers the image horizontally on the page.

Now your image will be in the **center**! 🎯

---

### 4. **Images as Links** 🔗

You can also make images clickable! This means that when someone clicks on the image, they will go to a different webpage, just like clicking a button.

#### Example: Clickable Image

```html
<a href="https://www.example.com">
  <img src="https://via.placeholder.com/150" alt="Clickable Image">
</a>
```

In this example:
- **`<a href="https://www.example.com">`** is a link. When you click the image, you will go to **www.example.com**.
- The image itself is inside the `<a>` tag, making it clickable. 🖱️

---

### 5. **Background Images** 🌄

You can also use images as the **background** of your webpage! This will make the page look cool with images behind the text or other content.

#### Example: Background Image

```html
<style>
  body {
    background-image: url('https://via.placeholder.com/600x400');
    background-size: cover;
  }
</style>

<h1>Welcome to My Website!</h1>
<p>This is a cool webpage with a background image!</p>
```

In this example:
- **`background-image: url('https://via.placeholder.com/600x400');`** sets the background image of the page.
- **`background-size: cover;`** ensures the image covers the entire page without being stretched or squished.

Now your webpage has a **beautiful background**! 🌟

---

### 6. **Image with Borders** 🖌️

You can also add **borders** around your images to make them stand out. It’s like drawing a frame around your picture! 🖼️

#### Example: Image with Border

```html
<style>
  img {
    border: 5px solid black;
  }
</style>

<img src="https://via.placeholder.com/150" alt="Image with Border">
```

This will add a **black border** around your image, making it look like a framed picture. 🖌️

---

### 7. **Round Images** 🔵

Sometimes, you might want to make your image appear in a **circle**. You can do this with a little **CSS** magic!

#### Example: Round Image

```html
<style>
  img {
    border-radius: 50%;
  }
</style>

<img src="https://via.placeholder.com/150" alt="Round Image">
```

In this example:
- **`border-radius: 50%;`** turns the edges of the image into a **circle**.

Now your image looks like a **cute round photo**! 🌈

---

### Putting It All Together 🎨

Here’s a fun little webpage with everything about images that we learned! 🎉

```html
<html>
  <head>
    <title>Image Fun Page 🖼️</title>
    <style>
      body {
        background-image: url('https://via.placeholder.com/600x400');
        background-size: cover;
        font-family: Arial, sans-serif;
      }
      img {
        border: 5px solid black;
        border-radius: 10px;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to the Image Fun Page!</h1>
    <p>Check out these cool images! 😍</p>

    <img src="https://via.placeholder.com/150" alt="Cute Image" width="200" height="150">
    <br><br>
    
    <a href="https://www.example.com">
      <img src="https://via.placeholder.com/150" alt="Clickable Image" width="200" height="150">
    </a>

    <br><br>
    
    <img src="https://via.placeholder.com/150" alt="Round Image" style="border-radius: 50%; width: 150px; height: 150px;">
  </body>
</html>
```

This page shows:
- **Simple images** 📸
- **Clickable images** 🖱️
- **Background images** 🌄
- **Round and bordered images** 🔵

---

### Quick Recap! ✨

- The **`<img>`** tag is used to add images to your webpage.
- Use the **`src`** attribute to tell where the image is.
- Use the **`alt`** attribute to describe the image in case it doesn’t load.
- You can resize images using the **`width`** and **`height`** attributes.
- Images can be made **clickable**, used as **backgrounds**, or styled with **borders** and **round shapes**!
