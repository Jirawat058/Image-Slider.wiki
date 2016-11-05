# วิธีการติดตั้ง
1. ดาวน์โหลด responsive-slider ได้ที่ http://www.menucool.com/responsive-slider <br>
2. Click the download button to get the demo's source code: HTML, CSS and JavaScript files. Then copy them into your own project.<br>

# ตัวอย่างการใช้งานเบื้องต้น

1.HTML <br>

<!DOCTYPE html>
<html>
<head>
    <title></title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link href="ninja-slider.css" rel="stylesheet" />
    <script src="ninja-slider.js" type="text/javascript"></script>
</head>
<body> 
    <div id="ninja-slider">
        <div class="inner">
            <ul>
                <li><a class="ns-img" href="img/1.jpg"></a></li>
                <li><a class="ns-img" href="img/2.jpg"></a></li>
                <li><a href="/"><img class="ns-img" src="img/3.jpg"></a></li>
            </ul>
        </div>
    </div>
</body>
</html>

2.JavaScript<br>
Open the ninja-slider.js with Notepad, and customize the options:
var nsOptions = {
    sliderId: "ninja-slider",
    transitionType: "slide", //"fade","slide","zoom","kenburns 1.2","none"
    autoAdvance: true,
    delay: "default", //or integer value such as: 3500
    transitionSpeed: "default", //eg. 500, 1200, or "default"
    aspectRatio: "9:6",
    initSliderByCallingInitFunc: false,
    shuffle: false,
    startSlideIndex: 0, //0-based
    navigateByTap: true,
    keyboardNav: true,
    before: null,
    (...rarely used options)
    license: "(your license key)"
};

# หน้าจอการแสดงผลลัพท์


# Sample Code

