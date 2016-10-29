# การติดตั้ง
**Step 1: ลิงค์ไฟล์ที่ต้องใช้**<br>
`<script src="//ajax.googleapis.com/ajax/libs/jquery/1.8.2/jquery.min.js"></script>`<br>
`<script src="/js/jquery.bxslider.min.js"></script>`<br>
`<link href="/lib/jquery.bxslider.css" rel="stylesheet" />`<br>
**Step 2: สร้าง HTML markup**<br>
`สร้าง <ul class="bxslider"> โดย <li> สำหรับแต่ละสไลด์ สไลด์สามารถใส่ภาพ วีดิโอ หรือ เนื้อหา HTML อื่น ๆ ได้`<br>
`<ul class="bxslider">`<br>
  `<li><img src="/images/pic1.jpg" /></li>`<br>
  `<li><img src="/images/pic2.jpg" /></li>`<br>
  `<li><img src="/images/pic3.jpg" /></li>`<br>
  `<li><img src="/images/pic4.jpg" /></li>`<br>
`</ul>`<br>
**Step 3: เรียกใช้ bxSlider**<br>
`$(document).ready(function(){`
  `$('.bxslider').bxSlider();`
`});`
# ตัวอย่างการใช้งานเบื้องต้น
ทำการ download code จาก http://bxslider.com/lib/jquery.bxslider.zip<br>
จากนั้นทำการแตกไฟล์ จะได้ดังรูป<br>
![](https://upic.me/i/tq/e9600.jpg)<br>
จากนั้นทำการสร้างไฟล์ HTML ขึ้นมาโดยในที่นี้ใช้ชื่อ index.html<br> 
จากนั้นทำ Sample Code ไปใส่<br>
# หน้าจอแสดงผลลัพธ์
![](https://upic.me/i/31/dus01.jpg)
![](https://upic.me/i/j9/a0s02.jpg)
![](https://upic.me/i/l2/man03.jpg)
# Sample Code
`<!DOCTYPE html>`<br>
`<html>`<br>
`<head>`<br>
  `<head>`<br>
    `<meta charset="utf-8">`<br>
    `<title>Slider</title>`<br>
	`<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.8.2/jquery.min.js"></script>`<br>
	`<script src="jquery.bxslider.min.js"></script>`<br>
	`<link href="jquery.bxslider.css" rel="stylesheet" />`<br>
	`<style>`<br>
	`div.container{`<br>
		`width:900px;`<br>
		`margin:0px auto;`<br>
	`}`<br>
	`</style>`<br>
  `</head>`<br>
	`<body>`<br>
		`<div class="container">`<br>
			`<ul class="bxslider">`<br>
			  `<li>`<br>
			  `<img src="images/pic1.jpg" alt="">`<br>
			  `</li>`<br>
			  `<li>`<br>
			  `<img src="images/pic2.jpg" alt="">`<br>
			  `</li>`<br>
			  `<li>`<br>
			  `<img src="images/pic3.jpg" alt="">`<br>
			  `</li>`<br>
			  `<li>`<br>
			  `<img src="images/pic4.jpg" alt="">`<br>
			  `</li>`<br>
			`</ul><br>`
		`</div>`<br>
		`<script>`<br>
		`$(document).ready(function(){`<br>
		  `$('.bxslider').bxSlider();`<br>
		`});`<br>
		`</script>`<br>
	`</body>`<br>
`</html>`<br>
