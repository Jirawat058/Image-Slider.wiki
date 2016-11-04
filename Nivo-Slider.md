# วิธีการติดตั้ง
1. ดาวน์โหลด Nivo Slider jQuery Plugin ได้ที่ http://www.mediafire.com/file/gh6a45kbc9lpj6a/nivo-slider.rar <br>
2. แตกไฟล์ที่ดาวน์โหลด ดังรูป<br>
![](https://lh3.googleusercontent.com/czHjn_PRyrqwMvSsQQUuC3fpA0fTGzOHWUmAW1CXPSfc59wKPmXyDBdCA62cTG5FHypCgRHLTt4SQ3dX2ME5DslChgTvUcxnfmf9JG1zeVl_c-3S-nlXLwBs5A03rY0tqEMXCcgfJsFqXldGLE0XwPjLEN2FsVsEK6OD_gCnAQghwAB7nO-Aja00VXU0PkjLLnPUgV7QBdlpJm4aeb0SKdLwbV9C6mS_oGeGPyjwDloqzejTy7CpWVRr1n7GvDw-5rwNmX6rrDUYjyacWStddqjCTHYDz9t17MYUvMl1PzOMufOzSE4HikEJmxDxZ5t_-I9lQvRSBNUMsHDV1L_02DkxSceWJCgwGP7pz0wSqSGYSu5RoMRyIdRRsfxqHxoE5cl_VJNIIy1atiw3Bu_KcpcsW1kgwkmBiAeZ3Gs90nUQH9FEg8LApM3mUdccSRDjelozIDuhApwtlveXC5phzEi13KR_jT6tO_XDfOcBz18QAlay1QVATLIkGGFhLWQHalNIebJrCyNT1bz3gBKRcljtHFN24ayQGSaxMEBm4QgHGbuTz6qBzgS3FaLWUlyxPj6_FZEZ0lJUJHaMCq4RylLy-XakBKIyUK1a8XFfpUgY8uhM=w590-h189-no)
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
`<a href="http://www.itoffside.com"><img src="images/slide2.jpg" alt="" title="#htmlcaption" /></a>`<br>
`<img src="images/slide3.jpg" alt="" title="This is an example of a caption" />`<br>
`<img src="images/slide4.jpg" alt="" />`<br>
`</div>`<br>
`</div>`<br>

# หน้าจอการแสดงผลลัพท์
![](https://lh3.googleusercontent.com/wnYBAHmwvhmN_CDrffZJ-N9e4WktZWAY1MVxYDSN7osCbKaLVl5Ct3AS7fG30gTxE9o_OkvHPNQn59PmNF_c2HECIZIuI51IbZp4MIqYYpADEF4risesZk_u4SiESQUT2HHrtbuk0FroPAvgRAp06zL_WzQoXUf7NwtdndNBRWzXD_mT63Ep57BAd_sBBkrISWh7ClU2uqNSfXpl1xyAuKMdUvbW3POHiw75LOxexdIec0_3gGgfJIQnzINsIDGflWWyABFuzM-rlUj2ltydakppvFs6yQJBYRmUGEXwkLJkGpTi9-oH8VKChNd3MwsLU6F7Aq6uaft-yxfkj6W5BfrEz59bmAHNEDX7IxyOoidzCV30vXdMKJ-1cY3LluGcr0v4LKJH1ro--MqT-xuTZyjlkq_XRyDhs5mV3oeiBE3aw7RZWmQFiHvGcwaccVAjhNcXK8BcfKdYvFhfmjOXveBMyn9SPI0ExTiEZGSJev5J1V4pB7vLhgmQj1LqF0jzEpM8VQDakvDKfTS7DLio11f-_To9OhNIRnf-D3vWyeyNpJf50AbelfxVvOXPm-0lqSDtjazEQ-tZ4l1breSIfXT0nNFRP6UjUidNCWAComGEzzaJ=w657-h464-no) <br>

![](https://lh3.googleusercontent.com/OJV_874115h1ks-7zfG_ZyI5rGls8Ossd33TIAcWXva1zkCBdQla3uWFnI83hgVWLCwNl2NONeIestATutpmjF3uVBfqBF4rGj49bjvF8gAeK2yOLTFN42LBwUMZ14PVmrW3JwA7o58lSXBLlCaCR2SFVJPxUrMwlxb8B3J-VWHCTpqXzXF-D0oZ7f6JNXTrA3pf2rR36hsWZodmC9sjTeF2Wp4jjyCMXfZtYkRgxn25BRPc4Arvj-TVEmAY2p27jdDXNWEmlbzMAISz76JujYVXku2P2f5LDQxJ1zYHXDOns8ZkSS42_IMpnhO4-EJ-OQTx6_dF5K1W468_iflw9rZYfZLo_TuSq4CfxCdeR3X8VAEc3VTQqudb1Lb-3PBWYDUk7T0re9OJn6yHX1hqxHYYeW4jrwI1ca7Rs90Ps4Ew0ee3ZUSinyqvGa9OBN88NtPHmWZx7cq5CimViP_ba_6-c46EAN5pmS63-vaYBeM-XnC-Iept3c2K0GUI9rPJPPF6IN8rqCM_ZC7k_P0uwNHyI57TZYNysD8Q2DUI5TemZeZK99_gEGCTQYfX21H4dhq0ys8LPOUpkQjyFU-VSBt2cOgn_-xH2x5L5Uul6fpMMlh5=w618-h460-no) <br>

![](https://lh3.googleusercontent.com/GuFRiAmM9VvtG-o5PB94B3PotopVIR0mrNVr-7GuHSpXjVKQOfnsnW5zitDEE3RJvvpR0KrZBhfkNtN4KOg1pHSwNKBwA81PIpc3h15mTtwFRVp9u4YQoc5yq_0Tx6DdTsgD07e-Lhm9Qi7NlYLWjh5t_mO4pyYrleN_THyHrvoOYQWNjmuGicHwp2sWun9QUIPP28f7yBaB1YyRyTENjeu6IxIma2y87Xj_EQsvNbOmIWTl4f2D77fIBdFkiu4gw3SDrOBDUTSAOfRMxbnbrHbAVjTJKIn_1-wYBpI36AP__YGkFZ7TFI4jM-nqsseN69ZPdmCzqFT-u4qwF8PNsSEneHtWVpgN23nsy2Qgf81TJKzQPPnpNFuwpiaeyo9FMWfKHrPu19dZtth_I5eld5C_aCoE7VFijKo3LAMj84BwR4hHRPDWSF6oMqWyq_F6zGHDhqf8Qh-IMqDlAIQfmUC6eDAvAKPBR3p3XCLKngHUSpN3lMBCuGc6KEc7MhEa2rTYDdCLv81-qzeAdnmohLXDmKuwjkU4IEcaUSpe-Uobz9Y9AsAwrux2Nt8ZePp8pELq44i58EkyDRg_AFJ2Y8RapENSwpRbCvQaAZ38W9zvhzR1=w617-h455-no) <br>

![](https://lh3.googleusercontent.com/vyG9DV7kLXI5A83mJO18jeSd6gFis1CIwB8WCbMtTN6VeaBH6_JZ_mgcisxZbTxvimhSWzV6_BulblC4KkATz1hAY2iJlenUhy-SksiF3Wl2nLm5IheYAkR_gSM7t0zc59GLHu9FGCG51b3eQJ6OarnZbCa6wfKxUwylTSTJKTgpk8Ywcf3iHAB1_VLzxDnGkYYNgBLG16MY8DVqVwH462tIxYvqKPK0M3fS9JjrX96lgIz1KlAW5_o_Hni0n2JBGHYGWZzxqms-JLDJr8DX5HdteJHVgsPr187acN9BGE9wwCozvoXonsp2gfEOTYjVy5TT4kP_4fVZPeiieXZHnOR0tj6fpK5t_GEiWug5hfKUEOWzca4a0qHasDkEgdqY_OanZFKHCkOvoA7t5NtIcvcP6L7Je3b_PYKQYpEF8AP9OyKtfU-SaMEAArKW2B4L7YnlqB9Zxp5Fm02rtrPItUGtvo7T2yK71jfIBmG0HkmHJr61evMqw27-O9cMWAu-2PQlNYt4zieNW8UKoUAhFwcUxI7soDVv2I_a7d9Jpt-bMzDBE3xkXkcrFeV8j6-HezsZ8B87Ztj464Wj00uHSpTBWli1KKl0pBCWqzQulBxvbUBh=w614-h456-no) <br>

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
`</body>`<br>
`</html>`

## ผลลัพท์
![](https://lh3.googleusercontent.com/D8RASROTvOXGRsMvemC9II6rEAt-GkO2vDt_60qWOreOGv_pE6ZV2tTvmjWW8DA7vTAoAIK7AwK31PtGjs67hgV79aAJ2_a1VBwyR3Y6_Z2KULk7iclmtBdDoLPPjDepTMRj0gKWfUcJZSN2HIFGjnM7uVGM6v5Dg31HhoyDAFxs-7FugDY-hYvj935IzYbQRooY1C5d4IxArS-gfOZzgc3qoLAZe0_QnAsJ20Gxrg_UjTk-Hk1ZlbJMcICUh0sidPLPCDa__hLJRM-5cz94Xbzb5YWjtbqtxOr8-kaHWadLXpo6TbQZrmVmLIg189TqOV7B2VjAth_8oklRgNcw8ER8S7jAJFkWgADSG83sWGMmN1XRf89WHyM1V6GjoCbpqwIYhMN0SK8pegPBaCHg3IxSXOb71m8l7cEjTnFf5hfjJtQLm1hyKJ83XZ05vWFJrhSzhME82C6PHpOryegvZpma9oZW24Qiq2FHP8XB-fECzmI-87QiLFuXqQqZTmKA9d7LOKugWtxnhHYOntosqN-cD4t1taSW6Qok1ujyNTbIHpPZiVoG2HiwnLzJtkUagjfM4E7uu-fACkxvXCYTMX7evBBQvNUNVsQ3venCIzPnWo_k=w686-h279-no)<br>

![](https://lh3.googleusercontent.com/U0hEkTu-mXIMtQ2Ii1B8Yoplnkf-cBB0S9cOypIaEroxjH1uEFU-K4PDgAG4ph6OAImGl-I1FMbVnINPr5Uwe_lV0MSSG_VvonIxE0r7UkGCHy1-aCsEEklsAOKkNre3pPjtWKaStwhZfuEemZkUwHaGHf2aam6vxdquQB2Zz6QiT6uNZUxWRaDXKEgyTvxCnNrWHXLpZYxar4VjvVUgggyS77gXnLJrmZnCQ6NrE3xEifME_toE4wIbuk0eg2-thDzz_dQzRJH1b43D2ZAqI8esHijU6TajP6CASbF9Yxrm5NwGvYTC87oInRy48ECA8-HD3YNqbC6b4XNkdny3bg4fGsoVhx_DIcz5zUdiY2DL3QNf5SywOmhA6giqCpJ9toZXFuDBSPSsgqbUcH6y4n6tSJBmx2CFyIpld0mICpzQVKLGuKHZtpboTpHXWB4ubKX6IEZ3n_VggwnmQsN9g7BRz4f39SkbeXkm_xhBZhSiXjtQ6Mgkuc16qb5W40KqT_amzG_wzJhE3IYNSKPnJHYPh3PVGfHqwKr8uqFOOlhwbyxo9GjphYEv5FkNm5yWhEAiwB9FAlMBzqLI_FkXB_NSRdTjGtpmdCISZ7r3e-w7x3fL=w693-h280-no)<br>

![](https://lh3.googleusercontent.com/4ipeMyxkeIH5rbL0lpIzoNzQsAjtEyXI322ZgPVrkEh3_jM57KNQkF513UtJN19tEzrbI7dW5WNw3O6u3eC05ODwDMF50KPVQOBqY2lrwLNjcf-RZaubDldVEu78GNrz4Me_ZLbuiinlGrT04ziVoSwx4GzwxSrxWZwez9EGEAPNfWKoo-xEQSyUXUlpcikASV6mKdwuyZE2GKQns4_ZqVO28YNDsHHbeNEeqAFtreeH8Z7le4SiLpnveFZOXBCCtyP8u1pR89UhFcGNEUPEI-aMjfqDYXk77-ubt77jQq-1i-nuarHX-tVyd-1XFqZiUEWNEbPfyZhnajV66c-RDdyj5gOLQ47wViFMWMHVyZEZNsaVEdPbzH0bm-bOmvq_iVqJ-E7N8FBwZVFhWDO306T1PA39q-94NuarsXkrrCh-xW7wLo5Pq_iKw9yEaTtFxd51MPC4pQOVuYyO3j5mTR9DUsR7FXggYWVvLkZm-oGSMsvKwz8mNfuTIYnZPt3GLb1mU0Ph9naXtC9uYFSoRi7W06mQiBVt_IZ4hTxUDicYrZBJRANAE7gnlyrOMEydHyE8oMCKRJa2AEtk4R6icxBw8Dwkck_mY1P47Ce36yJDYtib=w692-h280-no)<br>

![](https://lh3.googleusercontent.com/itezNdzMp8AKkvTkN_nIFCdFVyoJYJj93f10s-KcgXSoj9S9Zv6oWMq6kj6oE1fj_SmfvEX-H-E9s_JFAwt_u7aGw2D1vPkCp2KNr4PxN1RcQDkojE6yM5aqw3QMh_7NZI9VlvO6K4As9jPmfjGtWBRHIi828mvRrI9HVABHpBmfw0BOacXzFDud9KCPaY3jxYK3N9mP1-_WGsZ4XueRBO9Nf3NR_CTTebdQNOoCMpALepYlbRNvsRxLzfgJedDO0LD9T2y8xwz731OiTKSw5HOJSx27w4K74dkw4c0_hpYQVkFwRtrWqqc4QrbNOPu2hKow-oXwW05rZwoCVJ3rmJ7WNRTvitFjzTDPBUIFtRziULVxDcCXt_G09bsvaYPQy3fKGRGMQPK7WlWcNw7z5arNqbt3RRgKezugsiRWwznt3o_SqD6seBCCX1CTm2fQRm0TC-vnQRe4CZ6by-Ax7i1qOYy1QNMqQfXAPBaZqdoLzehcrVu-X-YVWfjYPZF-3iLT_CYvesIwHp6D4SDK5bH70AGCnfwUGojRDO7iL2w9i9R6LPw1nVlYNRuVZuV84wI9YAuPfUpjUgcHYQF7zvwtpGlRGBgY-9yUf5hgmlDf7dVK=w689-h273-no)<br>
