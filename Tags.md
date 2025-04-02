# **🌟 1. What Are HTML Tags?**
📌 **HTML tags** are the **building blocks** of a webpage.  

Think of them as **labels** 📌 that tell the browser what to do!  

💡 **Example of an HTML tag:**  
```html
<p>This is a paragraph.</p>
```
✅ **Explanation:**  
- `<p>` = Opening tag  
- `This is a paragraph.` = Content  
- `</p>` = Closing tag  

🔥 There are **MANY** different tags, each with a **special purpose**! Let’s explore them ALL! 🚀  

---

# **📌 2. Basic HTML Tags**
These are the **most commonly used tags** in HTML!  

| **Tag** | **Purpose** | **Example** |
|---------|------------|------------|
| `<h1> - <h6>` | Headings (titles) | `<h1>Big Title</h1>` |
| `<p>` | Paragraph | `<p>This is text.</p>` |
| `<a>` | Hyperlink (links) | `<a href="https://google.com">Google</a>` |
| `<img>` | Image | `<img src="cat.jpg" alt="A cute cat">` |
| `<br>` | Line break (new line) | `First line<br>Second line` |
| `<hr>` | Horizontal line (divider) | `<hr>` |
| `<b>` | Bold text | `<b>Bold</b>` |
| `<i>` | Italic text | `<i>Italic</i>` |
| `<u>` | Underlined text | `<u>Underline</u>` |

💡 **Example of basic HTML tags in action:**  
```html
<h1>🚀 My First Website!</h1>
<p>This is a <b>bold</b> and <i>italic</i> sentence.</p>
<a href="https://google.com">Click here to visit Google</a>
<img src="cat.jpg" alt="A cute cat">
```

✅ **What happens?**  
- **Big title appears** 🏆  
- **Bold and italic text is shown** 🎨  
- **A link to Google appears** 🔗  
- **A cat image is displayed** 🐱  

---

# **📌 3. Text Formatting Tags**
📌 **Want to style text?** Use these formatting tags! 🎨  

| **Tag** | **Purpose** | **Example** |
|---------|------------|------------|
| `<strong>` | Strong (bold) text | `<strong>Important!</strong>` |
| `<em>` | Emphasized (italic) text | `<em>Read this!</em>` |
| `<mark>` | Highlighted text | `<mark>Look here!</mark>` |
| `<small>` | Small text | `<small>Tiny text</small>` |
| `<del>` | Deleted (strikethrough) text | `<del>Old text</del>` |
| `<ins>` | Inserted (underlined) text | `<ins>New text</ins>` |

💡 **Example:**  
```html
<p>This is <strong>very important</strong> text.</p>
<p>This word is <em>emphasized</em>.</p>
<p><mark>Warning:</mark> Do not touch!</p>
<p>This is <small>tiny</small> text.</p>
<p>This is <del>wrong</del>, use <ins>this instead</ins>.</p>
```
✅ **What happens?**  
- **Bold, italic, highlighted, small, and strikethrough text appears!** 🖍  

---

# **📌 4. List Tags**
📌 HTML supports **two types** of lists:  
- **Ordered list (`<ol>`)** → Numbered (1, 2, 3)  
- **Unordered list (`<ul>`)** → Bulleted (•, •, •)  

💡 **Example of an Ordered List (`<ol>`)**:  
```html
<ol>
    <li>Wake up</li>
    <li>Eat breakfast</li>
    <li>Go to school</li>
</ol>
```
✅ **What happens?**  
1️⃣ Wake up  
2️⃣ Eat breakfast  
3️⃣ Go to school  

💡 **Example of an Unordered List (`<ul>`)**:  
```html
<ul>
    <li>Apples</li>
    <li>Bananas</li>
    <li>Cherries</li>
</ul>
```
✅ **What happens?**  
- 🍏 Apples  
- 🍌 Bananas  
- 🍒 Cherries  

---

# **📌 5. Image and Link Tags**
📌 **Adding images and links is super easy!**  

### **🔹 Adding an Image**
```html
<img src="cat.jpg" alt="A cute cat" width="200">
```
✅ **This displays a cute cat image!** 🐱  

### **🔹 Adding a Link**
```html
<a href="https://google.com">Visit Google</a>
```
✅ **This creates a clickable link to Google!** 🔗  

💡 **Want an image to be a link?**  
```html
<a href="https://google.com">
    <img src="google-logo.jpg" alt="Google Logo">
</a>
```
✅ **Click the image to go to Google!** 🚀  

---

# **📌 6. Table Tags**
📌 HTML tables help organize data!  

💡 **Example:**
```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Alice</td>
        <td>10</td>
    </tr>
    <tr>
        <td>Bob</td>
        <td>12</td>
    </tr>
</table>
```
✅ **What happens?**  
| Name  | Age  |
|-------|-----|
| Alice | 10  |
| Bob   | 12  |

---

# **📌 7. Form Tags**
📌 HTML forms allow users to **input data** (like signing up or logging in).  

💡 **Example:**
```html
<form action="submit.php" method="POST">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name">
    
    <label for="email">Email:</label>
    <input type="email" id="email" name="email">
    
    <input type="submit" value="Submit">
</form>
```
✅ **What happens?**  
- A **text box** for name  
- An **email box** for email  
- A **submit button** to send the data  

---

# **📌 8. Button Tags**
📌 HTML allows **interactive buttons**!  

💡 **Example:**
```html
<button>Click Me!</button>
```
✅ **What happens?**  
- A **button appears** that you can click! 🎉  

---

# **📌 9. Media Tags (Audio & Video)**
📌 You can **add sound and video** to your webpage!  

💡 **Example: Add an Audio File**
```html
<audio controls>
    <source src="music.mp3" type="audio/mp3">
</audio>
```
✅ **This plays music! 🎵**  

💡 **Example: Add a Video File**
```html
<video controls width="300">
    <source src="video.mp4" type="video/mp4">
</video>
```
✅ **This plays a video! 🎬**  

---
