# วิธีการติดตั้ง
1. ดาวน์โหลด Zoom Slider ได้ที่ http://www.menucool.com/responsive-slider <br>
2. Click the download button to get the demo's source code: HTML, CSS and JavaScript files. Then copy them into your own project.<br>

# ตัวอย่างการใช้งานเบื้องต้น

HTML<br>
`<!DOCTYPE html>`<br>
`<html>`<br>
`<head>`<br>
    `<title></title>`<br>
    `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`<br>
    `<link href="ninja-slider.css" rel="stylesheet" />`<br>
    `<script src="ninja-slider.js" type="text/javascript"></script>`<br>
`</head>`<br>
`<body> `<br>
    `<div id="ninja-slider">`<br>
        `<div class="inner">`<br>
            `<ul>`<br>
                `<li><a class="ns-img" href="img/1.jpg"></a></li>`<br>
                `<li><a class="ns-img" href="img/2.jpg"></a></li>`<br>
                `<li><a href="/"><img class="ns-img" src="img/3.jpg"></a></li>`<br>
            `</ul>`<br>
        `</div>`<br>
    `</div>`<br>
`</body>`<br>
`</html>`<br>

JavaScript<br>
Open the ninja-slider.js with Notepad, and customize the options:<br>

`var nsOptions = {`<br>
    `sliderId: "ninja-slider",`<br>
    `transitionType: "slide", //"fade","slide","zoom","kenburns 1.2","none"`<br>
    `autoAdvance: true,`<br>
    `delay: "default", //or integer value such as: 3500` <br>
    `transitionSpeed: "default", //eg. 500, 1200, or "default"`<br>
    `aspectRatio: "9:6",`<br>
    `initSliderByCallingInitFunc: false,`<br>
    `shuffle: false,`<br>
    `startSlideIndex: 0, //0-based`<br>
    `navigateByTap: true,`<br>
    `keyboardNav: true,`<br>
    `before: null,`<br>
    `(...rarely used options)`<br>
    `license: "(your license key)"`<br>
`};`<br>

Zoom effect<br>
`var nsOptions = { transitionType: "zoom" }`<br>

100% full-width<br>
`#ninja-slider div.slider-inner { max-width:800px; }`<br>
# หน้าจอการแสดงผลลัพท์
![](https://lh4.googleusercontent.com/kXSEymIV3LFWIdgywY0OPaqT41mLKXdnTo2OswBYaIC5s2eXmZucWj5oekOwJKtJ2e4fnbZWGU9S5Ns=w1366-h662)
![](https://lh3.googleusercontent.com/m3KoZITy9V0miC2KdRQBP2ZUNhuDeCCWsHiKQ5oCvMT2tfH3JSntzzhx7uuqOpNJHT5cUY9j6dvrlRQ=w1366-h662)
![](https://lh6.googleusercontent.com/lVXoLiBAaEKmwYdS4Qv_bEfJC9sWRa-Ajs08hWBgXKff1kJu78tE7UFhUNDPpXDMDA7S1HRoM3R7JmM=w1366-h662)
# Sample Code
Zoom effect
Set by the transitionType option in the ninja-slider.js:

`var nsOptions = { transitionType: "zoom" }`<br>
`{`<br>
    `sliderId: "ninja-slider",`<br>
    `transitionType: "zoom", //"fade", "slide", "zoom", "kenburns 1.2" or "none"`<br>
    `autoAdvance: true,`<br>
    `delay: 4000,`<br>
    `transitionSpeed: 1000,`<br>
    `aspectRatio: "2:1",`<br>
    `initSliderByCallingInitFunc: false,`<br>
    `shuffle: false,`<br>
    `startSlideIndex: 0, //0-based`<br>
    `navigateByTap: true,`<br>
    `pauseOnHover: false,`<br>
    `keyboardNav: true,`<br>
    `before: null,`<br>
    `license: "mylicense"`<br>
`};`<br>

`var nslider = new NinjaSlider(nsOptions);`<br>
