
* `svg` files are Vector Graphics.
* `svg` files are much smaller than a bitmap image like a jpeg or png.
* The benefits of svg files being so small is that the client browser can load the page that much more quickly.
* The benefits of svg being Vector Graphics is that the quality can scale and be maintained at small or large sizes.
* Most modern web browsers will allow the use of an `svg` as the `src` in an `img` tag.
* Because the vector can scale, it is important to include the dimensions of the image.
* Because some web browsers may not support vectors, include a `png` as a failover.

```html
<img style="width:18px; height:16px;"
     src="/pix/menu-icon.svg"
     onerror="this.onerror=null; this.src='/pix/menu-icon.png'" />
```



