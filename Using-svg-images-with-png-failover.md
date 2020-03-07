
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

## Example: Logos

### Black and White

```html
<img style="width:233px; height:85px;"
     src="https://res.starwarsccg.org/buttons/swccgpc_bw.svg"
     onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swccgpc_bw.png'" />
```

| svg with png failover | png |
|-----------------------|-----|
| <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swccgpc_bw.svg" onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swccgpc_bw.png'" /> | <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swccgpc_bw.png" /> |

### Blue and White

```html
<img style="width:233px; height:85px;"
     src="https://res.starwarsccg.org/swccgpc_blue.svg"
     onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swccgpc_blue.png'" />
```

| svg with png failover | png |
|-----------------------|-----|
| <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swccgpc_blue.svg" onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swccgpc_blue.png'" /> | <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swccgpc_blue.png" /> |




## Example: Software Page Download Buttons



### Holotable

```html
<img style="width:233px; height:85px;"
     src="https://res.starwarsccg.org/buttons/holotable.svg"
     onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/holotable.png'" />
```

| svg with png failover | png |
|-----------------------|-----|
| <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/holotable.svg" onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/holotable.png'" /> | <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/holotable.png" /> |


### SWCCG DB

```html
<img style="width:233px; height:85px;"
     src="https://res.starwarsccg.org/buttons/swccgdb.svg"
     onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swccgdb.png'" />
```

| svg with png failover | png |
|-----------------------|-----|
| <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swccgdb.svg" onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swccgdb.png'" /> | <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swccgdb.png" /> |


### SWIP

```html
<img style="width:233px; height:85px;"
     src="https://res.starwarsccg.org/buttons/swip.svg"
     onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swip.png'" />
```

| svg with png failover | png |
|-----------------------|-----|
| <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swip.svg" onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/swip.png'" /> | <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/swip.png" /> |


### VKit Desktop

```html
<img style="width:233px; height:85px;"
     src="https://res.starwarsccg.org/buttons/vkitdesktop.svg"
     onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/vkitdesktop.png'" />
```

| svg with png failover | png |
|-----------------------|-----|
| <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/vkitdesktop.svg" onerror="this.onerror=null; this.src='https://res.starwarsccg.org/buttons/vkitdesktop.png'" /> | <img style="width:233px; height:85px;" src="https://res.starwarsccg.org/buttons/vkitdesktop.png" /> |



