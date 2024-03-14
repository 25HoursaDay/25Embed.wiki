<h1>Installation</h1>
<p>To install 25Embed, first you must create your own <a href="https://github.com/25HoursaDay/25Embed/blob/main/config.js">config.js</a> file using the <a href="">25Embed Config Tool</a> if you want custom settings.
</p>

<h3>Install with HTML (recommended)</h3>
<p>To install 25Embed in an HTML file, you must add the <a href="https://github.com/25HoursaDay/25Embed/blob/main/latest.js">latest.js</a> file and custom <a href="https://github.com/25HoursaDay/25Embed/blob/main/config.js">config.js</a> file (leave out if you want default settings) in script tags in the head of your file.</p>

<p>Example:</p>

```html
<html>
  <head>
    <!-- Your head content -->
    <script src="path to config file"></script>
    <script src="path to 25Embed file"></script>
  </head>
  <body>
    <!-- Your body content -->
  </body>
</html>
```

Put your [config.js](https://github.com/25HoursaDay/25Embed/blob/main/config.js) file url where it says "path to config file", and put the [25Embed](https://github.com/25HoursaDay/25Embed/blob/main/latest.js) file url where it says "path to 25Embed file".

<h3>Install with Javascript</h3>

If you would like to install 25Embed in your index.js file, you can add the following code:
```javascript
document.head.append(`
  <script src="path to config file"></script>
  <script src="path to 25Embed file"></script>
`);
```
Put your [config.js](https://github.com/25HoursaDay/25Embed/blob/main/config.js) file url where it says "path to config file", and put the [25Embed](https://github.com/25HoursaDay/25Embed/blob/main/latest.js) file url where it says "path to 25Embed file".