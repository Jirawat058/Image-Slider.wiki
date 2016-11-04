# วิธีการติดตั้ง
1. ดาวน์โหลด Nivo Slider jQuery Plugin ได้ที่ http://www.mediafire.com/file/gh6a45kbc9lpj6a/nivo-slider.rar <br>
2. แตกไฟล์ที่ดาวน์โหลดมา<br>
3. include ไฟล์ css และไฟล์ js ไว้ใน <head> ของเว็บไซต์ ตามโค๊ดตัวอย่างด้านล่าง
nivo-slider<br>

**jQuery**<br>
`<link rel="stylesheet" href="nivo-slider/nivo-slider.css" type="text/css" />` <br>
`<link rel="stylesheet" href="nivo-slider/themes/default/default.css" type="text/css" />` <br>
`<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.10.1/jquery.min.js" type="text/javascript"></script>` <br>
`<script src="nivo-slider/jquery.nivo.slider.pack.js" type="text/javascript"></script>`<br>


หากมี jquery.min.js อยู่แล้วไม่จำเป็นต้อง include จาก googleapis.com สามารถ include จากไฟล์ที่มีอยู่แล้วได้โดยไฟล์ 
jQuery ต้องมีเวอร์ชั่น 1.7 หรือมากว่าขึ้นไป<br>

# ตัวอย่างการใช้งานเบื้องต้น

1.ติดตั้งสคริปต์ javascript ไว้ใน `<head>` <br>

`<script type="text/javascript">` <br>
`$(window).load(function () {` <br>
`$('#slider').nivoSlider({` <br>
`pauseTime: 10000` <br>
`});` <br>
`});` <br>
`</script>` <br>

2.เพิ่ม html รูปภาพ<br>

`<div class="slider-wrapper theme-default">`<br>
`<div class="ribbon"></div>`<br>
`<div id="slider" class="nivoSlider">`<br>
`<img src="images/slide1.jpg" alt="" />`<br>
`<img src="images/slide2.jpg" alt="" />`<br>
`<img src="images/slide3.jpg" alt="" />`<br>
`<img src="images/slide4.jpg" alt="" />`<br>
`</div>`<br>
`</div>`<br>

# หน้าจอการแสดงผลลัพท์
![](http://www.lvlmediphar.be/sites/default/files/styles/blog_foto_overview/public/bay6-600x400_1.jpg?itok=8cxv4LfX) <br>
![](http://www.drgw.net/trips/trips/railfest-NDH-[aug-2006]/chapter.1/dsng-473-rockwood_co-[24-aug-2006]-001-600x400.jpg) <br>
![](http://static.sify.com/cms/image/jhjkUlachcasi.jpg) <br>
![](https://ae01.alicdn.com/kf/HTB1ZFtKKVXXXXXuXpXXq6xXFXXXS/Living-room-home-wall-decoration-fabric-poster-macaw-font-b-parrot-b-font-bird-tropical-psychedelic.jpg) <br>

# Sample Code
`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">`<br>
`<meta http-equiv="Content-Type" content="text/html; charset=utf-8">`<br>
`<html lang="en">`<br>
`<head>`<br>
    `<title>Nivo Slider Demo</title>`<br>
    `<link rel="stylesheet" href="../themes/default/default.css" type="text/css" media="screen" />`<br>
    `<link rel="stylesheet" href="../themes/light/light.css" type="text/css" media="screen" />`<br>
    `<link rel="stylesheet" href="../themes/dark/dark.css" type="text/css" media="screen" />`<br>
    `<link rel="stylesheet" href="../themes/bar/bar.css" type="text/css" media="screen" />`<br>
    `<link rel="stylesheet" href="../nivo-slider.css" type="text/css" media="screen" />`<br>
    `<link rel="stylesheet" href="style.css" type="text/css" media="screen" />`<br>
`</head>`<br>
`<body>`<br>
    `<div id="wrapper">`<br>
        `<a href="http://dev7studios.com" id="dev7link" title="Go to dev7studios">dev7studios</a>`<br>

        `<div class="slider-wrapper theme-default">`
            `<div id="slider" class="nivoSlider">`
                `<img src="images/toystory.jpg" data-thumb="images/toystory.jpg" alt="" />`
                `<a href="http://dev7studios.com"><img src="images/up.jpg" data-thumb="images/up.jpg" alt="" title="This is an example of a caption" /></a>`
                `<img src="images/walle.jpg" data-thumb="images/walle.jpg" alt="" data-transition="slideInLeft" />`
                `<img src="images/nemo.jpg" data-thumb="images/nemo.jpg" alt="" title="#htmlcaption" />`
            `</div>`
            `<div id="htmlcaption" class="nivo-html-caption">`
                `<strong>This</strong> is an example of a <em>HTML</em> caption with <a href="#">a link</a>. `
            `</div>`
        `</div>`

    `</div>`
    `<script type="text/javascript" src="scripts/jquery-1.9.0.min.js"></script>`
    `<script type="text/javascript" src="../jquery.nivo.slider.js"></script>`
    `<script type="text/javascript">`
    `$(window).load(function() {`
        `$('#slider').nivoSlider();`
    `});`
    `</script>`
`</body>`
`</html>`

## ผลลัพท์
![](https://raw.githubusercontent.com/Codeinwp/Nivo-Slider-jQuery/master/demo/images/toystory.jpg)<br>
![](https://raw.githubusercontent.com/Codeinwp/Nivo-Slider-jQuery/master/demo/images/up.jpg)<br>
![](https://raw.githubusercontent.com/Codeinwp/Nivo-Slider-jQuery/master/demo/images/walle.jpg)<br>
![](https://raw.githubusercontent.com/Codeinwp/Nivo-Slider-jQuery/master/demo/images/nemo.jpg)<br>
