![](https://goo.gl/photos/V7Hxq9yjftcVZ1wW9)# # วิธีการงานงาน

1.สร้างไฟล์ HTML

2.สร้างโค้ดสำหรับใส่รูป <div class=”my-slider”> <ul> <li>My slide</li> <li>Another slide</li> <li>My last slide</li> </ul> </div>

3.ติดตั้ง jQuery and Unslider ให้ติดตั้ง jQuery and Unslider ก่อนถึงส่วน ``'</body>'``

``<script src=”//code.jquery.com/jquery-2.1.4.min.js”></script> ``

``<script src=”/path/to/unslider.js”></script> <!– but with the right path! –> </body>``

4.เรียกใช้งาน Unslider โดยใช้ 
``<script>``

		``jQuery(document).ready(function($) {``

			``$('.my-slider').unslider();``

		``});``

	``</script>``
# # การติดตั้ง

1.ดาวน์โหลด Unslider jQuery Plugin ได้ที่ http://unslider.com/

2.แตกไฟล์ที่ดาวน์โหลดมา 3.สร้างไฟล์ HTML ในโฟลเดอร์ที่แตกไฟล์

# # Sample Code

``<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">``
``<html>``

    ``<head>``
    ``<title>Unslider.com example</title>``
    ``<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">``
    ``<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js" type="text/javascript"></script> ``
    ``<script src="http://unslider.com/unslider.min.js"type="text/javascript"></script>``

        ``<!-- JavaScript -->``

    ``<script type="text/javascript">``

``$(function() {``
``$('.banner').unslider({``
    ``speed: 500,               //  The speed to animate each slide (in milliseconds)``
    ``delay: 3000,              //  The delay between slide animations (in milliseconds)``
    ``complete: function() {},  //  A function that gets called after every slide animation``
    ``keys: true,               //  Enable keyboard (left, right) arrow shortcuts``
    ``dots: true,               //  Display dot navigation``
    ``fluid: false              //  Support responsive design. May break non-responsive designs``

``});``
``var unslider = $('.banner').unslider();``

  ``$('.prev').click(function() {``
      ``unslider.data('unslider').prev();``
  ``});``

  ``$('.next').click(function() {``
      ``unslider.data('unslider').next();``
  ``});``
  ``return false;``
``});``
``</script>``

    ``<!-- CSS -->``
    ``<style type="text/css">``

``* { ``
  ``margin: 0;``
  ``padding: 0;``
  ``-webkit-box-sizing: border-box; ``
``}``

``.banner {``
``position: relative;``
``width: 100%;``
``overflow: auto;``
``top: 50px;``
``/*z-index: -1;*/``

``font-size: 18px;``
``line-height: 24px;``
``text-align: center;``

``color: #FFFFFF;``
``text-shadow: 0 0 1px rgba(0,0,0,.05), 0 1px 2px rgba(0,0,0,.3);``

``background: #FFFFFF;``
``box-shadow: 0 1px 2px rgba(0,0,0,.25);``
``}``
``.banner ul {``
``list-style: none;``
``width: 300%;``
``}``
``.banner ul li {``
``display: block;``
``float: left;``

``min-height: 500px;``

``-o-background-size: 100% 100%;``
``-ms-background-size: 100% 100%;``
``-moz-background-size: 100% 100%;``
``-webkit-background-size: 100% 100%;``
``background-size: 100% 100%;``

``box-shadow: inset 0 -3px 6px rgba(0,0,0,.1);``
``}``

``.banner .inner {``
``padding: 360px 0 110px;``

``float: left;``
``vertical-align:-100px;``
``}``

``.banner h1, .banner h2 {``

``font-size: 40px;``
``line-height: 52px;``
``color: #fff;``
``}``

``.banner .btn {``
``display: inline-block;``
``margin: 25px 0 0;``
``padding: 9px 22px 7px;``
``clear: both;``

``color: #fff;``
``font-size: 12px;``
``font-weight: bold;``
``text-transform: uppercase;``
``text-decoration: none;``
``border : rgba(255, 255, 255, 0.4) solid 2px;``
``border-radius: 5px;``
``}``
``.banner .btn:hover {``
``background : rgba(255, 255, 255, 0.05);``
``}``
``.banner .btn:active {``
``-webkit-filter: drop-shadow(0 -1px 2px rgba(0,0,0,.5));``
``-moz-filter: drop-shadow(0 -1px 2px rgba(0,0,0,.5));``
``-ms-filter: drop-shadow(0 -1px 2px rgba(0,0,0,.5));``
``-o-filter: drop-shadow(0 -1px 2px rgba(0,0,0,.5));``
``filter: drop-shadow(0 -1px 2px rgba(0,0,0,.5));``
``}``

``.banner .btn, .banner .dot {``
``-webkit-filter: drop-shadow(0 1px 2px rgba(0,0,0,.3));``
``-moz-filter: drop-shadow(0 1px 2px rgba(0,0,0,.3));``
``-ms-filter: drop-shadow(0 1px 2px rgba(0,0,0,.3));``
``-o-filter: drop-shadow(0 1px 2px rgba(0,0,0,.3));``
``filter: drop-shadow(0 1px 2px rgba(0,0,0,.3));``
``}``

``.banner .dots {``
``position: absolute;``
``left: 0;``
``right: 0;``
``bottom: 20px;``
``width: 100%;``
``}``
``.banner .dots li {``
``display: inline-block;``

``width: 10px;``
``height: 10px;``
``line-height: 10px;``
``margin: 0 4px;``

``text-indent: -999em;``


``border: 2px solid #fff;``
``border-radius: 6px;``

``cursor: pointer;``
``opacity: .4;``

``-webkit-transition: background .5s, opacity .5s;``
``-moz-transition: background .5s, opacity .5s;``
``transition: background .5s, opacity .5s;``
``}``
``.banner .dots li.active {``
``background: #fff;``
``opacity: 1;``
``}``




``.unslider-arrow {``
  ``font-family: Expressway;``
  ``font-size: 50px;``
  ``text-decoration: none;``
  ``color: #3d3d3d;``
  ``background: rgba(255,255,255,0.7);``
  ``padding: 0 20px 5px 20px;``
``}``

``.next {``
  ``position: absolute;``
  ``top: 65%;``
  ``right: 0  ``
``}``

``.prev {``
  ``position: absolute;``
  ``top: 65%;``
  ``right: 90 /* change to left:0; if u wanna have arrow on left side */ ``
``}``
``</style>``
     ``</head>``
    ``<!-- Body of HTML document -->``

    ``<body>``
        ``<div class="slider">``
        ``<div class="banner">``
          ``<ul>``
          ``<li style="background-image: url('http://lorempixel.com/1200/600/');">``
            ``<div class="inner">``
              ``<h1>Some h1 text</h1>``
             ``<p>smaller p text</p>``

                ``<a class="btn" href="http://www.yourlink.com">Hyperlink</a>``
            ``</div>``
          ``</li>``

          ``<li style="background-image: url('http://lorempixel.com/1200/600/');">``
            ``<div class="inner">``
              ``<h1>Some h1 text</h1>``
             ``<p>smaller p text</p>``

              ``<a class="btn" href="http://www.yourlink.com">Hyperlink</a>``
              ``</div>``
              ``</li>``

           ``<li style="background-image: url('http://lorempixel.com/1200/600/');">``
             ``<div class="inner">``
              ``<h1>Some h1 text</h1>``
             ``<p>smaller p text</p>``

              ``<a class="btn" href="http://www.yourlink.com">Hyperlink</a>``
              ``</div>``
          ``</li>``

          ``<li style="background-image: url('http://lorempixel.com/1200/600/');">``
          ``<div class="inner">``
              ``<h1>Some h1 text</h1>``
             ``<p>smaller p text</p>``

              ``<a class="btn" href="http://www.yourlink.com">Hyperlink</a>``
            ``</div>``
          ``</li>``
      ``</ul>``


        ``</div>``
          ``<a href="#" class="unslider-arrow prev">&larr;</a>``
          ``<a href="#" class="unslider-arrow next">&rarr;</a>``
        ``</div>``
   ``</body>  ``

``</html> ``
# # หน้าจอแสดงผลลัพธ์
![](https://lh3.googleusercontent.com/gNvTrUFrQ8GnrwihWAGTYZDHrAgdpoJhyKqDudriutuDawuxe_NDpob8BDLFzy8d4BfO707lQdIvXjtMnYqhjEyYhzfyqpd4JsLTk_iD6HQDJlDgqmYB8hER35RhK_EW_jEdu17_ttq7uDzptIBeuSLVN_V4atMit4TBiHwxs56ovnLIseqhrpaaawUQmo7JudS2vQfgcZHkjijnXrXxidGUw5_Rf_hVQj459pyCekUbuMjte7tzV1SiDQFI4Ii1ivo96jhEEwoCi-0qOqkSBFTnPk_0xfdvhxXoHSWA3p1NPT0uCeXjbIadve2D8TJKvAQyUMLSL65Vhe7bKcodAGrVfg4sD2y6Dg1NTlaXUrujZTsQUf3QmAbOS87LZr_9RBoeIp1LRSIrOAKGkaT2BoIeCZCHIEoNImn66gSEKoj0ny4T9L1PRPFfnKjaTC8d27ENXQd2WjYsk6NWsm5gmvTpLCezNMXECKk3LJ4AIWMyQ5mqCvZPAy6JrcVr4AvzejjpLZn2RXIpAlwcB7tmujpsHF2MF90QrJJ1D8vFjiGGCw3VkrkIuu22NQ5k7InDkUiRGMPflkoDBo0ZE26jnLP75PVky2a14_EW7d0Fl1iKFwO0SA=w1366-h474-no)

![](https://lh3.googleusercontent.com/Byi4sLThqXMU4HoMWYd6V6tdAz3TCphlhQ3oM_CXcPjktPmcPdItRYyP6ecJSWlEwLYZXdfuyfap8tjiw7tWlH5m2D7ACW9oiWDHwrIR0-NvB0a8l4U9yobMlICEgmvCkj_LUf9wPkXbtf9PP8yrjojdRJAoWkJF_WS_rSnf-ID-5JqFx9_ewcWu0b2rKK8iVoNnyRuV_blWuLr_JG4gGQzqX379tteOP6X_amZQFJz_WFyGXHu2L1TD9dBhqCDl6QrsVSomJrSRo6qbiRzr1yni48qRqCWTQVrVqQfvZ5S7BoUYvty32pTUOwOKO6dicwOE11Z5sNz4Z_VkYITWN_LtBvN3axB-MntVIa8of2v0EDqcJCmhBkW4ARh0LxsPu4wO5ONgfExv741M3uzIPaPGnDeQgkbgeWbnc9CZ2JS3dUlKvjoxsKxEwPnYl3vpm3xTu8km7R-UqTqYtGVoNKXpqs680uYeAlBXAO9wSmSFaBV5BkK--CqZXZVlHxTfJgzG16LEu3o8D1DmewLiOJDE5_-1Jq-K9BFfHDh45C0zpZjN270lPaTEt27T4HSCqzi7Kp-O-sy6OaTKAzBUGRfbVqWlcH_WJraGXK87ThGaFs2wGQ=w1318-h468-no)

