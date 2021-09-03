```html
<input type="number" required name="price" min="0" value="0" step="any"/>
```
-Instead of `step='any'`, which allows for any number of decimal places, use `step='.01'`,<br>
 which allows up to two decimal places.
```html
<input type="number" required name="price" min="0" value="0" step=".01"/>
```