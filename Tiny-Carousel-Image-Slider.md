# How to use it: #

1. The essential html structure for the slider.

2. Load the necessary JavaScript files at the end of the html document.

3. Initialize the slider.

4. Apply your own CSS styles to the slider and it's controls.

# # การติดตั้ง

1.ดาวน์โหลด Tiny jQuery Content Carousel / Slider Plugin - jSlider

2.ดำเนินการติดตั้งตามปกติ

#  Sample code #
`` <div class="my<a href="http://www.jqueryscript.net/slider/">Slider</a>"> ``

``<div class="slide-wrapper">``

``<div class="slide" style="background:#111;"></div>``

``<div class="slide" style="background:#999;"></div>``

``<div class="slide" style="background:#ddd;"></div>``

``</div>``

``<div class="slide-prev"></div>``

``<div class="slide-next"></div>``

``<div class="pagination">``

``<span></span>``

``<span></span>``

``<span></span>``

``</div>``

``</div>``


Load the necessary JavaScript files at the end of the html document.

``<script src="//code.jquery.com/jquery-3.1.0.min.js"></script>``

``<script src="jslider.jquery.js"></script>``

``.mySlider {``

``position: relative;``

``width: 640px;``

``height: 360px;``

``margin: auto;``

``font-size: 0;``

``overflow: hidden;``

``}``

 

``.slide-wrapper {``

``position: relative;``

``height: 100%;``

``}``

 

``.slide {``

``width: 640px;``

``height: 100%;``

``display: inline-block;``

``}``

``.slide-prev, .slide-next {``

``position: absolute;``

``width: 17px;``

``height: 30px;``

``z-index: 999;``

``margin-top: -15px;``

``cursor: pointer;``

``}``
 

``.slide-prev {``

``background: url(imgs/arrows.png) no-repeat left top;``

``left: 10px;``

``background-color: rgba(0,0,0,.5);``

``}``

``.slide-next {``

``background: url(imgs/arrows.png) no-repeat left bottom;``

``right: 10px;``

``background-color: rgba(0,0,0,.5);``

``}``


``.pagination {``

``position: absolute;``

``bottom: 10px;``

``width: 100%;``

``text-align: center;``

``}``

``.pagination span {``

``width: 7px;``

``height: 7px;``

``border: 1px solid #fff;``

``display: inline-block;``

``margin: 0 3px;``

``border-radius: 7px;``

``cursor: pointer;``

``}``


``.pagination span.pagination-active { background: #fff; } ``


# # หน้าจอแสดงผลลัพธ์
![](http://static.softoware.net/data/programs/images/tiny-carousel_2_78930.png)

![](http://jquerypluginplus.com/wp-content/uploads/2014/10/tiny-carousel.png)

![](http://4.bp.blogspot.com/-CJ6f9Ly8yY8/Tf2xo3-aoNI/AAAAAAAAAG8/ucOkkDiWePw/s1600/Tiny-Carousel-with-jquery.jpg)
