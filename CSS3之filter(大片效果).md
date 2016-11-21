filter可能的取值:grayscale(灰度),sepia(褐色),saturate(饱和度),hue-rotate(色相反转),invert(相机底片),opacity,brightness(亮度),contrast(对比度),blu(马赛克。。。),drop-shadow(阴影)

接下来一一总结O(∩_∩)O哈哈，默认参数为1
1.grayscale灰度，默认(即grayscale()的括号中无参数值时)将会用100%渲染(1)
用法:element{
    -webkit-filter: grayscale(1);
}
效果:
![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_2.png)

2.sepia褐色(1)
效果:
![](http://jsfiddle.net/w3cplus/wThjx/)

3.saturate饱和度(.2)
效果:

![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_4.png)

4.hue-rotate色相反转(90deg)
![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_6.png)

5.invert反色
![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_7.png)

6.contrast对比度(2)
![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_10.png)

7.blur模糊(3px)
![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_11.png)

8.drop-shadow阴影(5px 5px 5px #ccc)
![](http://image78.360doc.com/DownloadImg/2014/09/1214/45200678_12.png)