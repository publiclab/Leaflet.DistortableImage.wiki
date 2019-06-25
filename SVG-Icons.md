`Leaflet.DistortableImage` uses SVG images for its icons. 

We follow the [Material Design specifications](https://google.github.io/material-design-icons/) for using their icons, specifically the part referencing SVGs, which links to a [documentation page](https://github.com/google/material-design-icons/tree/master/sprites) in their repository for creative SVG Sprites. 

You can find all the icons we use stored locally as individual `.svg` files in the `assets/icons/` directory. If you open the file `assets/icons/symbol/sprite.symbol.html` in your browser, you will also have a visual overview of all of them.

This guide follows their suggestions and serves as a supplement, providing easy step by step instructions to use their icons.

## Working with SVG

### 1) **Exporting the icons**

The collection of Material Design icons can be found at [https://material.io/tools/icons/?style=baseline](https://material.io/tools/icons/?style=baseline) and on their [Github repository](https://github.com/google/material-design-icons).

To use an icon, download it as SVG from their website or grab the corresponding SVG file from the `production` folder if you're using their Github repository. Presently, we keep our toolbar icons at 20px, so you should download the 24px version at 48dp. (You will find the options for this easily).

Once you have the file, drag it into our `icons` directory.

### 2) **Compiling the SVG**

We configured Grunt to compile our SVG Sprite using the [`grunt-svg-sprite`](https://github.com/jkphl/grunt-svg-sprite) plugin. Grunt grabs every `*.svg` in the `icons` folder, compiles them and outputs them into the generated folder `/assets/symbol/` in a sprite sheet `sprite.symbol.svg`.

Once your SVG is in the `icons` folder, all you have to do to recompile is run: 
```Bash
$ grunt
```

We also configured Grunt to output an example HTML file `sprite.symbol.html` in the `/assets/symbol/` folder that corresponds with the `sprite.symbol.svg` file. This file has no functionality, but serves as a nice overview of all the compiled SVGs and how to use them. 

Inside this file you will find a formatted version of our compiled sprite sheet file so you can see it nicely:

```SVG
<!-- I cut out half the symbols for the purpose of this example -->
<svg width="0" height="0" style="position:absolute">
        <!-- id="<parent_dir_name>--<file_basename>" -->
	<symbol viewBox="0 0 18 18" id="icons--border_clear" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M5.25 3.75h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm3-3h1.5v-1.5h-1.5v1.5zm0 3h1.5v-1.5h-1.5v1.5zm-6 0h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm6 6h1.5v-1.5h-1.5v1.5zm6 3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm0-9h1.5v-1.5h-1.5v1.5zm-6 0h1.5v-1.5h-1.5v1.5zm6-4.5v1.5h1.5v-1.5h-1.5zm-6 1.5h1.5v-1.5h-1.5v1.5zm3 12h1.5v-1.5h-1.5v1.5zm0-6h1.5v-1.5h-1.5v1.5zm0-6h1.5v-1.5h-1.5v1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--border_outer" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M9.75 5.25h-1.5v1.5h1.5v-1.5zm0 3h-1.5v1.5h1.5v-1.5zm3 0h-1.5v1.5h1.5v-1.5zm-10.5-6v13.5h13.5V2.25H2.25zm12 12H3.75V3.75h10.5v10.5zm-4.5-3h-1.5v1.5h1.5v-1.5zm-3-3h-1.5v1.5h1.5v-1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--crop_rotate" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M5.603 16.117C3.15 14.947 1.394 12.57 1.125 9.75H0C.383 14.37 4.245 18 8.963 18c.172 0 .33-.015.495-.023L6.6 15.113l-.997 1.005zM9.037 0c-.172 0-.33.015-.495.03L11.4 2.888l.998-.998a7.876 7.876 0 0 1 4.477 6.36H18C17.617 3.63 13.755 0 9.037 0zM12 10.5h1.5V6A1.5 1.5 0 0 0 12 4.5H7.5V6H12v4.5zM6 12V3H4.5v1.5H3V6h1.5v6A1.5 1.5 0 0 0 6 13.5h6V15h1.5v-1.5H15V12H6z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--delete_forever" xmlns="http://www.w3.org/2000/svg"><path fill="#c10d0d" d="M4.5 14.25c0 .825.675 1.5 1.5 1.5h6c.825 0 1.5-.675 1.5-1.5v-9h-9v9zm1.845-5.34l1.058-1.058L9 9.443l1.59-1.59 1.058 1.058-1.59 1.59 1.59 1.59-1.058 1.058L9 11.558l-1.59 1.59-1.058-1.058 1.59-1.59-1.597-1.59zM11.625 3l-.75-.75h-3.75l-.75.75H3.75v1.5h10.5V3h-2.625z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--explore" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M9 1.5C4.86 1.5 1.5 4.86 1.5 9c0 4.14 3.36 7.5 7.5 7.5 4.14 0 7.5-3.36 7.5-7.5 0-4.14-3.36-7.5-7.5-7.5zM9 15c-3.308 0-6-2.693-6-6 0-3.308 2.692-6 6-6 3.307 0 6 2.692 6 6 0 3.307-2.693 6-6 6zm-4.125-1.875l5.633-2.617 2.617-5.633-5.633 2.617-2.617 5.633zM9 8.175c.457 0 .825.367.825.825A.823.823 0 0 1 9 9.825.823.823 0 0 1 8.175 9c0-.457.367-.825.825-.825z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--flip_to_back" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M6.75 5.25h-1.5v1.5h1.5v-1.5zm0 3h-1.5v1.5h1.5v-1.5zm0-6a1.5 1.5 0 0 0-1.5 1.5h1.5v-1.5zm3 9h-1.5v1.5h1.5v-1.5zm4.5-9v1.5h1.5c0-.825-.675-1.5-1.5-1.5zm-4.5 0h-1.5v1.5h1.5v-1.5zm-3 10.5v-1.5h-1.5a1.5 1.5 0 0 0 1.5 1.5zm7.5-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0 6c.825 0 1.5-.675 1.5-1.5h-1.5v1.5zm-10.5-7.5h-1.5v9a1.5 1.5 0 0 0 1.5 1.5h9v-1.5h-9v-9zm7.5-1.5h1.5v-1.5h-1.5v1.5zm0 9h1.5v-1.5h-1.5v1.5z"/></symbol>
</svg>
```

### 3) `<use>`

Further down in `sprite.symbol.svg` you will find HTML using `<svg>` and `<use`> blocks. This is the code that renders the icon by referencing the corresponding **fragment identifier** (id) from the `<symbol>` tag for it.

For ex: to render the first `<symbol>` above (border-clear icon) from our icons file `src/edit/DistortableImage.EditToolbar.js`:

```SVG
<svg class="svg-icons--border_clear-dims">
  <use xlink:href="../assets/icons/symbol/sprite.symbol.svg#icons--border_clear"></use>
</svg>
```

Note how we added in the relative path to the SVG sprite because we are using an **external sprite sheet**. (The examples given assume that you are using an **embedded sprite sheet**, ie. you pulled the collection of `<symbol>` tags out into your HTML file and referenced them with the `<use>` tag in that very same file).

We further simplify the HTML by removing the class from the svg and setting our icons width / height in css using the `svg` selector:

```SVG
<svg>
  <use xlink:href="../assets/icons/symbol/sprite.symbol.svg#icons--border_clear"></use>
</svg>
```
```CSS
svg {
  width: 20px;
  height: 20px;
}
```
**note on the `xlink:href` attribute**: 

1) As of svg2 it is deprecated in favor of just `href`, but you should use it for now. On the date of this article (06/19/19) I have confirmed that if you remove the xlink part, your icons will not appear on the devices in the [Browser Support "danger zone"](#Browser-Support) even with the polyfill mentioned there.

<hr>

### Styling

Another tool you will find in `sprite.symbol.html` is the css classes you can use to set the individual width / height of an icon:

For ex: if we wanted to make sure the border clear icon stays at 18px we would use: 

```CSS
.svg-icons--border_clear-dims { 
  width: 18px; 
  height: 18px; 
}
```

These classes are only good for styling the dimensions of the icon. To style other attributes, for ex. color (called the `fill` attribute for svg), you will need to add a class to the `<use>` tag and reference it. 

Note that you cannot override any attributes present in the original svg file using CSS. For ex., in order to make be able to set the `fill` of the border clear icon to a different color in CSS, you need to remove the `fill` attribute from `border_clear.svg` and recompile. 

You can also just change the attribute directly in the svg file as we have done so far.

<hr>

### Icon Selection

Our icon selections aren't limited to any specific libraries because we don't need to load in entire icon libraries or collections. That being said, most of our icons are from Google's [Material Design](https://material.io/tools/icons/?style=baseline) library, so contributors should prefer it for easy styling consistency, and to not concern themselves over file compression (the files Material Design Provides are already compressed).

But don't limit yourself. You can use any libraries you'd like, but you may have to handle the extra step of file compression using **SVGO** depending on the library. For this, reference our [wiki on SVGO](https://github.com/publiclab/Leaflet.DistortableImage/wiki/SVGO) to learn about compression.

<hr> 

## Browser Support

On the browser support front, the danger zones are IE 8 and down, Safari 5 and down, iOS 4.3 and down, and Android 2.3 and down. But if your policy is "the last two major versions" - you're looking at pretty much 100% support.

We implement support across the board using the `svgforeverybody` polyfill. 

To use it: 

1) Make sure `<meta http-equiv="X-UA-Compatible" content="IE=Edge"/>` is in your `<head>` with the other `<meta>` tags.

2) Make sure these 2 script tags are anywhere in your `<head>`
```
<script src="https://rawgit.com/jonathantneal/svg4everybody/master/dist/svg4everybody.js"></script>
<script>svg4everybody();</script>
```


