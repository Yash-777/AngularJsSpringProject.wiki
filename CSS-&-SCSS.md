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