# How to use it: #
#1. The essential html structure for the slider.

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


#2. Load the necessary JavaScript files at the end of the html document.

``<script src="//code.jquery.com/jquery-3.1.0.min.js"></script>``

``<script src="jslider.jquery.js"></script>``


#3. Initialize the slider.

var jSlider = new JSlider('.mySlider',{

nextButton: '.slide-next',

prevButton: '.slide-prev',

pagination: '.pagination'

}

);

#4. Apply your own CSS styles to the slider and it's controls.

``.mySlider {``
 
             position: relative;

            width: 640px;

            height: 360px;

            margin: auto;

            font-size: 0;

            overflow: hidden;

  }

 

``.slide-wrapper {``

           position: relative;

           height: 100%;

``}``

 

``.slide {``

          width: 640px;

          height: 100%;

         display: inline-block;

         }

``.slide-prev, .slide-next {``

         position: absolute;

         width: 17px;

         height: 30px;

         z-index: 999;

         margin-top: -15px;

          cursor: pointer;

  ``}``
 

``.slide-prev {``

         background: url(imgs/arrows.png) no-repeat left top;

         left: 10px;

        background-color: rgba(0,0,0,.5);

 ``}``

``.slide-next {``

      background: url(imgs/arrows.png) no-repeat left bottom;

      right: 10px;

      background-color: rgba(0,0,0,.5);

``}``


``.pagination {``

      position: absolute;

      bottom: 10px;

      width: 100%;

   text-align: center;

 ``}``

``.pagination span {``

        width: 7px;

        height: 7px;

       border: 1px solid #fff;

       display: inline-block;

       margin: 0 3px;

       border-radius: 7px;

       cursor: pointer;

  ``}``


``.pagination span.pagination-active { background: #fff; } ``

# # การติดตั้ง

1.ดาวน์โหลด Tiny jQuery Content Carousel / Slider Plugin - jSlider

2.ดำเนินการติดตั้งตามปกติ

#  Sample code #

/* Code */

/* Tiny Carousel */
#slider1 {
    height: 1%;
    margin: 30px 0 0;
    overflow: hidden;
    position: relative;
    padding: 0 50px 10px;
}

#slider1 .viewport {
    height: 125px;
    overflow: hidden;
    position: relative;
}

#slider1 .buttons {
    background: #C01313;
    border-radius: 35px;
    display: block;
    position: absolute;
    top: 50%;
    left: 0;
    width: 35px;
    height: 35px;
    color: #fff;
    font-weight: bold;
    text-align: center;
    line-height: 35px;
    text-decoration: none;
    font-size: 22px;
}

#slider1 .next {
    right: 0;
    left: auto;
    top: 50%;
}

#slider1 .buttons:hover {
    color: #C01313;
    background: #fff;
}

#slider1 .disable {
    visibility: hidden;
}

#slider1 .overview {
    list-style: none;
    position: absolute;
    padding: 0;
    margin: 0;
    width: 240px;
    left: 0;
    top: 0;
}

#slider1 .overview li {
    float: left;
    margin: 0 20px 0 0;
    padding: 1px;
    height: 121px;
    border: 1px solid #dcdcdc;
    width: 236px;
 }

# # หน้าจอแสดงผลลัพธ์ แบบ Simple
![](http://static.softoware.net/data/programs/images/tiny-carousel_2_78930.png)

![](http://jquerypluginplus.com/wp-content/uploads/2014/10/tiny-carousel.png)


![](http://xdsoft.net/components/com_jquery_plugins/images/d2cd8e823da4b12c4954ddac7b80adeb.jpg)

![](http://4.bp.blogspot.com/-CJ6f9Ly8yY8/Tf2xo3-aoNI/AAAAAAAAAG8/ucOkkDiWePw/s1600/Tiny-Carousel-with-jquery.jpg)
