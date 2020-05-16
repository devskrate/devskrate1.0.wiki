## Images:

Generally we use the following way for inserting images
``` markdown
![ImgFlip]({{ site.baseurl }}/assets/images/mlogs/AI/imgFlip.jpg)
```
But when we try to set the size and some custom css, it becomes difficult, so for this we generally use the <img> tag.

But here comes the problem with Instant View. Generally if we use **MD** for the image, jekyll converts it into the following code.
``` html
<p>
<img  alt="ImgFlip" src="{{ site.baseurl }}/assets/images/mlogs/AI/imgFlip.jpg">
</p>
```
So, while we use <img> tag this does not happen and images are not obtained in the desired way.

**Use the below syntax for the custom css for inserting an Image..*
``` html
<p align= "center">
<img  width="90%" alt="ImgFlip" src="{{ site.baseurl }}/assets/images/mlogs/AI/imgFlip.jpg">
</p>
```
+ One more important thing is that, if you use the Jekyll syntax for images check the color highlighting in the vscode. If suppose you have inserted two images 
``` markdown
![ImgFlip]({{ site.baseurl }}/assets/images/mlogs/AI/meme1.jpg)
![ImgFlip]({{ site.baseurl }}/assets/images/mlogs/AI/meme2.jpg)
```
vscode highlights the alt text for images. If anything goes wrong it will not highlight the text(but it work fine for the browser). If so just give a new line (“\n”) i.e a line space between them, so the images will not be ignored by the IV.

+ Next thing is that, try to avoid the html code as much as possible, if you want to break a line just do it normally by pressing enter give a line inbetween, don’t use <br>, only if it is really required.

+ Another important thing to remember is that give a line space before and after the image is inserted, else IV will ignore that as it may be considered as the image description which is not that important.

+ Another small thing, but important is, we need to use the **h4** to **h6** tags than bolding the headings. Always use the h1 and h2 tags only for the heading, because SEO always looks at mainly h1(pakka) and h2(I guess). So, we should not confuse it by using more h1 tags.

## Tables:
``` markdown
{:class="table table-bordered dark"}
|Name            | Specifications                                                            |
| -----------    | ------------------------------------------------------------------------  |
|Processor       | The Processor name                                                        |
|Rear Camera     | Quad Cameras                                                              |
|Front Camera    | 32 MP                                                                          |
|Display         | 6.67 inches                                                               |
|Connectivity    | 5G, WIFI 6                                                                |
|Battery         | 4700mAH                                                                   |
|Fingerprint     | In-Display Fingerprint Sensor                                             |
|Charging        | Type-C cable                                                              |
```
- The syntax is given for reference for creating a table.
There is no need for opening and closing of the `|` correctly and evenly, the table will be generated if they are not even.
Eg:
``` markdown
{:class="table table-bordered dark"}
|Name            | Specifications                                                            |
| -----------    | ------------------------------------------------------------------------  |
|Processor       | The Processor name|
|Rear Camera     | Quad Cameras|
|Front Camera    | 32MP|
|Display         | 6.67 inches|
|Connectivity    | 5G, WIFI 6|
|Battery         | 4700mAH|
|Fingerprint     | In-Display Fingerprint Sensor|
|Charging        | Type-C cable |
```
But the conventional and clean and good to implement is the 1st described method.

The `{:class="table table-bordered dark"}` is used for making the table border to dark(by default it is white).
You can also set the custom css for the table by inserting the below code at the very top of the table.
``` markdown
{:class="table table-bordered dark" color="green" font-weight="50px"}
```