# **📌 HTML Doctype (`<!DOCTYPE html>`)**
## **🔹 What is Doctype?**
📌 The **first** line in every HTML document **must** be:  
```html
<!DOCTYPE html>
```
✅ This tells the browser:  
> "Hey! This is an HTML5 document!"  

💡 Without it, the browser might **not** understand how to display your page properly!  

---

## **🔹 Why is Doctype Important?**
📌 Before **HTML5**, different versions of HTML required **different doctypes**.  
For example:  

| **HTML Version** | **Doctype** |
|-----------------|------------|
| HTML 4.01 | `<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">` |
| XHTML 1.0 | `<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">` |
| **HTML5 (Modern Web)** ✅ | `<!DOCTYPE html>` |

💡 **HTML5 simplified it** to just:  
```html
<!DOCTYPE html>
```
🔥 **Easy, clean, and future-proof!** 🚀  

---

# **📌 3. Basic HTML Structure**
Now that we understand **Doctype**, let’s look at the **full HTML structure**!  

### **📝 Every HTML page must follow this structure:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Web Page</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

✅ Let’s break it down **step by step**! 👇  

---

## **🔹 4. The `<html>` Tag**
📌 The `<html>` tag is the **root element** of the webpage.  
```html
<html>
    <!-- Everything inside here is part of the webpage -->
</html>
```
✅ Everything inside `<html>` is read by the **browser** and used to **display the webpage**.

---

## **🔹 5. The `<head>` Section**
📌 The `<head>` tag contains **important information** about the page but does **not** appear on the webpage itself.  
```html
<head>
    <title>My Website</title>
</head>
```
✅ The **head section** is like the **brain** 🧠 of the webpage!  
It includes:  
- `<title>` → The title of the webpage (shows on the browser tab).  
- `<meta charset="UTF-8">` → Ensures the page supports **all languages** (English, Japanese, Arabic, etc.).  
- Other **important settings** (like fonts, styles, and scripts).  

💡 **Example:**
```html
<head>
    <title>Awesome Website</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```
📌 **The `<meta viewport>` tag** makes your page **responsive** (looks good on all devices 📱💻).  

---

## **🔹 6. The `<body>` Section**
📌 The `<body>` tag contains **everything** that will be **visible** on the webpage.  
```html
<body>
    <h1>Welcome!</h1>
    <p>This is my first webpage.</p>
</body>
```
✅ Inside `<body>`, you can add:  
- **Headings** (`<h1>` to `<h6>`)  
- **Paragraphs** (`<p>`)  
- **Images** (`<img>`)  
- **Links** (`<a>`)  
- **Buttons** (`<button>`)  
- **Videos** (`<video>`)  

💡 **Example:**
```html
<body>
    <h1>🌟 My Awesome Website 🌟</h1>
    <p>Welcome to my first website!</p>
    <img src="https://example.com/image.jpg" alt="Cute cat" width="200">
    <a href="https://google.com">Go to Google</a>
</body>
```

---

## **🔹 7. Common HTML Tags & Their Uses**
Here are some **important** HTML tags with **examples**:  

| **Tag** | **Purpose** | **Example** |
|---------|------------|------------|
| `<h1>` - `<h6>` | Headings (titles) | `<h1>Big Title</h1>` |
| `<p>` | Paragraph | `<p>This is text.</p>` |
| `<a>` | Hyperlink | `<a href="https://google.com">Google</a>` |
| `<img>` | Image | `<img src="cat.jpg" alt="A cute cat">` |
| `<ul>`, `<li>` | Unordered List | `<ul><li>Item 1</li></ul>` |
| `<ol>`, `<li>` | Ordered List | `<ol><li>First</li></ol>` |
| `<table>` | Table | `<table><tr><td>Data</td></tr></table>` |

---

## **🔹 8. Full Example: Simple Web Page**
📌 Let’s put **everything together** into a **full** HTML page!  
```html
<!DOCTYPE html>
<html>
<head>
    <title>🌍 My First Web Page</title>
    <meta charset="UTF-8">
</head>
<body>
    <h1>🚀 Welcome to My Website! 🚀</h1>
    <p>Hello! This is my first webpage.</p>
    
    <h2>📸 My Favorite Image:</h2>
    <img src="https://example.com/cute-cat.jpg" alt="A cute cat" width="200">
    
    <h2>🔗 Useful Links:</h2>
    <a href="https://google.com">Click here to go to Google</a>

    <h2>📋 My To-Do List:</h2>
    <ul>
        <li>Learn HTML</li>
        <li>Practice CSS</li>
        <li>Build a website</li>
    </ul>
</body>
</html>
```
✅ **What happens when you open this file?**  
- **Title:** "🌍 My First Web Page" appears on the browser tab.  
- **Big heading:** "🚀 Welcome to My Website! 🚀"  
- **Paragraph:** "Hello! This is my first webpage."  
- **An image of a cat** 🐱  
- **A link to Google** 🔗  
- **A to-do list** 📝  

