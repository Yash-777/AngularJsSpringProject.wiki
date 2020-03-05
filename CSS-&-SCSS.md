
#### CSS Syntax

A CSS rule-set consists of a selector and a declaration block:
![](https://www.w3schools.com/css/selector.gif)

 * `h1 is a selector in CSS (it points to the HTML element you want to style: <h1>)`
 * `color is a property, and blue is the property value`
 
![](https://www.bitdegree.org/learn/storage/media/images/8c4493d3-110c-4a95-8b70-7626ce2d2f4e.jpg)

> Understand [‘+’, ‘>’ and ‘~’ symbols in CSS Selector](https://techbrij.com/css-selector-adjacent-child-sibling)

> **Sign**: It will target elements which are DIRECT children of a particular element.

```css
div#container > p {
  border: 1px solid black;
}
```

![](https://img.techbrij.com/650/css%20selector%202.JPG)

It will target all P element which are direct children of container div, not children of child div.

> [`:has(), :parent` selector](https://remysharp.com/2010/10/11/css-parent-selector#)

```css
a:has(img) { background: none; }

a img:parent { background: none; }
```

> Div Popup example [filter: blur(4px);](https://stackshare.io/stackups/mariadb-vs-stack-overflow)