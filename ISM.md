# Installation
## Needed Resource
### Download 'ism' package this is zip file from [ism](http://imageslidermaker.com/v2) 
### The 'ism' package that having files: my-slider.css, ism-2.2.min.js and the slide images
### The directory structure of 'ism' package:
###     ism/
###       css/
###         my-slider.css
###       js/
###         ism-2.2.min.js
###       image/
###         slides/
###           flower-729514_1280.jpg
###           beautiful-701678_1280.jpg
###           summer-192179_1280.jpg
## How to install
### 1. Paste the following into the head of your HTML file:
` <link rel="stylesheet" href="ism/css/my-slider.css"/>`
 `<script src="ism/js/ism-2.2.min.js"></script>`
### 2. Copy the ism/ directory into the root directory of the project.
###    The css, js and image paths are relative, meaning the ism/
###    directory should be in the same directory (path) as your HTML
###    file containing the slider.
# Basic Using
### Paste this into the body of your HTML file (at the location where:
###    you would like your slider to appear in the page):
` <div class="ism-slider" id="my-slider">`
   `<ol>`
     `<li>`
       `<img src="ism/image/slides/flower-729514_1280.jpg">`
       `<div class="ism-caption ism-caption-0">My slide caption text</div>`
     `</li>`
     `<li>`
       `<img src="ism/image/slides/beautiful-701678_1280.jpg">`
       `<div class="ism-caption ism-caption-0">My slide caption text</div>`
     `</li>`
     `<li>`
       `<img src="ism/image/slides/summer-192179_1280.jpg">`
       `<div class="ism-caption ism-caption-0">My slide caption text</div>`
     `</li>`
   `</ol>`
 `</div>`
 `<p class="ism-badge" id="my-slider-ism-badge"><a class="ism-link" href="http://imageslidermaker.com" rel="nofollow">generated with ISM</a></p>`
### You can add more image by adding more
`     <li>`
`       <img src="ism/image/slides/summer-192179_1280.jpg">`
`       <div class="ism-caption ism-caption-0">My slide caption text</div>`
`     </li>`
### with the image path and the text you would like to use

# Sample Output

![Image 1](http://imageslidermaker.com/ism/image/slides/flower-729514_1280.jpg)
![Image 2](http://imageslidermaker.com/ism/image/slides/beautiful-701678_1280.jpg)
![Image 3](http://imageslidermaker.com/ism/image/slides/summer-192179_1280.jpg)

# Sample Code
`<html>`
`<head>`
`<title>Your slider in a simple web page</title>`

`<style>`
`body { background-color: #fff; color: #000; padding: 0; margin: 0; }`
`.container { width: 900px; margin: auto; padding-top: 1em; }`
`.container .ism-slider { margin-left: auto; margin-right: auto; }`
`</style>`

`<link rel="stylesheet" href="ism/css/my-slider.css"/>`
`<script src="ism/js/ism-2.2.min.js"></script>`

`</head>`
`<body>`
`<div class='container'>`

`<div class="ism-slider" id="my-slider">`
  `<ol>`
    `<li>`
      `<img src="ism/image/slides/flower-729514_1280.jpg">`
      `<div class="ism-caption ism-caption-0">My slide caption text 1</div>`
    `</li>`
    `<li>`
      `<img src="ism/image/slides/beautiful-701678_1280.jpg">`
      `<div class="ism-caption ism-caption-0">My slide caption text 2</div>`
    `</li>`
    `<li>`
      `<img src="ism/image/slides/summer-192179_1280.jpg">`
      `<div class="ism-caption ism-caption-0">My slide caption text 3</div>`
    `</li>`
  `</ol>`
`</div>`
`<p class="ism-badge" id="my-slider-ism-badge"><a class="ism-link" href="http://imageslidermaker.com" rel="nofollow">generated with ISM</a></p>`
`</section></div>`
`</body>`
`</html>`
