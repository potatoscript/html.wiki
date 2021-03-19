1. Button Tag
```html
   <button onclick="JavaScript:alert('I am Button')">
      <imag src="buttonImage.png" alt="some text to show"><br/>
      Button Text
   </button>
```
2. Input Tag
```html
   <input type="button" onclick="JavaScript:alert('I am Button')" value="Button Text" />
```
3. Radio Button
```html
   <input type="radio" name="A" id="radio1" CHECKED> RadioButton1
   <input type="radio" name="A" id="radio2" > RadioButton2
```
4. Checkbox
```html
   <input type="checkbox" id="checkbox1"> CheckBoxText
```
```javascript
   document.getElementById("checkbox1").checked = true; // or false
```